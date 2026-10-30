<img src="images/banners/enphase-style/heat-pump.png" alt="Heat Pump Device banner" width="100%">

The **Heat Pump** device appears when dedicated HEMS inventory or fallback inventory exposes active heat-pump members.

## Contents

- [Where to find it](#where-to-find-it)
- [Controls](#controls)
- [Sensors](#sensors)
- [Diagnostic sensors](#diagnostic-sensors)
- [Attributes](#attributes)
- [Notes](#notes)
  - [Availability](#availability)
  - [Energy and runtime data](#energy-and-runtime-data)
  - [Diagnostics and degraded data](#diagnostics-and-degraded-data)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Enphase Energy -> Devices -> **Heat Pump**.

## Controls

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| None | - | No controls are exposed on this device. | - | - |

## Sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Heat Pump Status | `Sensor` | Runtime activity from the HEMS heat-pump runtime endpoint. Common values are `Idle` and `Running`, though raw backend text can appear. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>heat_<wbr>pump_<wbr>status</code> | <code>device_uid</code><br><code>heatpump_status_raw</code><br><code>sg_ready_mode_raw</code><br><code>sg_ready_active</code><br><code>source</code> |
| Heat Pump Power | `Sensor` | Current heat-pump power in watts from HEMS timeseries. The integration prefers member `device_uid` values and can infer a usable interval when the payload omits or loosely types `interval_minutes`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>heat_<wbr>pump_<wbr>power</code> | <code>sampled_at_utc</code><br><code>device_uid</code><br><code>source</code><br><code>raw_power_w</code><br><code>power_window_seconds</code> |
| Heat Pump Daily Energy | `Sensor` | Current local-day heat-pump energy in `kWh` from `/pv/systems/<site>/today`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>heat_<wbr>pump_<wbr>daily_<wbr>energy</code> | <code>day_key</code><br><code>timezone</code><br><code>source</code><br><code>device_uid</code><br><code>device_name</code> |
| Site Heat Pump Consumption | `Sensor` | Optional cumulative lifetime heat-pump consumption in `kWh` from lifetime-energy buckets, with HEMS lifetime fallback when available. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>heat_<wbr>pump_<wbr>consumption</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code><br><code>heat_pump_power_w</code><br><code>daily_source</code> |

## Diagnostic sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Heat Pump Connectivity Status | `Sensor` | Inventory and reporting health summary across discovered heat-pump members. Usually `Normal`, `Warning`, `Error`, `Not Reporting`, or `Unknown`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>heat_<wbr>pump_<wbr>connectivity_<wbr>status</code> | <code>total_devices</code><br><code>status_counts</code><br><code>device_type_counts</code><br><code>latest_reported_device</code><br><code>members</code> |
| Heat Pump SG-Ready Mode | `Sensor` | Current SG-Ready mode from HEMS runtime state. Common values include `Normal` and `Recommended`, with raw backend labels such as `MODE_2` or `MODE_3` possible. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>heat_<wbr>pump_<wbr>sg_<wbr>ready_<wbr>mode</code> | <code>heatpump_status_raw</code><br><code>sg_ready_mode_raw</code><br><code>sg_ready_active</code><br><code>sg_ready_contact_state</code> |
| Heat Pump SG-Ready Active | `Binary sensor` | Whether SG-Ready is actively asserted for the runtime-backed heat pump. | <code>binary_<wbr>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>heat_<wbr>pump_<wbr>sg_<wbr>ready_<wbr>active</code> | - |
| Heat Pump Energy Meter | `Sensor` | Device-type-specific status summary for `ENERGY_METER` heat-pump members. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>heat_<wbr>pump_<wbr>energy_<wbr>meter</code> | <code>device_type</code><br><code>member_count</code><br><code>status_counts</code><br><code>latest_reported_device</code><br><code>members</code> |
| Heat Pump SG-Ready Gateway | `Sensor` | Dedicated diagnostic summary for `SG_READY_GATEWAY` members discovered in heat-pump inventory. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>heat_<wbr>pump_<wbr>sg_<wbr>ready_<wbr>gateway</code> | <code>device_type</code><br><code>member_count</code><br><code>status_counts</code><br><code>latest_reported_device</code><br><code>members</code> |
| Heat Pump Daily Grid Energy | `Sensor` | Optional grid-supplied share of the current local-day heat-pump energy. Disabled by default. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>heat_<wbr>pump_<wbr>daily_<wbr>grid_<wbr>energy</code> | <code>day_key</code><br><code>timezone</code><br><code>source</code><br><code>device_uid</code><br><code>using_stale</code><br><code>last_success_utc</code> |
| Heat Pump Daily Solar Energy | `Sensor` | Optional solar-supplied share of the current local-day heat-pump energy. Disabled by default. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>heat_<wbr>pump_<wbr>daily_<wbr>solar_<wbr>energy</code> | <code>day_key</code><br><code>timezone</code><br><code>source</code><br><code>device_uid</code><br><code>using_stale</code><br><code>last_success_utc</code> |
| Heat Pump Daily Battery Energy | `Sensor` | Optional battery-supplied share of the current local-day heat-pump energy. Disabled by default. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>heat_<wbr>pump_<wbr>daily_<wbr>battery_<wbr>energy</code> | <code>day_key</code><br><code>timezone</code><br><code>source</code><br><code>device_uid</code><br><code>using_stale</code><br><code>last_success_utc</code> |
| Heat Pump Last Reported | `Timestamp sensor` | Latest runtime telemetry timestamp for the selected heat-pump `device_uid`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>heat_<wbr>pump_<wbr>last_<wbr>reported</code> | - |

## Attributes

| Attribute(s) | Applies to | Description |
| --- | --- | --- |
| `device_uid`, `heatpump_status_raw`, `sg_ready_mode_raw`, `sg_ready_active`, `source` | Heat Pump Status | Runtime endpoint identity, raw status, and SG-Ready context. |
| `sampled_at_utc`, `device_uid`, `source`, `raw_power_w`, `power_window_seconds` | Heat Pump Power | Power sample, source, raw value, and calculation window. |
| `day_key`, `timezone`, `source`, `device_uid`, `device_name` | Heat Pump Daily Energy | Daily-energy source and device context. |
| `total_devices`, `status_counts`, `device_type_counts`, `latest_reported_device`, `members` | Heat Pump Connectivity Status | Inventory and reporting summary for heat-pump members. |
| `heatpump_status_raw`, `sg_ready_mode_raw`, `sg_ready_active`, `sg_ready_contact_state` | SG-Ready runtime entities | Runtime SG-Ready mode and contact state. |
| `device_type`, `member_count`, `status_counts`, `latest_reported_device`, `members` | Energy Meter, SG-Ready Gateway | Device-type-specific inventory diagnostics. |
| `using_stale`, `last_success_utc` | Daily split diagnostics | Whether stale HEMS split data is being reused and when it last succeeded. |

## Notes

Optional [descriptive Activity entries](Activity) describe reported heat-pump status and SG Ready changes. Enable them under Configure -> Notifications; the feature defaults off and does not change entity states or add polling.

### Availability

- HEMS-backed discovery performs a support preflight from the system dashboard summary endpoint, so sites without HEMS support skip optional runtime/power fetches.
- Runtime-backed entities (`heat_pump_status`, `heat_pump_sg_ready_mode`, `heat_pump_sg_ready_active`, `heat_pump_last_reported`) appear only when the HEMS heat-pump runtime-state endpoint is available for a discovered heat-pump `device_uid`.
- Heat-pump sensors appear only when heat-pump inventory members are available.
- Heat-pump discovery prefers the dedicated HEMS device inventory when that payload is available.

### Energy and runtime data

- `sensor.enphase_site_<site_id>_heat_pump_daily_energy` follows the main Enphase `/pv/systems/<site>/today` daily total.
- In v4.3.0, daily energy uses a source-day `last_reset` with the site timezone. Midnight starts a new statistics cycle while corrections within the same day remain valid.
- The daily breakdown diagnostics (`heat_pump_daily_grid_energy`, `heat_pump_daily_solar_energy`, `heat_pump_daily_battery_energy`) are disabled by default and still expose the source split from the HEMS daily-consumption payload.
- `sensor.enphase_site_<site_id>_site_heat_pump_consumption` is attached to the **Heat Pump** device when heat-pump inventory exists and a supported heat-pump lifetime channel is present.
- Heat-pump runtime telemetry follows the dedicated HEMS runtime endpoints, while the primary daily-energy sensor follows `/pv/systems/<site>/today` and the optional breakdown diagnostics follow the HEMS daily-consumption payload.
- Heat-pump runtime telemetry remains available on more sites because the integration can infer common HEMS bucket intervals when `interval_minutes` is missing or loosely typed.

### Diagnostics and degraded data

- Recurring HEMS inventory and Heat Pump runtime polling run only while the **Heat Pump** device category is selected. Setup/reconfigure may still make a discovery probe, and HEMS lifetime fallback remains available for supported EVSE or water-heater energy channels.
- Heat Pump Power expires after 30 minutes without a successful heat-pump power update, even while other cloud services respond. Historical cumulative energy remains available; daily totals keep their source-day semantics.
- HEMS support-preflight, inventory, and heat-pump power caches are intentionally short so stale or empty HEMS data is retried promptly.
- `sensor.enphase_site_<site_id>_heat_pump_connectivity_status` and `sensor.enphase_site_<site_id>_heat_pump_energy_meter` remain inventory/health diagnostics and can still appear even when runtime-state data is unavailable.
- `sensor.enphase_site_<site_id>_heat_pump_sg_ready_gateway` is a disabled-by-default inventory diagnostic for `SG_READY_GATEWAY` members. It complements, rather than replaces, the runtime-backed SG-Ready entities.
- HEMS heat-pump power and event fallback handling tolerates alternate payload shapes and optional HTML error pages more gracefully, so transient backend differences are less likely to clear runtime diagnostics.
- Heat-pump runtime, power, and daily-energy entities expose diagnostic attributes such as `device_uid`, member details, endpoint timestamps, and payload source hints to make troubleshooting easier.
- HEMS power `422` date-validation responses are handled as optional-path failures; filtered requests can retry without `device-uid`.

## Related pages

- [Enphase Cloud Device](Enphase-Cloud)
- [Getting Started](Getting-Started#device-selection)
- [Troubleshooting and Support](Troubleshooting-and-Support#missing-entities-or-controls)
