The **IQ Battery** device is created when battery category/capability is present.  
This page covers controls, sensors, diagnostics, and the backup-history calendar attached to the battery device.

Battery write controls only appear when the account has confirmed owner or installer write access.

## Controls

| Entity | Type | Description |
| --- | --- | --- |
| `number.enphase_site_<site_id>_battery_reserve` | `Number` | Battery reserve target in percent. Uses dynamic site capability limits and is fixed at `100%` when `Full Backup` is active. |
| `switch.enphase_site_<site_id>_charge_battery_from_grid` | `Switch` | Enables or disables grid charging when the active mode allows it. |
| `switch.enphase_site_<site_id>_charge_from_grid_schedule` | `Switch` | Turns the charge-from-grid schedule window on or off when Enphase exposes a writable force-schedule toggle. |
| `switch.enphase_site_<site_id>_discharge_to_grid_schedule` | `Switch` | Enables or disables the discharge-to-grid schedule window when supported. |
| `switch.enphase_site_<site_id>_restrict_battery_discharge_schedule` | `Switch` | Enables or disables the restrict-battery-discharge schedule window when supported. |
| `number.enphase_site_<site_id>_battery_shutdown_level` | `Number` | Very-low state-of-charge shutdown threshold reported by Enphase site settings. |
| `switch.enphase_site_<site_id>_use_battery_after_peak_hours` | `Switch` | Savings sub-mode helper that prioritizes battery use after peak hours when the current profile supports it. |

## Battery scheduler editor controls

These entities appear when **Battery Scheduler** is enabled and the site exposes compatible Enphase battery schedule APIs.

| Entity | Type | Description |
| --- | --- | --- |
| `select.enphase_site_<site_id>_battery_schedule` | `Select` | Picks an existing battery schedule or switches the editor into `New schedule` mode. |
| `select.enphase_site_<site_id>_battery_schedule_type` | `Select` | Chooses the schedule family for the shared editor: charge from grid (`cfg`), discharge to grid (`dtg`), or restrict battery discharge (`rbd`). |
| `time.enphase_site_<site_id>_battery_schedule_start_time` | `Time` | Start boundary for the selected or new schedule in local `HH:MM` time. |
| `time.enphase_site_<site_id>_battery_schedule_end_time` | `Time` | End boundary for the selected or new schedule in local `HH:MM` time. |
| `number.enphase_site_<site_id>_battery_schedule_limit` | `Number` | Charge or discharge limit stored on the selected or new schedule. Uses integer percent values from `5..100`. |
| `switch.enphase_site_<site_id>_battery_schedule_monday` through `switch.enphase_site_<site_id>_battery_schedule_sunday` | `Switch` | Weekday flags for the shared editor. Turn a day on to include it in the schedule. |
| `button.enphase_site_<site_id>_battery_schedule_refresh` | `Button` | Reloads battery schedules and refreshes schedule summary sensors from Enphase. |
| `button.enphase_site_<site_id>_battery_schedule_save` | `Button` | Creates or updates the currently selected battery schedule. |
| `button.enphase_site_<site_id>_battery_schedule_delete` | `Button` | Removes the selected schedule and is unavailable in create mode. |

## Calendar entity

- `calendar.enphase_site_<site_id>_backup_history`: `Calendar`. Historical backup and outage intervals exposed as timezone-aware events from Enphase backup-history data.

## Sensors

| Entity | Type | Description |
| --- | --- | --- |
| `sensor.enphase_site_<site_id>_battery_mode` | `Sensor` | Human-readable battery grid mode, usually `Import and Export`, `Import Only`, or `Export Only`, with backend-specific labels passed through when needed. |
| `sensor.enphase_site_<site_id>_battery_overall_charge` | `Sensor` | Aggregate site battery state of charge in percent. |
| `sensor.enphase_site_<site_id>_battery_overall_status` | `Sensor` | Worst normalized health or severity state across included batteries: `normal`, `warning`, `error`, or `unknown`. |
| `sensor.enphase_site_<site_id>_battery_available_energy` | `Sensor` | Reported site battery available energy in `kWh`. |
| `sensor.enphase_site_<site_id>_battery_available_power` | `Sensor` | Reported site battery available power in `kW`. |
| `sensor.enphase_site_<site_id>_battery_last_reported` | `Timestamp sensor` | Most recent telemetry report time across battery members. |
| `sensor.<battery_serial>_charge_level` | `Sensor` | Per-battery state of charge for an individual storage member. |

## Diagnostic sensors

