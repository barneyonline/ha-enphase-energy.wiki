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
- [Attributes](#attributes)
- [Notes](#notes)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Enphase Energy -> Devices -> **AC Battery**.

> **Beta device surface:** AC Battery entities only appear when the site reports `BatteryConfig.hasAcb=true` and the **AC Battery** category is enabled.

## Controls

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| AC Battery Sleep Mode | `Switch` | Requests AC Battery sleep or wake mode for discovered members. `on` requests sleep; `off` requests wake or cancel sleep. Mixed fleet state is exposed through attributes. | <code>switch.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>ac_<wbr>battery_<wbr>sleep_<wbr>mode</code> | <code>sleep_state</code><br><code>pending</code><br><code>last_command</code> |
| AC Battery Target State of Charge | `Select` | Chooses the minimum state-of-charge band sent with a sleep request, from `0-5%` through `95-100%`. Defaults to `20-25%` if sleep is enabled without a previous selection. | <code>select.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>ac_<wbr>battery_<wbr>target_<wbr>state_<wbr>of_<wbr>charge</code> | <code>selected_sleep_min_soc</code> |

## Sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| AC Battery Power | `Sensor` | Aggregate AC Battery power across discovered batteries in watts. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>ac_<wbr>battery_<wbr>power</code> | <code>sampled_at_utc</code><br><code>power_map_w</code> |
| Charge Level | `Sensor` | Per-battery state of charge in percent. | <code>sensor.<wbr>&lt;ac_<wbr>battery_<wbr>serial&gt;_<wbr>charge_<wbr>level</code> | <code>battery_id</code><br><code>part_number</code><br><code>phase</code><br><code>status_text</code><br><code>sleep_state</code> |
| Power | `Sensor` | Per-battery power in watts. | <code>sensor.<wbr>&lt;ac_<wbr>battery_<wbr>serial&gt;_<wbr>power</code> | <code>operating_mode</code><br><code>last_reported_utc</code> |

## Diagnostic sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| AC Battery Overall Status | `Sensor` | Site-level AC Battery health summary: `normal`, `warning`, `error`, or `unknown`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>ac_<wbr>battery_<wbr>overall_<wbr>status</code> | <code>battery_count</code><br><code>worst_storage_key</code><br><code>worst_status</code><br><code>sleep_state</code><br><code>last_command</code> |
| AC Battery Last Reported | `Timestamp sensor` | Latest telemetry report time across discovered AC Battery members. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>ac_<wbr>battery_<wbr>last_<wbr>reported</code> | <code>latest_reported_device</code><br><code>without_last_report_count</code><br><code>total_batteries</code> |
| Status | `Sensor` | Normalized status for the individual AC Battery member. | <code>sensor.<wbr>&lt;ac_<wbr>battery_<wbr>serial&gt;_<wbr>status</code> | <code>battery_id</code><br><code>status_text</code><br><code>sleep_state</code><br><code>sleep_control_label</code> |
| Operating Mode | `Sensor` | Backend-reported operating mode for the AC Battery member. | <code>sensor.<wbr>&lt;ac_<wbr>battery_<wbr>serial&gt;_<wbr>operating_<wbr>mode</code> | <code>status_text</code><br><code>sleep_state</code> |
| Cycle Count | `Sensor` | Reported cycle count for the AC Battery member. | <code>sensor.<wbr>&lt;ac_<wbr>battery_<wbr>serial&gt;_<wbr>cycle_<wbr>count</code> | - |
| Last Reported | `Timestamp sensor` | Last telemetry report time for the individual AC Battery member. Disabled by default. | <code>sensor.<wbr>&lt;ac_<wbr>battery_<wbr>serial&gt;_<wbr>last_<wbr>reported</code> | - |

## Attributes

| Attribute(s) | Applies to | Description |
| --- | --- | --- |
| `sleep_state`, `pending`, `last_command` | AC Battery Sleep Mode | Current sleep/wake state, pending write state, and last command metadata. |
| `selected_sleep_min_soc` | AC Battery Target State of Charge | Minimum state-of-charge band selected for sleep requests. |
| `sampled_at_utc`, `power_map_w` | AC Battery Power | Aggregate sample time and per-battery power map. |
| `battery_id`, `part_number`, `phase`, `status_text`, `sleep_state` | Charge Level | Per-battery identity and state metadata. |
| `operating_mode`, `last_reported_utc` | Power | Per-battery operating mode and latest telemetry time. |
| `battery_count`, `worst_storage_key`, `worst_status`, `sleep_state`, `last_command` | AC Battery Overall Status | Aggregate AC Battery health and control context. |
| `latest_reported_device`, `without_last_report_count`, `total_batteries` | AC Battery Last Reported | Reporting summary for discovered AC Battery members. |
| `sleep_control_class`, `sleep_control_label` | Status | Sleep-control classification and display label from AC Battery telemetry. |

## Notes

### Availability

- AC Battery support is sourced from the legacy Enlighten AC Battery page rather than the JSON BatteryConfig member model, so this surface is marked **BETA**.
- Entities require `BatteryConfig.hasAcb=true` and the **AC Battery** category to be selected.
- Sleep-mode controls also require confirmed owner or installer battery write access.
- In v4.3.0, aggregate **AC Battery Power** expires after 30 minutes without a successful AC Battery telemetry update, even when other site services still respond.

### Entity layout

- The **AC Battery** device contains both aggregate site-level entities and per-battery member entities.
- Aggregate entities summarize the AC Battery fleet; per-battery entities expose individual battery charge, power, status, operating mode, cycle count, and last-reported state.

### Controls and attributes

- `AC Battery Sleep Mode` writes one sleep or wake request per discovered AC Battery member, then refreshes AC Battery device and telemetry state.
- If AC Battery sleep mode is already on or pending, changing `AC Battery Target State of Charge` re-sends the sleep request with the new target.
- Attribute details are summarized in the entity table and expanded in [Attributes](#attributes).

## Related pages

- [IQ Battery Device](IQ-Battery)
- [Getting Started](Getting-Started#device-selection)
- [Troubleshooting and Support](Troubleshooting-and-Support)
