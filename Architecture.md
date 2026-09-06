<img src="images/banners/architecture.svg" alt="Architecture banner" width="100%">

Use this page as a contributor map for how the integration is wired internally.

This document is a contributor map for the Enphase Energy integration. It explains where behavior lives and how the main pieces interact. For domain terms, see the [Glossary](Glossary).

## Contents

- [Runtime Shape](#runtime-shape)
- [Setup And Authentication](#setup-and-authentication)
- [Coordinator And Refresh Flow](#coordinator-and-refresh-flow)
- [Cloud Client](#cloud-client)
- [Runtime Managers](#runtime-managers)
- [Pure Helpers](#pure-helpers)
- [Inventory And Entity Gating](#inventory-and-entity-gating)
- [Diagnostics, Redaction, And Repairs](#diagnostics-redaction-and-repairs)
- [Schedule Editing And Sync](#schedule-editing-and-sync)
- [Lifecycle And Concurrency](#lifecycle-and-concurrency)
- [Adding New Behavior](#adding-new-behavior)
- [Testing Pointers](#testing-pointers)
- [Related pages](#related-pages)

## Runtime Shape

Each Home Assistant config entry owns one `EnphaseCoordinator`. The coordinator is the integration boundary for entities: platforms read normalized state from the coordinator and call coordinator/service helpers for writes. Entities should not call the cloud client directly unless a local helper already establishes that pattern.

```mermaid
flowchart TD
    A["Config flow"] --> B["Config entry data/options"]
    B --> C["async_setup_entry"]
    C --> D["EnphaseCoordinator"]
    D --> E["EnphaseEVClient"]
    D --> F["Runtime managers"]
    D --> G["InventoryView"]
    D --> H["Entity platforms"]
    H --> W["Weather child coordinator"]
    W --> E
    E --> I["Enphase cloud endpoints"]
    F --> L["Immutable runtime snapshots"]
    L --> D
    G --> H
    H --> J["Home Assistant entities"]
    D --> K["Diagnostics and repairs"]
```

## Setup And Authentication

`config_flow.py` handles user login, MFA, site selection, device-category selection, reconfigure, and reauth entry updates. `options_flow.py` owns options forms, with discovery and selection policy shared through `config_flow_support.py` and `config_selection.py`. It stores the tokens and cookies needed for refreshes in the config entry. The password is stored only when the user opts into remembered credentials so the integration can attempt automatic token refresh.

The options flow also owns safety-sensitive guided workflows. PR #789 moves Grid Mode control into **Configure -> Advanced -> Grid Mode**: the flow refreshes eligibility, stages a target, requests the OTP, requires explicit confirmation, revalidates eligibility, submits the command, and reports acceptance without treating it as observed relay completion. Validation errors and blocking reasons remain translated flow results rather than entity state.

`__init__.py` handles config entry setup and unload. It creates the coordinator and invokes its public bootstrap API. Coordinator-owned setup restores compact discovery state and starts independent power acquisition before the authoritative status refresh. Config-entry setup blocks only on that refresh before forwarding platforms; translation and version priming run concurrently, optional endpoint families warm up in feature-aware stages, and schedule sync and other long-running work start in the background.

Config-entry update handling distinguishes live-applicable options from topology
changes. Polling, timeout, history, voltage, scheduler, pricing, and notification
options are applied to the existing coordinator and published without unloading
entities. Changes that alter platform topology still reload the config entry, but
`reload_snapshot.py` transfers detached discovery metadata and charger data so
platforms can recreate entities promptly. Setup constructs a new coordinator and
private session; the previous lifecycle fully cancels its tasks and shuts down.
No session, manager, lock, or task crosses the reload. New option and device
selections are applied before restored data is published, followed by a background
refresh. Cold setup continues to require an authoritative first refresh.
The default-off VPP Events device feature is one of those topology options. Its
reload clears the VPP cache before optional warmup so disabling the feature cannot
publish preserved event state or make requests to the VPP service.
Installer Grid Profile controls are also a default-off topology option. Disabled
entries skip both the startup Activation probe and steady metadata refreshes;
config-entry migration enables the option only when an existing Current Grid
Profile entity demonstrates prior use.

`registry_migrations.py` owns versioned migrations, and `registry_sync.py` owns ongoing reconciliation. Device and entity registry cleanup remains intentionally conservative. Startup migrations run once per migration version, while normal reconciliation runs only after a topology change rather than every telemetry update. Cleanup waits for inventory readiness so transient cloud discovery failures do not remove user-customized entities.

Config-entry schema migration is separate from ordinary registry reconciliation. Minor version 2 removes the retired `grid_toggle_enabled` option plus the integration-owned Grid Control Status sensor and Request Grid Toggle OTP button while preserving the read-only Grid Mode sensor.

## Coordinator And Refresh Flow

`coordinator.py` owns polling cadence, auth refresh coordination, endpoint health, backoff state, runtime managers, and normalized integration state. `refresh_plan.py` defines which endpoint families are refreshed in each phase. `refresh_runner.py` executes those plans and isolates optional endpoint failures so one unhealthy Enphase service does not fail the whole coordinator refresh.

```mermaid
sequenceDiagram
    participant HA as Home Assistant
    participant Coord as EnphaseCoordinator
    participant Runner as RefreshRunner
    participant Client as EnphaseEVClient
    participant Runtime as Runtime managers

    HA->>Coord: async_refresh
    Coord->>Runner: run refresh plan
    Runner->>Client: fetch endpoint families
    Client-->>Runner: raw payloads or typed errors
    Runner->>Runtime: update family state
    Runtime-->>Coord: normalized snapshots
    Coord-->>HA: coordinator data update
```

The coordinator distinguishes core failures from optional endpoint failures:

- Auth failures can trigger Home Assistant reauth or an auth-block repair issue.
- Rate limits and cloud outages enter bounded backoff and expose diagnostic sensors.
- Optional endpoint failures mark that family stale, preserve recent useful data where safe, and report degraded-service Repairs when the entry option `degraded_service_repair_issues` is enabled.

Aggregate snapshot equality includes semantic changes in auth, EVSE controls, endpoint health, battery, heat pump, inventory, site energy, tariffs, and system events. Fetch timestamps alone do not trigger publication. `feature_snapshot.py` detaches and freezes nested family state, reuses unchanged mappings, and excludes cache deadlines and diagnostic-only payloads while retaining schedule inventory consumed by editors.

Grid-control eligibility is an explicit on-demand exception to scheduled refresh. It is force-refreshed only by the guided Grid Mode flow or advanced Grid Mode actions, including another check immediately before OTP validation and relay submission. This avoids persistent safety-control polling and prevents an earlier allowed response from bypassing a newly active Enphase guard.

Runtime managers own their endpoint-family state and publish frozen, read-only snapshots. The coordinator combines those into an immutable `IntegrationSnapshot` used for update equality while `CoordinatorData` preserves the historical dictionary-shaped `coordinator.data` interface expected by entities and compatibility code. A manager whose observable state is not otherwise represented publishes a revision through the coordinator rather than notifying Home Assistant listeners directly.

## Cloud Client

`api.py` is the stable public compatibility facade for the HTTP boundary. It retains `EnphaseEVClient` and existing authentication and error imports used across the integration. Cohesive implementations are being migrated under `api_client/`:

- `transport.py` owns authentication requests made through the injected Home Assistant `ClientSession` and common response handling.
- `auth.py` owns login, MFA, cookie, and XSRF request shaping.
- `site_surface.py` owns site telemetry and VPP behavior.
- `header_surface.py` and `request_surface.py` own per-attempt headers, authenticated retries, timeouts, and decoding.
- `battery_surface.py`, `evse_surface.py`, `dashboard_surface.py`, and `activation_surface.py` own BatteryConfig, charger/live-stream, dashboard/tariff/inventory/history, and installer profile requests respectively.
- `authentication.py`, `mqtt.py`, `errors.py`, and `common.py` hold client authentication, MQTT parsing, sanitized error metadata, and shared guards.

The facade remains intentionally thin for migrated slices. Internal modules receive the Home Assistant-provided `ClientSession`; they do not create or own a session. Compatibility exports remain in `api.py` while existing behavior is moved behind the internal boundary.

Several Enphase surfaces behave like browser-backed applications rather than stable public APIs:

- Enlighten pages and XHR endpoints need browser-like headers and cookies.
- BatteryConfig has multiple auth/header/XSRF shapes depending on site, region, and firmware.
- Scheduler and EVSE control endpoints can accept writes before read endpoints reflect the new state.
- Some optional endpoints return HTML, login pages, or non-JSON success responses.

Keep new endpoint handling inside a cohesive `api_client/` surface or narrow parser module so coordinator and entity code remain normalized. Do not grow `api.py` with new implementation detail solely because it remains the public import facade.

### Weather child coordinator

Weather is the deliberate exception to the one-main-coordinator polling model. It is optional, discovered independently, and uses a 15-minute cadence that must not affect core integration availability. The weather platform therefore owns an `EnphaseWeatherCoordinator` child. Typed config-entry runtime data tracks both the child and its discovery task, unload explicitly cancels and releases them, and config-entry diagnostics report discovery and update health.

Additional independent coordinators require similarly explicit lifecycle, cancellation, and diagnostics ownership.

## Runtime Managers

Runtime managers keep endpoint-family behavior out of the main coordinator:

- `battery_runtime.py` handles BatteryConfig controls, profile state, schedules, pending writes, and battery diagnostics payloads.
- `evse_runtime.py` handles charger commands, fast polling, streaming, charge-mode cache, auth settings, session-history cache shims, per-serial runtime pruning, and EVSE control side effects.
- `inventory_runtime.py` handles topology, type buckets, HEMS inventory, and system-dashboard payloads.
- `heatpump_runtime.py` handles HEMS heat-pump runtime state, daily consumption, and diagnostics snapshots.
- `grid_profile_runtime.py` owns installer Activation discovery, country/region/profile catalogs, current profile state, serialized confirmed writes, and follow-up refreshes.
- `system_events.py` paginates System Dashboard events and standing alarms, builds the bounded active-event view, persists Repair last-seen checkpoints, and independently manages the bounded on-demand homeowner event-history cache used by the Enphase Cloud calendar.
- `vpp_runtime.py` owns opt-in VPP/ELRP enrollment, authoritative single-program resolution, normalized event caching, one-hour stale-data retention, and identifier-free diagnostics. Enrollment refreshes every six hours, a confirmed program can be reused for seven days, and events refresh every five minutes.
- `current_power_runtime.py`, `evse_feature_flags_runtime.py`, `auth_refresh_runtime.py`, `ac_battery_runtime.py`, and `request_metrics.py` handle smaller endpoint families and operation-scoped request performance.

These managers should own cache lifetimes, stale data decisions, and endpoint-specific parsing for their family. The coordinator should expose their normalized state through properties and helper methods.

New manager state should be represented by an immutable snapshot or an explicit publication revision rather than a new projected private coordinator field. Compatibility properties may delegate to a runtime during incremental migration, but payload parsing and derived domain values belong in the owning runtime or a pure helper.

Auth and EVSE state live with their runtimes. Battery, heat-pump, and inventory
runtimes receive their state explicitly; compatibility coordinator projections
remain for existing consumers. Migrate those consumers incrementally instead of
introducing additional dynamic fields. See [ADR 0001](https://github.com/barneyonline/ha-enphase-energy/blob/v4.3.0/docs/adr/0001-runtime-state-ownership.md) for dependency,
ownership, and incremental migration rules.

## Pure Helpers

Some behavior is intentionally kept out of both entities and the coordinator:

- `evse_power.py` builds the derived EVSE power snapshot from the current charger entry, previous charger entry, previous power snapshot, and nominal-voltage setting. It handles timestamp parsing, active-charging detection, lifetime-energy deltas, reset detection, and topology-aware throughput caps.
- `sensor_registry.py` centralizes sensor entity-registry setup and cleanup. It owns unique-ID helpers, known serial/type tracking, retired EVSE sensor pruning, and stale battery, AC Battery, microinverter, IQ Energy Router, and type-inventory cleanup.
- `scalar_helpers.py`, `schedule_editor_helpers.py`, and `inventory_payload_helpers.py` share normalization, schedule-time conversion, and inventory payload handling.
- `inverter_inventory.py` follows bounded inventory pagination and returns explicit completeness; incomplete/repeated/malformed pages cannot authorize pruning known devices.

Keep these helpers side-effect-light where possible. `evse_power.py` should remain easy to unit test without Home Assistant, and sensor registry cleanup should continue to preserve user-customized entities unless the integration clearly owns and has retired the unique ID.

## Inventory And Entity Gating

`inventory_runtime.py` builds type buckets from cloud inventory. `inventory_view.py` is the read-facing layer used by entity platforms to decide whether a type should exist or be available. `device_types.py` normalizes Enphase product labels into canonical type keys.

Entity platforms under `sensor.py`, `binary_sensor.py`, `button.py`, `number.py`, `select.py`, `switch.py`, `time.py`, `calendar.py`, `update.py`, and `weather.py` create Home Assistant entities from coordinator state. `sensor.py` remains the sensor discovery entry point, while device/feature models live in `sensor_battery.py`, `sensor_heatpump.py`, `sensor_gateway.py`, `sensor_inverter.py`, `sensor_site_energy.py`, and `sensor_tariff.py`. Shared presentation and snapshot-normalization boundaries live in `sensor_base.py`, `sensor_common.py`, and `sensor_snapshot_helpers.py`; new device families should follow this split rather than adding payload interpretation to the platform entry point. Device automation triggers are defined separately in `device_trigger.py`. Platform setup usually follows this pattern:

1. Add site-level entities that are supported by selected inventory types and permissions.
2. Add charger or device entities for discovered serials/type members.
3. Wait for inventory readiness before pruning managed entity registry entries.
4. Delegate sensor registry cleanup to `EnphaseSensorRegistrySetup` instead of duplicating unique-ID parsing in `sensor.py`.
5. Use optimistic coordinator caches only when Enphase writes are known to settle asynchronously.

Optional discovery-only platforms follow an additional rule: weather, homeowner event history, installer event monitoring, grid profile state, and installer inverter telemetry create entities only after their endpoint confirms support and usable data. A suppressed endpoint should not leave a permanently unavailable entity; registry removal still waits for conclusive discovery/inventory state where required.

VPP/ELRP is a Cloud-device feature rather than a device family. `calendar.py` and `sensor_vpp.py` publish six read-only entities only after a valid events response, or restore them from registry records during reload. Confirmed unenrollment removes them; ambiguous enrollment leaves registered entities unavailable and never guesses from eligible-program lists.

`device_registry_compat.py` centralizes config-entry-scoped device lookup and association. It uses the per-entry identifiers and iterable device collections supported by the minimum Home Assistant 2026.8.0 and current stable versions; pre-August compatibility fallbacks were removed in v4.3.0.

Instantaneous site telemetry has bounded freshness: after a core outage, the
last successful sample has a 15-minute grace period. Battery and heat-pump
measurements with an established family success expire after 30 minutes without
that family succeeding, even when core polling still works. Entity-owned timers
publish expiry without waiting for another coordinator callback and are cancelled
on recovery/removal. Current-power and VPP managers retain their separate
source-specific policies. Cumulative energy totals remain available as historical
measurements. Daily heat-pump totals expose a source-day `last_reset` so recorder
handles midnight and within-day corrections correctly.

## Diagnostics, Redaction, And Repairs

`diagnostics.py` builds Home Assistant config-entry and device diagnostics. `coordinator_diagnostics.py` builds coordinator health snapshots and manages repair issues. Degraded-service and System Event Repairs are entry-scoped, default off, and have independent notification options; critical auth, cloud, DNS, rate-limit, and battery-profile pending Repairs remain independent. `log_redaction.py` and `runtime_helpers.redact_battery_payload` are the shared redaction helpers.

Diagnostics may include raw or near-raw Enphase payloads after redaction. Any new diagnostics payload should be reviewed for:

- Tokens, cookies, credentials, emails, user IDs, and auth headers.
- Site IDs, serials, device UIDs, MAC addresses, IP addresses, hostnames, URLs, and modem/SIM identifiers.
- Nested payloads where future fields may add identifiers.

VPP diagnostics expose only enrollment/availability state, aggregate event counts, last-success/cached-data flags, and truncation. Site, enrollment, program, event, Gateway, and request identifiers are never included.

When in doubt, redact broadly and expose counts, status summaries, field names, or shape summaries instead of raw values.

Domain actions register once and remain available after the last entry unloads. `service_routing.py` validates loaded runtime data, resolves supported target selectors, and rejects an invalid explicit entry instead of falling back to another site. Platform setup uses a separate runtime accessor. Credential-backed control actions use administrator-only registration; read/validation actions retain their individual permission contracts.

Diagnostics retain a bounded, redacted endpoint failure history. Raw inverter/device identifiers and identifier-keyed maps are redacted. Repeated diagnostic payloads and acquisition timestamps remain available as live entity attributes but are excluded from Recorder where they duplicate telemetry.

## Schedule Editing And Sync

EVSE schedules use the on-device editor coordinated by `schedule_sync.py`. The sync layer normalizes Enphase scheduler slots into editor state and pushes validated changes back to Enphase. It keeps server timestamps as optimistic concurrency metadata and refreshes shortly after writes because scheduler reads can lag writes.

Battery schedule editing is separate and lives in `battery_schedule_editor.py`. It normalizes BatteryConfig schedule families (`cfg`, `dtg`, `rbd`) into one editor model while preserving schedule type, days, limits, and fallback state from coordinator scalar fields.

`schedule.py` normalizes EVSE slot payloads before scheduler writes. Preserve unknown or scheduler-owned fields unless there is a specific reason to drop them; Enphase PATCH endpoints often expect more than the fields directly edited by the UI.

## Lifecycle And Concurrency

v4 tracks scheduled refreshes, startup/warmup, weather discovery, switch recovery, reauthentication setup, firmware progress, schedule work, battery-profile recovery, discovery persistence, and EVSE auto-resume through config-entry unload. Cancellation is awaited with a bound before the API client closes so delayed work cannot continue against retired runtime objects or block shutdown indefinitely.

Authentication refresh has its own lock and one shared cancellation-shielded login task, avoiding re-entry into the active poll lock. Retried requests rebuild headers from current credentials. Startup enrichment merges into current charger state after awaits so commands, polls, and removals made during the request are preserved.

Failed setup rolls back platforms, listeners, tasks, and sessions before retry. Topology reload transfers detached discovery and charger data into a newly constructed runtime; closed coordinators and sessions are never reused. Queued internal entry updates merge with current options so they cannot overwrite a user's newer choices.

Cloud request concurrency is partitioned so optional/background reads cannot hold the shared Enlighten read limiter while waiting for credential refresh or starve core status traffic. Optional queueing and request execution use aggregate deadlines, and long-running warmup/firmware loops are registered as true background tasks rather than blocking Home Assistant startup.

Cross-entry state also needs explicit coordination: firmware version history uses shared storage so concurrent config-entry saves cannot overwrite another site's transitions, while discovery snapshots retain cancelled pending writes so the next refresh can retry the same observed revision.

## Adding New Behavior

Use this starting-point map:

- New cloud endpoint: add it to the appropriate cohesive `api_client/` surface, retaining any required compatibility export in `api.py`, then add a parser/helper if payload normalization is non-trivial.
- New endpoint family state: add or extend a runtime manager, then expose normalized coordinator properties.
- New entity: add the entity in the relevant platform and gate it through `InventoryView` or existing coordinator capability flags.
- New diagnostic payload: add redaction first, then add summaries or payload copies.
- New user-facing string: update `strings.json`, every locale file under `translations/`, and translation tests when applicable.
- New control action: route through coordinator/runtime helpers, translate validation failures, and update optimistic caches only when the Enphase read-after-write behavior requires it. Safety-sensitive actions should use Home Assistant's admin-only registration and an explicit config-entry selector when target-based routing would be ambiguous or unsafe.

## Testing Pointers

Keep tests close to the changed behavior under `tests/components/enphase_ev/`.

- Coordinator refresh and endpoint health: `test_coordinator_*.py`, `test_rate_limit_and_switch_kick.py`, `test_latency_and_connectivity.py`.
- API client and parsers: `test_api_*.py`, `test_api_client_methods.py`, `test_session_history_parsers.py`, `test_evse_timeseries.py`, `test_site_energy.py`.
- Entity setup and cleanup: `test_entity_*.py`, `test_calendar_module.py`, `test_device_info.py`, `test_inventory_runtime.py`, `test_sensor_registry.py`.
- Battery controls and schedules: `test_battery_*.py`, `test_battery_schedule_editor_parity.py`.
- EVSE controls, power, and schedules: `test_evse_*.py`, `test_evse_power.py`, `test_evse_runtime.py`, `test_select_charge_mode.py`, `test_schedule_sync.py`.
- Diagnostics and redaction: `test_diagnostics*.py`, `test_log_redaction.py`, `test_payload_debug.py`.
- Framework lifecycle, failed setup, queued options, and reload: `test_entry_lifecycle.py`, `test_integration_lifecycle.py`, `test_reload_snapshot.py`.
- Concurrent authentication and publication: `test_transport_publication_contracts.py`, `test_feature_snapshot.py`, `test_evse_state.py`.
- Recorder statistics and timer-driven unavailable states: `test_entity_architecture.py`.
- Synthetic snapshot costs: `scripts/benchmark_snapshots.py`; results are in `docs/architecture-benchmark-results.json`. These benchmarks do not represent live household operation.

Use the pinned Docker commands from `CONTRIBUTING.md` for validation.

## Related pages

- [Technical API Reference](Technical-API-Reference)
- [Glossary](Glossary)
- [Development Environment](Development-Environment)
