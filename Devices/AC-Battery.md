# AC Battery Device

The **AC Battery** device was added in **v2.7.5** and is currently **BETA**.

This device only appears when:

- the site reports `BatteryConfig.hasAcb=true`
- the **AC Battery** category is enabled during setup or in integration options

Sleep-mode controls only appear when the account has confirmed owner or installer battery write access.

## Controls

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `switch.enphase_site_<site_id>_ac_battery_sleep_mode` | Switch | Requests AC Battery sleep or wake mode for discovered AC Battery members. | `on`, `off` | `on`: requests sleep mode. `off`: requests wake/cancel sleep. If some batteries disagree during refresh, the switch can still show on while the underlying `sleep_state` attribute reports `mixed`. |
| `select.enphase_site_<site_id>_ac_battery_target_state_of_charge` | Select | Target minimum state of charge used when sleep mode is requested. | `0-5%`, `5-10%`, ..., `95-100%` | Selects the `sleep_min_soc` band sent with the sleep request. If sleep is turned on without a previous selection, the integration defaults to `20-25%` (`sleep_min_soc=20`). |

## Sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `sensor.enphase_site_<site_id>_ac_battery_power` | Sensor | Aggregate AC Battery power across discovered batteries. | Numeric watts (`W`) or `unknown`/`unavailable`. | Combined AC Battery power from the current AC Battery telemetry snapshot. |
| `sensor.<ac_battery_serial>_charge_level` | Sensor | Per-battery state of charge. | Numeric percent (`0..100`) or `unknown`/`unavailable`. | Current charge percentage for an individual AC Battery. |
| `sensor.<ac_battery_serial>_power` | Sensor | Per-battery power. | Numeric watts (`W`) or `unknown`/`unavailable`. | Current power for the individual AC Battery member. |

## Diagnostic sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `sensor.enphase_site_<site_id>_ac_battery_overall_status` | Sensor | Site-level AC Battery health/status summary. | `normal`, `warning`, `error`, `unknown` | Worst normalized status across discovered AC Battery members. |
| `sensor.enphase_site_<site_id>_ac_battery_last_reported` | Sensor (timestamp) | Latest AC Battery telemetry timestamp. | Timestamp or `unknown`/`unavailable`. | Most recent last-reported time across discovered AC Battery members. |
| `sensor.<ac_battery_serial>_status` | Sensor | Per-battery status summary. | `normal`, `warning`, `error`, `unknown` | Normalized status for the specific AC Battery member. |
| `sensor.<ac_battery_serial>_operating_mode` | Sensor | Per-battery operating mode. | Backend text values. | Reported operating mode for that AC Battery member. |
| `sensor.<ac_battery_serial>_cycle_count` | Sensor | Per-battery cycle count. | Integer or `unknown`/`unavailable`. | Reported cycle count for the battery. |
| `sensor.<ac_battery_serial>_last_reported` | Sensor (timestamp) | Per-battery last report time. | Timestamp or `unknown`/`unavailable`. | Last telemetry time for the specific AC Battery member. Disabled by default. |

## Notes

- AC Battery support is sourced from legacy Enlighten web routes rather than the JSON BatteryConfig member model, so this surface is marked **BETA**.
- Discovery and category visibility are gated by `BatteryConfig.hasAcb=true`.
- The device exposes both aggregate site-level AC Battery entities and per-battery member entities on the same **AC Battery** device.
- `AC Battery Sleep Mode` writes one sleep or wake request per discovered AC Battery member and then refreshes AC Battery device and telemetry state.
- The sleep-mode switch exposes diagnostic attributes including `sleep_state`, `pending`, `selected_sleep_min_soc`, `sleep_state_raw`, and `last_command`.
- `AC Battery Overall Status` exposes diagnostic attributes such as `battery_count`, `worst_storage_key`, `sleep_state`, `selected_sleep_min_soc`, `control_pending`, and `last_command`.
- `AC Battery Target State of Charge` updates the stored `sleep_min_soc` selection immediately. If AC Battery sleep mode is already on or pending, changing the selector re-sends the sleep request with the new target.
- Per-battery charge sensors also expose helpful attributes such as `battery_id`, `part_number`, `phase`, `status_text`, and `sleep_state`.
