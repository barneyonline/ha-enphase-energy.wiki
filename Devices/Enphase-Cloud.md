<img src="images/banners/enphase-style/enphase-cloud.png" alt="Enphase Cloud Device banner" width="100%">

The **Enphase Cloud** device is always created. It hosts cloud connectivity diagnostics, site-level energy-flow and live power sensors, and supported optional weather, homeowner event-history, and VPP/ELRP event entities.

## Contents

- [Where to find it](#where-to-find-it)
- [Device views](#device-views)
- [Controls](#controls)
- [Weather](#weather)
- [System Event History calendar](#system-event-history-calendar)
- [VPP Events calendar and sensors](#vpp-events-calendar-and-sensors)
- [Sensors](#sensors)
- [Diagnostic sensors](#diagnostic-sensors)
- [Attributes](#attributes)
- [Notes](#notes)
  - [Cloud resilience](#cloud-resilience)
  - [Consumption Power](#consumption-power)
  - [Energy sensors](#energy-sensors)
  - [Device placement](#device-placement)
  - [Diagnostics](#diagnostics)
  - [System events and Repairs](#system-events-and-repairs)
  - [VPP/ELRP monitoring](#vppelrp-monitoring)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Enphase Energy -> Devices -> **Enphase Cloud**.

## Device views

| View | Screenshot |
| --- | --- |
| **Sensors** show site energy totals and current power values. | <a href="images/enphase-cloud-sensors-v5.png" target="_blank" rel="noopener"><img src="images/enphase-cloud-sensors-v5.png" alt="Enphase Cloud Sensors card with Battery Power, Grid Power, Consumption Power, Production Power and cumulative site energy totals. Used for Energy dashboard/migration examples too." width="420"></a> |
| **Diagnostic** shows Cloud Reachable, optional System Events, polling health, latency, error, and backoff status. | <a href="images/enphase-cloud-diagnostics-v5.png" target="_blank" rel="noopener"><img src="images/enphase-cloud-diagnostics-v5.png" alt="Cloud Diagnostic card with System Events, Site information, Account access, and cloud health. Enable optional login counters only if you want to show them; no central Control Update Status." width="420"></a> |

## Controls

Tariff-rate controls can attach here on site-only entries without an owning gateway. Their Update Status follows them. See [IQ Gateway tariff entities](IQ-Gateway#tariff-entities). Other site control surfaces are documented on their owning devices.

## Weather

Weather is disabled by default. Enable it under **Options -> Features -> Device Features -> Enable Weather**. The integration then fetches current site conditions from an authenticated Enphase endpoint and creates `weather.<site_name>_weather` only after that endpoint returns a valid current temperature. Enabling the option does not guarantee that the account/site supports the entity. Turning the option off stops weather discovery and polling and removes any weather entity previously created by this integration.

Weather polls independently every 15 minutes. Temporary endpoint failures are treated as an optional-service problem: unaffected integration entities continue operating and the entire integration is not marked failed.

![Enphase site weather](images/enphase-cloud-weather.png)

## System Event History calendar

`System Event History` is a site-level `Calendar` entity on the Enphase Cloud device. It exposes the localized Enphase homeowner event feed for the date range requested by a Home Assistant calendar card, dashboard, or automation. The entity is created only after the homeowner-events endpoint succeeds; an account or site for which Enphase confirms the endpoint is unsupported does not retain a permanently unavailable calendar entity.

This calendar uses the ordinary authenticated homeowner event feed. It does not require the installer-only System Dashboard access used by `System Events`. Event summaries prefer Enphase's localized description, with the event type or event key as a fallback. Site IDs, serial numbers, and other device identifiers are removed before summaries and recommended-action descriptions are exposed to Home Assistant.

The integration follows Enphase's cursor pagination only as far as needed for the requested range and applies bounded page and row limits. Identical range and locale requests are cached for 15 minutes. If an event does not include a later clear time, Home Assistant represents it as a one-minute calendar event.

- **Registry unique ID:** `enphase_ev_site_<site_id>_system_event_history`
- **Availability:** after the first successful homeowner event-history response
- **Current-event state:** none; events are retrieved on demand for the requested calendar range

## VPP Events calendar and sensors

VPP/ELRP monitoring is read-only and disabled by default. Enable **Options -> Features -> Device Features -> Enable VPP Events**. While disabled, the integration makes no requests to Enphase's VPP service.

On an enrolled site, the first valid event response creates six entities on the Enphase Cloud device:

| Name | Type | Description | Entity |
| --- | --- | --- | --- |
| VPP Events | `Calendar` | Cached Enphase VPP/ELRP events. Calendar summaries show the subtype (or type) and status; descriptions include normalized type, subtype, and status only. | <code>calendar.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>vpp_<wbr>events</code> |
| Next VPP Event Start | `Timestamp sensor` | Start of the current or next non-terminal event. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>vpp_<wbr>next_<wbr>event_<wbr>start</code> |
| Next VPP Event End | `Timestamp sensor` | End of the current or next non-terminal event. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>vpp_<wbr>next_<wbr>event_<wbr>end</code> |
| Next VPP Event Type | `Sensor` | Event type returned by Enphase, preserving unknown strings. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>vpp_<wbr>next_<wbr>event_<wbr>type</code> |
| Next VPP Event Subtype | `Sensor` | Event subtype returned by Enphase. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>vpp_<wbr>next_<wbr>event_<wbr>subtype</code> |
| Next VPP Event Status | `Sensor` | Event status returned by Enphase. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>vpp_<wbr>next_<wbr>event_<wbr>status</code> |

A confirmed unenrolled response removes these entities. Ambiguous enrollment keeps existing registry entities unavailable and does not guess from eligible-program lists. Event data refreshes every five minutes, can retain the last successful cache for up to one hour after a transient failure, and is capped at 500 normalized records. Diagnostics expose only aggregate enrollment/event health and never include site, enrollment, program, event, Gateway, or request identifiers.

## Sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Consumption Power | `Sensor` | Non-negative site consumption power in watts, calculated immediately from published production + signed grid + signed battery power when inputs are valid. Consumption-energy bucket deltas are the fallback. | <code>sensor.<wbr>enphase_<wbr>cloud_<wbr>current_<wbr>power_<wbr>consumption</code> (name may vary) | <code>sampled_at_utc</code><br><code>last_window_seconds</code><br><code>method</code><br><code>source_entities</code><br><code>source_sampled_at_utc</code><br><code>using_cached</code> |
| Production Power | `Sensor` | Current live site production power in watts from the cloud `get_latest_power` path. Keeps the last good sample and attributes across restart restore and temporary malformed payloads. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>current_<wbr>production_<wbr>power</code> | <code>sampled_at_utc</code><br><code>cached_at_utc</code><br><code>source</code><br><code>reported_units</code><br><code>reported_precision</code><br><code>using_stale</code><br><code>freshness_reference_utc</code><br><code>using_cached</code> |
| Site Solar Production | `Sensor` | Cumulative solar production in `kWh` from lifetime-energy flow data. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>solar_<wbr>production</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Site Consumption | `Sensor` | Cumulative total site load or consumption in `kWh`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>consumption</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Site Grid Import | `Sensor` | Cumulative imported grid energy in `kWh`. Sparse direct import buckets can fall back to fuller component totals so the lifetime value does not remain stale when Enphase omits some direct samples. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>grid_<wbr>import</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Grid Power | `Sensor` | Optional signed live grid power in watts. Positive means import and negative means export. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>grid_<wbr>power</code> | <code>sampled_at_utc</code><br><code>last_flow_kwh</code><br><code>last_window_seconds</code><br><code>method</code><br><code>source_flows</code><br><code>freshness_reference_utc</code><br><code>using_cached</code> |
| Site Grid Export | `Sensor` | Cumulative energy delivered to the grid in `kWh`, including solar-to-grid, battery-to-grid, and generator-to-grid channels when present. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>grid_<wbr>export</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Site Battery Charge | `Sensor` | Cumulative battery charge energy in `kWh`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>battery_<wbr>charge</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Site Battery Discharge | `Sensor` | Cumulative battery discharge energy in `kWh`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>battery_<wbr>discharge</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Battery Power | `Sensor` | Optional signed live battery power in watts. Positive means discharge and negative means charge. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>power</code> | <code>sampled_at_utc</code><br><code>last_flow_kwh</code><br><code>last_window_seconds</code><br><code>method</code><br><code>source_flows</code><br><code>freshness_reference_utc</code><br><code>using_cached</code> |
| Site EVSE Charging | `Sensor` | Cumulative EV charging energy in `kWh` when the site-energy payload includes an EVSE lifetime channel. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>evse_<wbr>charging</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Site Heat Pump Consumption | `Sensor` | Optional cumulative heat-pump consumption in `kWh`; may attach to the [Heat Pump Device](Heat-Pump) when heat-pump inventory exists. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>heat_<wbr>pump_<wbr>consumption</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code><br><code>heat_pump_power_w</code><br><code>daily_source</code> |
| Site Water Heater Consumption | `Sensor` | Optional cumulative water-heater consumption in `kWh` when a supported lifetime channel is available. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>water_<wbr>heater_<wbr>consumption</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |

## Diagnostic sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Site information | `Diagnostic sensor` | Enphase site ID; attributes show `timezone`, `country`, and `currency` when supplied. Redact site ID before sharing. | Select the actual entity in Home Assistant. | `site_id`, `timezone`, `country`, `currency` |
| Account access | `Diagnostic sensor` | Highest observed role among administrator, installer, owner, host, consumption_data, or viewer; attributes retain explicit role flags. This is descriptive and does not grant endpoint write permission. | Select the actual entity in Home Assistant. | Role flags |
| Update Status | `Diagnostic sensor` | Tariff-only progress when tariff controls are hosted on Cloud rather than a gateway device. See [Control Updates](Control-Updates). | Select the actual entity in Home Assistant. | `updates` |
| Stored-Credential Login Attempts / Successes / Failures | `Diagnostic sensors` | Disabled-by-default cumulative credential-login counters added in v4.3.2; persist through reload/restart. | Enable the desired diagnostic entities in Home Assistant. | - |
| Cloud Reachable | `Binary sensor` | Reachability to Enphase cloud. `on` means recent successful updates are within threshold. | <code>binary_<wbr>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>cloud_<wbr>reachable</code> | - |
| System Events | `Problem binary sensor` | Installer-only System Dashboard monitoring. Turns on only for active standing alarms or explicitly high-impact events. Rows explicitly classified as informational are excluded, even if otherwise stateful. Created only after the installer endpoint succeeds. | <code>binary_<wbr>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>active_<wbr>system_<wbr>events</code> | <code>active_count</code><br><code>high_impact_count</code><br><code>standing_alarm_count</code><br><code>severity_counts</code><br><code>device_type_counts</code><br><code>active_events</code><br><code>last_success_utc</code><br><code>using_cached_data</code> |
| Last Successful Update | `Timestamp sensor` | Last successful cloud update time from the coordinator. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>last_<wbr>successful_<wbr>update</code> | <code>last_failure_utc</code><br><code>last_failure_status</code><br><code>code_description</code><br><code>backoff_ends_utc</code> |
| Cloud Latency | `Sensor` | End-to-end cloud polling latency in milliseconds. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>cloud_<wbr>latency</code> | - |
| Cloud Error Code | `Sensor` | Last active cloud or network error code, such as `none`, `dns_error`, `network_error`, or an HTTP status like `401`, `429`, or `500`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>cloud_<wbr>error_<wbr>code</code> | - |
| Cloud Backoff Ends | `Timestamp sensor` | Backoff window end time, or `none` when no active backoff exists. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>cloud_<wbr>backoff_<wbr>ends</code> | - |

<a href="images/system-events-details-v5.png" target="_blank" rel="noopener"><img src="images/system-events-details-v5.png" alt="System Events in OK state, with History and ordinary Activity transitions. This does not illustrate the optional descriptive Activity message format." width="420"></a>

## Attributes

| Attribute(s) | Applies to | Description |
| --- | --- | --- |
| `sampled_at_utc`, `last_reset_at` | Site lifetime energy sensors | Source sample time and reset boundary used for long-term statistics. |
| `sampled_at_utc`, `cached_at_utc`, `source`, `reported_units`, `reported_precision`, `using_stale`, `freshness_reference_utc`, `using_cached` | Production Power | Live-power sample metadata, effective source freshness, unit normalization, and cache/restore state. |
| `sampled_at_utc`, `last_window_seconds`, `method` | Consumption Power | Fallback sample/window/method, or power-balance source entities, source timestamps, and cached-state context; volatile calculation details are excluded from Recorder history. |
| `last_flow_kwh`, `last_window_seconds`, `method`, `source_flows`, `freshness_reference_utc`, `using_cached` | Grid Power, Battery Power | Derived-power calculation context, effective accepted source freshness, and restored display state. |
| `last_failure_utc`, `last_failure_status`, `code_description`, `backoff_ends_utc` | Last Successful Update | Sanitized cloud failure and retry context retained for troubleshooting. |
| `active_count`, `high_impact_count`, `standing_alarm_count`, `severity_counts`, `device_type_counts`, `active_events` | System Events | Bounded, identifier-free active alarm/event summary. `active_events` is excluded from Recorder history. |

## Notes

### Cloud resilience

- Historical site-energy totals can restore cached values during a cloud outage. Instantaneous site measurements have a 30-minute grace period after core polling fails; battery and heat-pump measurements expire after 30 minutes without a successful family update. Current-power and VPP data have separate freshness policies.
- Production, grid, and battery source power expire independently even when other endpoints keep polling. Returning lifetime data reseeds grid/battery baselines, preventing a lifetime total from becoming a short-window power spike.
- `Production Power` keeps the last good value and metadata within its cache freshness policy when `get_latest_power` returns a malformed payload. v4.3.0 restores its native power value correctly when a user has selected a different display unit.
- When cloud or site-energy endpoints are unavailable, polling backs off and unaffected entities keep working. Optional-service Repairs are raised only when enabled under **Options -> Notifications**. See [Degraded Enphase subservices](Troubleshooting-and-Support#degraded-enphase-subservices).
- Startup prioritizes cloud power acquisition and publishes each completed warmup stage without waiting for all optional endpoints. Current-power and site-energy reads run in parallel under a bounded startup deadline.

### Consumption Power

The registry unique ID remains `enphase_ev_site_<site_id>_site_consumption_power`; existing or customized entity IDs can keep their old names.

In v5 the sensor first calculates **production + grid + battery power**, clamped to zero. Grid import is positive and export negative; battery discharge is positive and charge negative. It recalculates when a published input changes, accounts for user-selected power units, and can publish immediately without a second consumption-energy sample. A site confirmed to have no battery can omit the battery input.

The balance uses cloud readings that can have different source timestamps; it is not a simultaneous local meter reading. Its attributes are `method: power_balance`, `source_entities`, `source_sampled_at_utc`, and `using_cached`. If valid balance inputs are not available, a previously computed balance can be retained with `using_cached: true`; before a balance is established, comparable consumption-energy samples provide a bucket-delta fallback.

The fallback needs comparable consumption-energy buckets no more than 30 minutes apart. Its averaging window and freshness are separate: a valid average can span a 20-minute gap, but its latest source timestamp must still be less than 30 minutes old. Invalid or discontinuous samples can retain the last accepted value only until its original expiry; repeated or rejected payloads do not extend it. Use cumulative **Site Consumption** for energy statistics.

Production, Grid, Battery, Consumption, and Heat Pump Power have a **30-minute** freshness limit. A balance expires from its oldest contributing source, which can differ from a calculation timestamp. Grid/Battery Power expose `freshness_reference_utc` for that effective clock. Retained watts keep their original deadline when a newer delta is rejected or a cumulative baseline is reseeded; stale or future-dated source responses cannot move that baseline. Successful near-zero overnight production reads use acquisition freshness; a failed or invalid request cannot renew it. Production timestamps more than 60 seconds ahead of receipt are rejected.

Consumption diagnostics distinguish the current `power_balance_blocker` and effective `power_balance_source_freshness` from the historical fallback `last_rejection`. An old `missing_consumption` rejection can coexist with a healthy current power balance.

### Power after a restart

Production, Grid, Battery, and Consumption Power save their last two distinct accepted readings in private Home Assistant restore data. Once integration setup creates the entities, a still-fresh saved reading can display immediately with `using_cached: true` while live inputs warm up. Fresh valid live readings take priority; a corrupt newest record can fall back to the older valid record. Restarting does not renew the original **30-minute** deadline.

Restored watts remain separate from cumulative-energy calculation baselines, so startup placeholders cannot erase accepted history or create a lifetime-energy spike. Outage availability checks still apply. Ordinary restart/reload persistence does not guarantee the latest sample survives an abrupt power loss.

### Energy sensors

- Lifetime totals restore the last accepted value across restart and missing/invalid cloud data. Lower cloud corrections are held until the total catches up, avoiding false Recorder decreases; confirmed lifetime resets are still recognized. Nonfinite readings are ignored. Grid-export reset handling compares the original export composition before clearing migration offsets.
- Lifetime-energy flow sensors expose `sampled_at_utc` and `last_reset_at` when those values are available from the current payload or restored state.
- Since v4.2.3, a zero-only consumption response cannot reset an established **Site Consumption** lifetime total or start a false statistics cycle.
- `Site Grid Import` prefers direct lifetime-energy channels when they are complete enough, and can fall back to richer component totals when the direct channel is sparse.
- `Site Grid Export` combines solar, battery, and generator export. On first upgrade from the former solar-only composition, a persisted offset preserves total-increasing Energy Dashboard statistics; that offset clears when Enphase reports a real source reset.
- `Grid Power` replaced the old split `grid_import_power` and `grid_export_power` entities. Import is positive and export is negative.
- Without a fresh accepted saved reading, derived grid and battery power wait for a valid lifetime-energy interval. A still-fresh accepted reading can bridge a short restart while live calculation baselines recover.
- Device lifetime channels (`evse`, `heatpump`, `water_heater`) can be backfilled from the HEMS lifetime endpoint when missing from the primary lifetime-energy payload.
- Derived power rejects implausible startup spikes until a newer comparable sample confirms them and reseeds its baseline when the lifetime-flow source changes.

### Device placement

The Service info card no longer shows the integration version. Device/service cards link to the Enlighten site; use Site information and Account access for context.

- Optional lifetime entities are skipped when unsupported, and stale optional entities are pruned on refresh.
- Heat-pump lifetime consumption attaches to the **Heat Pump** device when heat-pump inventory exists.
- Site tariff sensors and editable tariff-rate numbers normally attach to the **IQ Gateway** device. On site-only entries without a gateway type device, the same tariff entities can attach here instead; see [IQ Gateway Device](IQ-Gateway#tariff-entities).

### Diagnostics

- **Cloud Reachable** now appears under Diagnostic rather than Sensors; its entity identity and behavior did not change.
- Downloaded diagnostics include setup, entity-forwarding, power-ready, and warmup milestones plus rolling successful, failed, and cancelled refresh timing. Request queue, network, and parsing totals appear when available.
- Downloaded diagnostics retain a bounded, redacted `endpoint_failure_history`, including recovered failures and retry timing. Repeated diagnostic details and timestamps remain available as live attributes but are excluded from Recorder where they duplicate telemetry.
- Attribute details are summarized in the entity table and expanded in [Attributes](#attributes).

### System events and Repairs

The label is **System Events** in v5, retaining its registry identity. Optional [descriptive Activity entries](Activity) include sanitized fault descriptions where Enphase supplies them.

- System Event History uses the homeowner feed and is independent of installer-only active-event monitoring and Repair creation.
- System Events is read-only and requires installer access. Owner-only accounts do not receive an unavailable entity.
- Rows explicitly labelled `Info` or `Informational` in their event metadata are excluded from System Events. Standing alarms and active high-impact events continue to drive its Problem state.
- Optional System Event Repairs are default off under **Options -> Notifications**. When enabled, only authoritative standing alarms create Repairs; matching explicitly resolved events clear them.
- Event reads are paginated, and diagnostics expose when a bounded result was truncated. Missing prior-day Repairs use a persisted six-hour grace period before expiry.

### VPP/ELRP monitoring

- VPP event monitoring is independent of System Event History and System Events; it does not create Repairs or provide battery control.
- Only the authoritative enrolled program is used. A valid empty enrollment means the site is unenrolled; a valid empty event list means it is enrolled with no events.
- Turning the feature off clears its runtime cache, removes its entities, and stops VPP endpoint traffic.
- When no usable VPP credential remains, enabled monitoring can make a bounded session-only token renewal using the entry’s existing Enlighten session. Attempts are at least 15 minutes apart across reloads, with longer Retry-After delays honored. Invalid sessions or ambiguous account identity suspend renewal until credentials are explicitly replaced.
- A Grid Services HTTP 401 can retry once with a distinct existing unexpired token for the same account. A Retry-After header suppresses that retry. A valid-token authorization rejection does not trigger token renewal or password login, and VPP failures alone do not start whole-entry reauthentication.
- Downloaded diagnostics include credential-free selection and renewal outcomes. See [VPP troubleshooting](Troubleshooting-and-Support#vpp-event-entities-are-missing-or-unavailable).

<a href="images/consumption-power-details-v5.png" target="_blank" rel="noopener"><img src="images/consumption-power-details-v5.png" alt="Consumption Power detail with power_balance method, source entity/timestamp metadata and Using cached false." width="420"></a>

## Related pages

- [Activity](Activity)
- [Control Updates](Control-Updates)

- [Using the Integration](Using-the-Integration)
- [Troubleshooting and Support](Troubleshooting-and-Support)
- [Service Status History](Service-Status-History)
