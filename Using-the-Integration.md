# Using the Integration

## Common tasks

- [Entities and services reference](Using-the-Integration#entities-and-services)
- [Battery and grid controls](Battery-and-Grid-Controls)
- [Device model and migration](Device-Model-and-Migration)
- [Envoy history migration](Envoy-History-Migration)
- [Inventory and microinverters](Inventory-and-Microinverters)
- [Energy dashboard](Using-the-Integration#energy-dashboard)
- [Storm Guard and storm alerts](Using-the-Integration#storm-guard-and-storm-alerts)
- [Green charging and authentication](Using-the-Integration#green-charging-and-authentication)
- [Scheduler support](Using-the-Integration#scheduler-support)
- [Degraded services and repair issues](Troubleshooting-and-Support#degraded-enphase-subservices)
- [Automation examples](Automation-Examples)

## Entities and services

Entity details are organized by device. For controls, sensors, diagnostics, and state meanings, use:

- [Enphase Cloud Device](Enphase-Cloud)
- [IQ Gateway Device](IQ-Gateway)
- [IQ System Controller Device](IQ-System-Controller)
- [IQ Battery Device](IQ-Battery)
- [AC Battery Device](AC-Battery)
- [IQ EV Charger Device](IQ-EV-Charger)
- [IQ Microinverters Device](IQ-Microinverters)
- [Heat Pump Device](Heat-Pump)
- [Generator Device](Generator)

### Services (actions)

| Action | Description | Fields |
| --- | --- | --- |
| `enphase_ev.start_charging` | Start charging on selected charger entity/device targets. | Advanced: `charging_level` (optional), `connector_id` (optional). |
| `enphase_ev.stop_charging` | Stop charging on selected charger entity/device targets. | None |
| `enphase_ev.trigger_message` | Trigger OCPP message on selected chargers. | `requested_message` (required), `site_id` (optional). |
| `enphase_ev.clear_reauth_issue` | Clear site auth-related repair issues after recovery (`reauth_required` and `auth_blocked`). | `site_id` (optional). |
| `enphase_ev.start_live_stream` | Request faster cloud updates briefly. | `site_id` (optional). |
| `enphase_ev.stop_live_stream` | Stop cloud stream request. | `site_id` (optional). |
| `enphase_ev.sync_schedules` | Refresh Enphase schedules and helper state. | `device_id` (optional). |
| `enphase_ev.update_cfg_schedule` | Update charge-from-grid schedule start time, end time, and/or charge limit in one atomic write. | `start_time`, `end_time`, `limit` optional; at least one required. `site_id` optional. |
| `enphase_ev.force_refresh` | Refresh battery schedule data from the Enphase cloud immediately. | `site_id` or `config_entry_id` optional. |
| `enphase_ev.add_schedule` | Create a battery schedule for `cfg`, `dtg`, or `rbd`. | `schedule_type`, `start_time`, `end_time`, `limit`, `days` required; `site_id` or `config_entry_id` optional. |
| `enphase_ev.update_schedule` | Update an existing battery schedule by schedule ID. | `schedule_id`, `schedule_type`, `start_time`, `end_time`, `limit`, `days`, `confirm` required; `site_id` or `config_entry_id` optional. |
| `enphase_ev.delete_schedule` | Delete one or more battery schedules. | `confirm` required plus `schedule_id` or `schedule_ids`; `site_id` or `config_entry_id` optional. |
| `enphase_ev.validate_schedule` | Check whether battery schedule editing is available for a battery schedule family. | `schedule_type` required; `site_id` or `config_entry_id` optional. |
| `enphase_ev.request_grid_toggle_otp` | Request one-time code delivery for grid changes. | `site_id` (optional). |
| `enphase_ev.set_grid_mode` | Change site grid mode using OTP validation flow. | `mode` + `otp` required, `site_id` optional. |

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

Use [Device Inventory and Microinverters](Inventory-and-Microinverters) for type-inventory diagnostics and microinverter behavior.

## Behaviours

Device-level state definitions are maintained on device pages:

- [IQ EV Charger Device](IQ-EV-Charger): connector statuses, charge mode states, charger auth, Storm Guard EV state
- [IQ Gateway Device](IQ-Gateway): storm alert and system-profile status
- [IQ System Controller Device](IQ-System-Controller): grid mode and blocked-reason attributes
- [AC Battery Device](AC-Battery): beta sleep-mode controls, target state-of-charge selector, telemetry sensors, and diagnostics
- [Heat Pump Device](Heat-Pump): runtime state, connectivity status, SG-Ready mode/activity, HEMS-backed power telemetry, and daily-energy entities

### Runtime notes

- `Connector Status` includes reason and status-info attributes for automation branching.
- Charging amps changes during an active session trigger a pause/restart so the new limit applies.
- Safe-limit mode is surfaced via `Set Amps` attributes (`safe_limit_state`, `safe_limit_active`).
- Charger diagnostics now preserve more config and gateway metadata, including default charge level, phase-switch config, and gateway connectivity details when Enphase provides them.
- Start/Stop actions require the EV to be plugged in.
- Start failures trigger fast refresh so dashboard/switch state reverts quickly.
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

## Storm Guard and storm alerts

State and option details are documented on [IQ Gateway Device](IQ-Gateway) and [IQ EV Charger Device](IQ-EV-Charger).
This section focuses on behavior and availability.

The integration exposes Storm Guard as one site switch, one per-charger switch, one IQ Gateway button, and storm sensors:

- **Storm Guard** (site switch)
- **Storm Guard EV Charge** (charger switch)
- **Storm Alert Opt Out** (site button)
- **Storm Guard** (charger sensor mirror)
- **Storm Alert** (site diagnostic sensor)

Availability notes:

- If BatteryConfig does not return Storm Guard capability/state, controls remain unavailable.
- Storm Guard may not be available in all regions; when unavailable in your region, it appears as unavailable.
- Storm Guard EV Charge is exposed per charger but backs a site-level setting.
- While a Storm Guard write is pending, the charger Storm Guard sensor state shows `Updating`.
- Storm Alert sensor `Active` reflects alerts that are not opted out/inactive.
- Storm Alert Opt Out sends one request per active alert and no-ops when there are no active alerts.

![Storm Guard site switch](images/storm-guard-site-switch.png)
![Storm Guard EV Charge switch](images/storm-guard-ev-charge-switch.png)
![Storm Guard State sensor](images/storm-guard-state-sensor.png)
![Storm Alert sensor](images/storm-alert-sensor.png)

## Green charging and authentication

### Use Battery for EV Charging

A **Use Battery for EV Charging** switch appears for chargers that report support. When enabled and charge mode is **Green**, charging can supplement solar with battery power.

![Use Battery for EV Charging switch](images/use-battery-for-ev-charging.png)

### Charger authentication (App/RFID)

The integration exposes **Charger Authentication** plus **Auth via App** controls.

- Charger Authentication indicates app/RFID requirements/support.
- Auth via App toggles app-based auth directly in Home Assistant.
- Full state meanings and options are on [IQ EV Charger Device](IQ-EV-Charger).

![Auth via App switch](images/auth-via-app-switch.png)
![Charger Authentication sensor details](images/charger-authentication-sensor.png)

## Scheduler support

Scheduler support is optional and now splits into separate EV charger and battery surfaces.

### EV Charger Scheduler

1. Open integration options for **Enphase Energy**.
2. Enable **EV Charger Scheduler**.
3. Save and wait for sync.

When enabled, Home Assistant schedule helpers are created for Enphase `CUSTOM` charger schedules.

### View and edit schedules

- Open schedule helpers to edit days/time blocks.
- Changes sync back to Enphase.

![Schedule editor](images/schedule-editor.png)
![Schedule entity settings](images/schedule-entity-settings.png)

### Enable or disable a schedule

- Each schedule has a switch entity (`<Schedule Name>`).
- Toggle the switch to enable/disable it in Enphase.

![Schedule switch detail](images/schedule-switch-detail.png)
![Schedule switches in controls card](images/controls-scheduler-switches.png)

### Troubleshooting

- If charger schedules do not appear, confirm **EV Charger Scheduler** is enabled and wait for a cycle.
- Only Enphase `CUSTOM` charger schedules are editable from Home Assistant.

### Battery Scheduler

1. Open integration options for **Enphase Energy**.
2. Enable **Battery Scheduler**.
3. Save and wait for the next refresh.

When enabled on supported battery sites, the **IQ Battery** device gains:

- `Battery Schedule Summary` plus per-family `Battery CFG Schedules`, `Battery DTG Schedules`, and `Battery RBD Schedules` diagnostic sensors.
- A shared editor surface using `Battery Schedule`, `Battery Schedule Type`, `Battery Schedule Start Time`, `Battery Schedule End Time`, `Battery Schedule Limit`, weekday switches, and `Battery Schedule Save` / `Battery Schedule Delete`.
- `Battery Schedule Refresh` for a targeted cloud refresh without waiting for the normal poll cycle.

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
