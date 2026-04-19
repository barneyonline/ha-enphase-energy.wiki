# Using the Integration

## Common tasks

- [Entities and services reference](Using-the-Integration#entities-and-services)
- [Battery and grid controls](Battery-and-Grid-Controls)
- [Device model and migration](Device-Model-and-Migration)
- [Envoy history migration](Envoy-History-Migration)
- [Inventory and microinverters](IQ-Microinverters)
- [Energy dashboard](Using-the-Integration#energy-dashboard)
- [EV charger usage](Using-the-Integration#ev-charger-usage)
- [Battery scheduler](Using-the-Integration#battery-scheduler)
- [Degraded services and repair issues](Troubleshooting-and-Support#degraded-enphase-subservices)
- [Automation examples](Automation-Examples)

## Entities and services

Entity details are organized by device. For controls, sensors, diagnostics, and state meanings, use:

- [Enphase Cloud Device](Enphase-Cloud)
- [IQ Gateway Device](IQ-Gateway)
- [IQ Battery Device](IQ-Battery)
- [AC Battery Device](AC-Battery)
- [IQ EV Charger Device](IQ-EV-Charger)
- [IQ Microinverters Device](IQ-Microinverters)
- [Heat Pump Device](Heat-Pump)
- [Generator Device](Generator)

### Services (actions)

- `enphase_ev.start_charging`: Starts charging on selected charger entity or device targets. Optional advanced fields: `charging_level`, `connector_id`.
- `enphase_ev.stop_charging`: Stops charging on selected charger entity or device targets. No extra fields.
- `enphase_ev.trigger_message`: Triggers an OCPP message on selected chargers. Requires `requested_message`; `site_id` is optional.
- `enphase_ev.clear_reauth_issue`: Clears auth-related repair issues after recovery, including `reauth_required` and `auth_blocked`. Optional field: `site_id`.
- `enphase_ev.start_live_stream`: Requests faster cloud updates for a short period. Optional field: `site_id`.
- `enphase_ev.stop_live_stream`: Stops the requested cloud live-stream mode. Optional field: `site_id`.
- `enphase_ev.sync_schedules`: Refreshes Enphase schedules and scheduler editor state. Optional field: `device_id`.
- `enphase_ev.update_cfg_schedule`: Atomically updates charge-from-grid `start_time`, `end_time`, and/or `limit`. At least one is required; `site_id` is optional.
- `enphase_ev.force_refresh`: Refreshes battery schedule data from Enphase immediately. Optional fields: `site_id`, `config_entry_id`.
- `enphase_ev.add_schedule`: Creates a battery schedule for `cfg`, `dtg`, or `rbd`. Requires `schedule_type`, `start_time`, `end_time`, `limit`, and `days`; `site_id` or `config_entry_id` is optional.
- `enphase_ev.update_schedule`: Updates an existing battery schedule by ID. Requires `schedule_id`, `schedule_type`, `start_time`, `end_time`, `limit`, `days`, and `confirm`; `site_id` or `config_entry_id` is optional.
- `enphase_ev.delete_schedule`: Deletes one or more battery schedules. Requires `confirm` plus `schedule_id` or `schedule_ids`; `site_id` or `config_entry_id` is optional.
- `enphase_ev.validate_schedule`: Checks whether battery schedule editing is available for a schedule family. Requires `schedule_type`; `site_id` or `config_entry_id` is optional.
- `enphase_ev.request_grid_toggle_otp`: Requests one-time code delivery for grid changes. Optional field: `site_id`.
- `enphase_ev.set_grid_mode`: Changes site grid mode using OTP validation. Requires `mode` and `otp`; `site_id` is optional.

### Notes

- Integration display name is **Enphase Energy**; domain stays `enphase_ev`.
- Type-device parenting can adjust as inventory refreshes.
- Category toggles and migration behavior are documented in [Device Model and Migration](Device-Model-and-Migration).

![Integration entry overview](images/integration-entry.png)

## Battery and grid controls

Use [Battery and Grid Controls](Battery-and-Grid-Controls) as the canonical guide for:

- System Profile and Battery Reserve controls
- Charge-from-grid scheduling plus battery schedule editor/supporting services
- `Battery CFG Schedule Status`, battery schedule summary sensors, and atomic CFG schedule updates
- Backup history calendar
- OTP-gated grid mode actions

## Inventory and microinverters

Use [IQ Microinverters Device](IQ-Microinverters) for type-inventory diagnostics and microinverter behavior.

## Behaviours

Device-level state definitions are maintained on device pages:

- [IQ EV Charger Device](IQ-EV-Charger): connector statuses, charge mode states, charger auth, Storm Guard EV state
- [IQ Gateway Device](IQ-Gateway): storm alert, system-profile status, grid mode, and blocked-reason attributes
- [AC Battery Device](AC-Battery): beta sleep-mode controls, target state-of-charge selector, telemetry sensors, and diagnostics
- [Heat Pump Device](Heat-Pump): runtime state, connectivity status, SG-Ready mode/activity, HEMS-backed power telemetry, and daily-energy entities

### Runtime notes

- `Heat Pump Runtime Status` reflects runtime activity (`Idle`/`Running`), while `Heat Pump Connectivity Status` covers inventory health/reporting (`Normal`, `Warning`, `Not Reporting`, etc.).
- `Heat Pump Daily Energy` reflects the current site-local day from `/pv/systems/<site>/today`. Optional daily grid/solar/battery breakdown sensors remain disabled-by-default diagnostics sourced from the HEMS daily-consumption endpoint.
- `AC Battery` support is new in `v2.7.5` and currently **BETA**. The category appears only on sites where Enphase reports `BatteryConfig.hasAcb=true`.
- AC Battery sleep-mode controls require confirmed owner or installer battery write access, the same as other battery write helpers.

## Energy dashboard

Site energy flow sensors live on the **Enphase Cloud** device and are enabled by default.
Existing installations are migrated to this placement automatically.

If you are moving from the core Enphase Envoy integration and want to preserve long-term statistics under the existing Energy dashboard `entity_id` values, use the optional [Envoy History Migration](Envoy-History-Migration) assistant from the integration Options flow before remapping dashboard entities.

In Settings -> Dashboards -> Energy, map:

- Grid Consumption -> Site Grid Import
- Return to Grid -> Site Grid Export
- Solar Production -> Site Solar Production
- Battery Charge / Discharge -> Site Battery Charge and Site Battery Discharge

Site Consumption is available for total usage dashboards but is optional for Energy.

For live dashboard cards, graphs, or automation conditions, the cloud device can also expose:

- `Current Production Power`
- `Current Grid Power`
- `Current Battery Power`

`Current Grid Power` is signed: positive means grid import and negative means grid export. `Current Battery Power` is also signed: positive means battery discharge and negative means battery charge.

These live power sensors are informational and are not used for Energy Dashboard totals.  
The derived grid/battery power sensors stay unavailable until the first real lifetime-energy interval arrives after startup or restore, which avoids showing lifetime totals as instantaneous watts or impossible startup spikes. `Current Production Power` also keeps the last good live sample if the upstream live-power payload is temporarily malformed.

Additional lifetime-energy sensors can appear when supported by your site payloads:

- `Site EVSE Charging`
- `Site Heat Pump Consumption`
- `Site Water Heater Consumption`

Optional Heat Pump and Water Heater lifetime entities are only created when those channels are present in the current lifetime-energy/HEMS payloads; unsupported channels are skipped and stale entities are removed.

![Site energy sensors enabled](images/site-energy-sensors.png)

## EV charger usage

Use [IQ EV Charger Device](IQ-EV-Charger) as the canonical page for:

- Charge mode, charging amps, connector status, charging controls, and charger diagnostics
- Storm Guard EV Charge, Use Battery for EV Charging, Auth via App, and charger authentication
- EV charger scheduler editor entities and schedule behavior
- Charger-specific troubleshooting notes and state meanings

Use [IQ Gateway Device](IQ-Gateway) for site-level Storm Guard, storm alerts, and profile status. Use [Battery and Grid Controls](Battery-and-Grid-Controls) for battery and grid workflows.

## Battery scheduler

Scheduler support is optional and now splits into separate EV charger and battery surfaces.

1. Open integration options for **Enphase Energy**.
2. Enable **Battery Scheduler**.
3. Save and wait for the next refresh.

When enabled on supported battery sites, the **IQ Battery** device gains:

- `Battery Schedule Summary` plus per-family `Battery CFG Schedules`, `Battery DTG Schedules`, and `Battery RBD Schedules` diagnostic sensors.
- A shared editor surface using `Battery Schedule`, `Battery Schedule Type`, `Battery Schedule Start Time`, `Battery Schedule End Time`, `Battery Schedule Limit`, weekday switches, and `Battery Schedule Save` / `Battery Schedule Delete`.
- `Battery Schedule Refresh` for a targeted cloud refresh without waiting for the normal poll cycle.
- Existing CFG/DTG/RBD schedule switches remain available; their current start/end/limit values are exposed as attributes on the schedule-family switch entities rather than as standalone time/limit helpers.

For automations, use `enphase_ev.force_refresh`, `add_schedule`, `update_schedule`, `delete_schedule`, and `validate_schedule`. Weekdays use Monday=`1` through Sunday=`7`.

Battery schedule support is documented in more detail on [Battery and Grid Controls](Battery-and-Grid-Controls).

### Battery scheduler troubleshooting

- If battery schedule entities do not appear, confirm **Battery Scheduler** is enabled, the site exposes compatible battery schedule APIs, and the account has confirmed owner/installer battery write access.
- `update_cfg_schedule` remains the simpler CFG-only helper when you want to update the existing charge-from-grid window without selecting a schedule ID.
- Battery schedule CRUD supports the Enphase battery schedule families `cfg`, `dtg`, and `rbd`.

## Degraded services and repair issues

Detailed behavior and repair issue mappings live on [Troubleshooting and Support](Troubleshooting-and-Support#degraded-enphase-subservices).

## Screenshots

![Controls card](images/controls-card.png)
![Sensors card](images/sensors-card.png)
![Diagnostic card](images/diagnostic-card.png)

## Automation examples

Use [Automation Examples](Automation-Examples) for complete service-call snippets and automation recipes.
