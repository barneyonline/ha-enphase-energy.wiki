<img src="images/banners/ac-battery.svg" alt="AC Battery Device banner" width="100%">

The **AC Battery** device was added in **v2.7.5** and is currently **BETA**.

This device only appears when:

- the site reports `BatteryConfig.hasAcb=true`
- the **AC Battery** category is enabled during setup or in integration options

Sleep-mode controls only appear when the account has confirmed owner or installer battery write access.

## Contents

- [Where to find it](#where-to-find-it)
- [Controls](#controls)
- [Sensors](#sensors)
- [Diagnostic sensors](#diagnostic-sensors)
- [Notes](#notes)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Enphase Energy -> Devices -> **AC Battery**.

> **Beta device surface:** AC Battery entities only appear when the site reports `BatteryConfig.hasAcb=true` and the **AC Battery** category is enabled.

## Controls

| Entity | Type | Description |
| --- | --- | --- |
| `switch.enphase_site_<site_id>_ac_battery_sleep_mode` | `Switch` | Requests AC Battery sleep or wake mode for discovered members. `on` requests sleep; `off` requests wake or cancel sleep. Mixed fleet state is exposed through attributes. |
| `select.enphase_site_<site_id>_ac_battery_target_state_of_charge` | `Select` | Chooses the minimum state-of-charge band sent with a sleep request, from `0-5%` through `95-100%`. Defaults to `20-25%` if sleep is enabled without a previous selection. |

## Sensors

| Entity | Type | Description |
| --- | --- | --- |
| `sensor.enphase_site_<site_id>_ac_battery_power` | `Sensor` | Aggregate AC Battery power across discovered batteries in watts. |
| `sensor.<ac_battery_serial>_charge_level` | `Sensor` | Per-battery state of charge in percent. |
| `sensor.<ac_battery_serial>_power` | `Sensor` | Per-battery power in watts. |

## Diagnostic sensors

| Entity | Type | Description |
| --- | --- | --- |
| `sensor.enphase_site_<site_id>_ac_battery_overall_status` | `Sensor` | Site-level AC Battery health summary: `normal`, `warning`, `error`, or `unknown`. |
| `sensor.enphase_site_<site_id>_ac_battery_last_reported` | `Timestamp sensor` | Latest telemetry report time across discovered AC Battery members. |
| `sensor.<ac_battery_serial>_status` | `Sensor` | Normalized status for the individual AC Battery member. |
| `sensor.<ac_battery_serial>_operating_mode` | `Sensor` | Backend-reported operating mode for the AC Battery member. |
| `sensor.<ac_battery_serial>_cycle_count` | `Sensor` | Reported cycle count for the AC Battery member. |
| `sensor.<ac_battery_serial>_last_reported` | `Timestamp sensor` | Last telemetry report time for the individual AC Battery member. Disabled by default. |

## Notes

- AC Battery support is sourced from the legacy Enlighten AC Battery page rather than the JSON BatteryConfig member model, so this surface is marked **BETA**.
- Entity availability requires `BatteryConfig.hasAcb=true` and the **AC Battery** category to be selected. Sleep-mode controls also require confirmed owner or installer battery write access.
- The device exposes both aggregate site-level AC Battery entities and per-battery member entities on the same **AC Battery** device.
- `AC Battery Sleep Mode` writes one sleep or wake request per discovered AC Battery member and then refreshes AC Battery device and telemetry state.
- The sleep-mode switch exposes `sleep_state`, `pending`, and `last_command` attributes.
- `AC Battery Target State of Charge` exposes `selected_sleep_min_soc`. If AC Battery sleep mode is already on or pending, changing the selector re-sends the sleep request with the new target.
- `AC Battery Overall Status` exposes diagnostic attributes such as `battery_count`, `worst_storage_key`, `worst_status`, `sleep_state`, `sleep_state_map`, `sleep_state_raw`, and `last_command`.
- Per-battery charge sensors also expose helpful attributes such as `battery_id`, `part_number`, `phase`, `status_text`, and `sleep_state`.

## Related pages

- [IQ Battery Device](IQ-Battery)
- [Getting Started](Getting-Started#device-selection)
- [Troubleshooting and Support](Troubleshooting-and-Support)