| Entity | Type | Description |
| --- | --- | --- |
| `sensor.enphase_site_<site_id>_battery_cfg_schedule_status` | `Sensor` | Charge-from-grid schedule sync state: `None`, `Pending`, or `Active`. |
| `sensor.enphase_site_<site_id>_battery_schedule_summary` | `Sensor` | Combined battery schedule inventory summary with schedule IDs and normalized schedule objects in attributes. |
| `sensor.enphase_site_<site_id>_battery_cfg_schedules` | `Sensor` | Inventory summary for charge-from-grid schedules discovered from the Enphase battery schedule payload. |
| `sensor.enphase_site_<site_id>_battery_dtg_schedules` | `Sensor` | Inventory summary for discharge-to-grid schedules discovered from the Enphase battery schedule payload. |
| `sensor.enphase_site_<site_id>_battery_rbd_schedules` | `Sensor` | Inventory summary for restrict-battery-discharge schedules discovered from the Enphase battery schedule payload. |
| `sensor.<battery_serial>_status` | `Sensor` | Per-battery runtime state derived from the raw `led_status` code, typically `Charging`, `Discharging`, `Idle`, or `Unknown`. |
| `sensor.<battery_serial>_health` | `Sensor` | Per-battery health or state-of-health value when reported. |
| `sensor.<battery_serial>_cycle_count` | `Sensor` | Reported cycle count for the battery member. |
| `sensor.<battery_serial>_last_reported` | `Timestamp sensor` | Last telemetry report time for the battery member. |

## Notes

- `System Profile` select and `Cancel Pending Profile Change` button are attached to the **IQ Gateway** device (see [IQ Gateway Device](IQ-Gateway)).
- Reserve and shutdown ranges are dynamic and come from site capability payloads.
- Battery reserve, shutdown, charge-from-grid, discharge-to-grid, restrict-discharge, and schedule editor controls require confirmed owner or installer battery write access.
- When **Battery Scheduler** is enabled on a supported site, the battery device also exposes a shared schedule editor: `Battery Schedule`, `Battery Schedule Type`, `Battery Schedule Start Time`, `Battery Schedule End Time`, `Battery Schedule Limit`, weekday switches, `Battery Schedule Refresh`, `Battery Schedule Save`, and `Battery Schedule Delete`.
- The shared battery schedule editor uses one form with a `New schedule` option instead of separate create/edit entity sets.
- The older standalone CFG/DTG/RBD battery time and limit entities are no longer part of the active battery surface. Current start/end/limit values are exposed as attributes on the related schedule-family switches, and edits go through the shared editor or `enphase_ev.update_cfg_schedule`.
- `switch.enphase_site_<site_id>_charge_from_grid_schedule` is narrower than the shared editor: it only appears when Enphase exposes the force-schedule toggle itself.
- Deleting the last charge-from-grid schedule also sends the follow-up BatteryConfig disable write that Enphase expects, so the CFG family can leave `Pending` even when no replacement window remains.
- Battery schedule editor entities and schedule inventory sensors only appear when **Battery Scheduler** is enabled in integration options.
- A generic type-inventory sensor is not created for IQ Battery; use the dedicated battery sensors and per-member battery sensors on this page.
- `sensor.<battery_serial>_charge_level` no longer exposes the raw `led_status` attribute; use `sensor.<battery_serial>_status` for the mapped runtime state and its raw numeric code.

## Scheduler workflow

Battery scheduler support is optional and independent from EV charger schedule sync.

| Step | Screenshot |
| --- | --- |
| 1. Open integration options for **Enphase Energy**. | <img src="images/options-bottom.png" alt="Options dialog showing scheduler toggles" width="420"> |
| 2. Enable **Battery Scheduler**. | <img src="images/options-bottom.png" alt="Battery Scheduler option" width="420"> |
| 3. Save and wait for the next refresh. | <img src="images/options-saved-success.png" alt="Options saved successfully" width="420"> |

When enabled on supported battery sites, the **IQ Battery** device gains the shared schedule editor and schedule inventory sensors listed above.

For automations, use `enphase_ev.force_refresh`, `add_schedule`, `update_schedule`, `delete_schedule`, and `validate_schedule`. Weekdays use Monday=`1` through Sunday=`7`.

### Scheduler troubleshooting

- If battery schedule entities do not appear, confirm **Battery Scheduler** is enabled, the site exposes compatible battery schedule APIs, and the account has confirmed owner/installer battery write access.
- `update_cfg_schedule` remains the simpler CFG-only helper when you want to update the existing charge-from-grid window without selecting a schedule ID.
- Battery schedule CRUD supports the Enphase battery schedule families `cfg`, `dtg`, and `rbd`.
