<img src="images/banners/heat-pump.svg" alt="Heat Pump Device banner" width="100%">

The **Heat Pump** device appears when dedicated HEMS inventory or fallback inventory exposes active heat-pump members.

## Contents

- [Where to find it](#where-to-find-it)
- [Controls](#controls)
- [Sensors](#sensors)
- [Diagnostic sensors](#diagnostic-sensors)
- [Notes](#notes)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Enphase Energy -> Devices -> **Heat Pump**.

## Controls

| Entity | Type | Description |
| --- | --- | --- |
| None | - | No controls are exposed on this device. |

## Sensors

| Entity | Type | Description |
| --- | --- | --- |
| `sensor.enphase_site_<site_id>_heat_pump_status` | `Sensor` | Runtime activity from the HEMS heat-pump runtime endpoint. Common values are `Idle` and `Running`, though raw backend text can appear. |
| `sensor.enphase_site_<site_id>_heat_pump_power` | `Sensor` | Current heat-pump power in watts from HEMS timeseries. The integration prefers member `device_uid` values and can infer a usable interval when the payload omits or loosely types `interval_minutes`. |
| `sensor.enphase_site_<site_id>_heat_pump_daily_energy` | `Sensor` | Current local-day heat-pump energy in `kWh` from `/pv/systems/<site>/today`. |
| `sensor.enphase_site_<site_id>_site_heat_pump_consumption` | `Sensor` | Optional cumulative lifetime heat-pump consumption in `kWh` from lifetime-energy buckets, with HEMS lifetime fallback when available. |

## Diagnostic sensors

| Entity | Type | Description |
| --- | --- | --- |
| `sensor.enphase_site_<site_id>_heat_pump_connectivity_status` | `Sensor` | Inventory and reporting health summary across discovered heat-pump members. Usually `Normal`, `Warning`, `Error`, `Not Reporting`, or `Unknown`. |
| `sensor.enphase_site_<site_id>_heat_pump_sg_ready_mode` | `Sensor` | Current SG-Ready mode from HEMS runtime state. Common values include `Normal` and `Recommended`, with raw backend labels such as `MODE_2` or `MODE_3` possible. |
| `binary_sensor.enphase_site_<site_id>_heat_pump_sg_ready_active` | `Binary sensor` | Whether SG-Ready is actively asserted for the runtime-backed heat pump. |
| `sensor.enphase_site_<site_id>_heat_pump_energy_meter` | `Sensor` | Device-type-specific status summary for `ENERGY_METER` heat-pump members. |
| `sensor.enphase_site_<site_id>_heat_pump_sg_ready_gateway` | `Sensor` | Dedicated diagnostic summary for `SG_READY_GATEWAY` members discovered in heat-pump inventory. |
| `sensor.enphase_site_<site_id>_heat_pump_daily_grid_energy` | `Sensor` | Optional grid-supplied share of the current local-day heat-pump energy. Disabled by default. |
| `sensor.enphase_site_<site_id>_heat_pump_daily_solar_energy` | `Sensor` | Optional solar-supplied share of the current local-day heat-pump energy. Disabled by default. |
| `sensor.enphase_site_<site_id>_heat_pump_daily_battery_energy` | `Sensor` | Optional battery-supplied share of the current local-day heat-pump energy. Disabled by default. |
| `sensor.enphase_site_<site_id>_heat_pump_last_reported` | `Timestamp sensor` | Latest runtime telemetry timestamp for the selected heat-pump `device_uid`. |

## Notes

### Availability

- HEMS-backed discovery performs a support preflight from the system dashboard summary endpoint, so sites without HEMS support skip optional runtime/power fetches.
- Runtime-backed entities (`heat_pump_status`, `heat_pump_sg_ready_mode`, `heat_pump_sg_ready_active`, `heat_pump_last_reported`) appear only when the HEMS heat-pump runtime-state endpoint is available for a discovered heat-pump `device_uid`.
- Heat-pump sensors appear only when heat-pump inventory members are available.
- Heat-pump discovery prefers the dedicated HEMS device inventory when that payload is available.

### Energy and runtime data

- `sensor.enphase_site_<site_id>_heat_pump_daily_energy` follows the main Enphase `/pv/systems/<site>/today` daily total.
- The daily breakdown diagnostics (`heat_pump_daily_grid_energy`, `heat_pump_daily_solar_energy`, `heat_pump_daily_battery_energy`) are disabled by default and still expose the source split from the HEMS daily-consumption payload.
- `sensor.enphase_site_<site_id>_site_heat_pump_consumption` is attached to the **Heat Pump** device when heat-pump inventory exists and a supported heat-pump lifetime channel is present.
- Heat-pump runtime telemetry follows the dedicated HEMS runtime endpoints, while the primary daily-energy sensor follows `/pv/systems/<site>/today` and the optional breakdown diagnostics follow the HEMS daily-consumption payload.
- Heat-pump runtime telemetry remains available on more sites because the integration can infer common HEMS bucket intervals when `interval_minutes` is missing or loosely typed.

### Diagnostics and degraded data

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
