# IQ Battery Device

The **IQ Battery** device is created when battery category/capability is present.  
This page covers controls, sensors, diagnostics, and the backup-history calendar attached to the battery device.

Battery write controls only appear when the account has confirmed owner or installer write access.

## Controls

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `number.enphase_site_<site_id>_battery_reserve` | Number | Battery reserve percentage target. | Integer percent; dynamic min..100 (`1%` step). | Reserve floor used by active profile (not available for `Full Backup` where reserve is fixed to 100%). |
| `switch.enphase_site_<site_id>_charge_battery_from_grid` | Switch | Enable/disable charge-from-grid behavior. | `on`, `off` | `on`: battery can charge from grid (if mode allows). `off`: grid charging disabled. |
| `switch.enphase_site_<site_id>_charge_from_grid_schedule` | Switch | Enable/disable charge-from-grid time window. | `on`, `off` | `on`: schedule window is active. `off`: schedule window ignored. Exposed only on sites where Enphase reports a writable force-schedule toggle. |
| `time.enphase_site_<site_id>_charge_from_grid_start_time` | Time | Start time for charge-from-grid schedule. | `HH:MM` local time. | Start boundary for scheduled grid charging. |
| `time.enphase_site_<site_id>_charge_from_grid_end_time` | Time | End time for charge-from-grid schedule. | `HH:MM` local time. | End boundary for scheduled grid charging. |
| `number.enphase_site_<site_id>_battery_cfg_schedule_limit` | Number | Charge-from-grid schedule limit. | Integer percent (`5..100`). | Maximum charge target used by the active CFG schedule. |
| `switch.enphase_site_<site_id>_discharge_to_grid_schedule` | Switch | Enable/disable discharge-to-grid schedule. | `on`, `off` | `on`: DTG schedule window is active when supported. |
| `time.enphase_site_<site_id>_discharge_to_grid_start_time` | Time | Start time for discharge-to-grid schedule. | `HH:MM` local time. | Start boundary for scheduled discharge-to-grid. |
| `time.enphase_site_<site_id>_discharge_to_grid_end_time` | Time | End time for discharge-to-grid schedule. | `HH:MM` local time. | End boundary for scheduled discharge-to-grid. |
| `number.enphase_site_<site_id>_battery_dtg_schedule_limit` | Number | Discharge-to-grid schedule limit. | Integer percent (`5..100`). | Maximum limit used by the active DTG schedule. |
| `switch.enphase_site_<site_id>_restrict_battery_discharge_schedule` | Switch | Enable/disable restrict-battery-discharge schedule. | `on`, `off` | `on`: RBD schedule window is active when supported. |
| `time.enphase_site_<site_id>_restrict_battery_discharge_start_time` | Time | Start time for restrict-battery-discharge schedule. | `HH:MM` local time. | Start boundary for scheduled battery discharge restriction. |
| `time.enphase_site_<site_id>_restrict_battery_discharge_end_time` | Time | End time for restrict-battery-discharge schedule. | `HH:MM` local time. | End boundary for scheduled battery discharge restriction. |
| `number.enphase_site_<site_id>_battery_rbd_schedule_limit` | Number | Restrict-battery-discharge schedule limit. | Integer percent (`5..100`). | Maximum limit used by the active RBD schedule. |
| `number.enphase_site_<site_id>_battery_shutdown_level` | Number | Very-low SoC shutdown threshold. | Integer percent; dynamic min..max (`1%` step). | Shutdown protection threshold reported by Enphase site settings. |
| `switch.enphase_site_<site_id>_use_battery_after_peak_hours` | Switch | Savings sub-mode toggle when profile is Savings. | `on`, `off` | `on`: prioritize battery use after peak. `off`: disable this savings sub-mode. |

## Calendar entity

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `calendar.enphase_site_<site_id>_backup_history` | Calendar | Historical backup/outage intervals. | Calendar events with timezone-aware start/end. | Exposes backup periods from Enphase backup-history data. |

## Sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `sensor.enphase_site_<site_id>_battery_mode` | Sensor | Battery grid-mode display string. | Common labels: `Import and Export`, `Import Only`, `Export Only`; backend-specific pass-through labels possible. | Human-readable battery grid mode derived from Enphase mode value. |
| `sensor.enphase_site_<site_id>_battery_overall_charge` | Sensor | Aggregate battery charge level. | Numeric percent (`0..100`) or `unknown`/`unavailable`. | Site-level aggregate SoC. |
| `sensor.enphase_site_<site_id>_battery_overall_status` | Sensor | Aggregate battery health/status severity. | `normal`, `warning`, `error`, `unknown` | Worst normalized status across included batteries. |
| `sensor.enphase_site_<site_id>_battery_available_energy` | Sensor | Site battery available energy. | Numeric `kWh` or `unknown`/`unavailable`. | Reported available battery energy. |
| `sensor.enphase_site_<site_id>_battery_available_power` | Sensor | Site battery available power. | Numeric `kW` or `unknown`/`unavailable`. | Reported available battery power. |
| `sensor.enphase_site_<site_id>_battery_last_reported` | Sensor (timestamp) | Latest battery telemetry timestamp. | Timestamp or `unknown`/`unavailable`. | Most recent report among battery members. |
| `sensor.<battery_serial>_charge_level` | Sensor | Per-battery SoC. | Numeric percent (`0..100`) or `unknown`/`unavailable`. | Charge level for an individual battery storage member. |

## Diagnostic sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `sensor.enphase_site_<site_id>_battery_cfg_schedule_status` | Sensor | Charge-from-grid schedule sync status. | `None`, `Pending`, `Active` | Mirrors whether the cloud CFG schedule is absent, waiting for Envoy sync, or active. |
| `sensor.enphase_site_<site_id>_battery_schedule_summary` | Sensor | Combined battery schedule inventory summary. | String count value with attributes. | Exposes all discovered battery schedules plus schedule IDs and normalized schedule objects in attributes. |
| `sensor.enphase_site_<site_id>_battery_cfg_schedules` | Sensor | CFG schedule inventory summary. | String count value with attributes. | CFG schedules discovered from the Enphase battery schedule payload. |
| `sensor.enphase_site_<site_id>_battery_dtg_schedules` | Sensor | DTG schedule inventory summary. | String count value with attributes. | DTG schedules discovered from the Enphase battery schedule payload. |
| `sensor.enphase_site_<site_id>_battery_rbd_schedules` | Sensor | RBD schedule inventory summary. | String count value with attributes. | RBD schedules discovered from the Enphase battery schedule payload. |
| `sensor.<battery_serial>_status` | Sensor | Per-battery IQ Battery LED/runtime state. | `Charging`, `Discharging`, `Idle`, `Unknown` | User-facing runtime state derived from the raw battery `led_status` code; the raw numeric code is exposed in the sensor `state` attribute. |
| `sensor.<battery_serial>_health` | Sensor | Per-battery health. | Numeric percent (when reported). | Parsed battery health/state-of-health value. |
| `sensor.<battery_serial>_cycle_count` | Sensor | Per-battery cycle count. | Integer or `unknown`/`unavailable`. | Reported battery cycle count. |
| `sensor.<battery_serial>_last_reported` | Sensor (timestamp) | Per-battery last report time. | Timestamp or `unknown`/`unavailable`. | Last telemetry time for each battery member. |

## Notes

- `System Profile` select and `Cancel Pending Profile Change` button are attached to the **IQ Gateway** device (see [IQ Gateway Device](IQ-Gateway)).
- Reserve and shutdown ranges are dynamic and come from site capability payloads.
- Battery profile, reserve, storm, shutdown, and charge-from-grid controls stay hidden for read-only accounts. The integration now requires confirmed owner or installer write access before exposing battery write helpers.
- When **Battery Scheduler** is enabled on a supported site, the battery device also exposes a shared schedule editor: `Battery Schedule`, `Battery Schedule Type`, `Battery Schedule Start Time`, `Battery Schedule End Time`, `Battery Schedule Limit`, weekday switches, `Battery Schedule Refresh`, `Battery Schedule Save`, and `Battery Schedule Delete`.
- The shared battery schedule editor uses one form with a `New schedule` option instead of separate create/edit entity sets.
- Existing charge-from-grid start/end/limit helpers can remain editable even when Enphase omits parts of the schedule capability metadata, as long as the site already has a usable CFG schedule to edit.
- `switch.enphase_site_<site_id>_charge_from_grid_schedule` is narrower than the time/limit helpers: it only appears when Enphase exposes the force-schedule toggle itself.
- Battery schedule editor entities and schedule inventory sensors only appear when **Battery Scheduler** is enabled in integration options.
- `sensor.enphase_site_<site_id>_battery_active_microinverters` and `sensor.battery_inventory` were removed in `v2.5.0`.
- `sensor.<battery_serial>_charge_level` no longer exposes the raw `led_status` attribute; use `sensor.<battery_serial>_status` for the mapped runtime state and its raw numeric code.
