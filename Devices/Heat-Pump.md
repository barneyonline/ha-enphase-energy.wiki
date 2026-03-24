# Heat Pump Device

The **Heat Pump** device appears when dedicated HEMS inventory or fallback inventory exposes active heat-pump members.

## Controls

No controls are exposed on this device.

## Sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `sensor.enphase_site_<site_id>_heat_pump_status` | Sensor | Runtime state from the HEMS heat-pump runtime endpoint. | Common values: `Idle`, `Running`; raw backend text may appear. | User-facing runtime activity for the selected heat-pump `device_uid`. This is no longer the overall health summary. |
| `sensor.enphase_site_<site_id>_heat_pump_power` | Sensor | Current heat-pump power from HEMS timeseries. | Numeric watts (`W`) or `unknown`/`unavailable`. | Latest sampled heat-pump power. The integration tries heat-pump member `device_uid` values first, then falls back to unfiltered HEMS series when needed; if interval metadata is omitted or returned as a float, the integration infers a usable interval from the series timing. |
| `sensor.enphase_site_<site_id>_site_heat_pump_consumption` | Sensor | Heat-pump lifetime consumption energy (optional channel). | Numeric `kWh` total-increasing value. | Cumulative heat-pump energy from lifetime-energy buckets with optional HEMS lifetime fallback; created only when a heat-pump energy channel is available. |

## Diagnostic sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `sensor.enphase_site_<site_id>_heat_pump_connectivity_status` | Sensor | Inventory/connectivity summary across discovered heat-pump members. | Common values: `Normal`, `Warning`, `Error`, `Not Reporting`, `Unknown`; backend pass-through status text may appear. | Health/reporting summary from HEMS inventory. This is distinct from the runtime activity sensor. |
| `sensor.enphase_site_<site_id>_heat_pump_sg_ready_mode` | Sensor | Current SG-Ready mode from HEMS runtime state. | Common values: `Normal`, `Recommended`; raw backend labels such as `MODE_2` or `MODE_3` may appear. | Current SG-Ready operating mode for the runtime-backed heat-pump device UID. |
| `binary_sensor.enphase_site_<site_id>_heat_pump_sg_ready_active` | Binary Sensor | Whether SG-Ready is actively asserted. | `on`, `off` | Derived from the runtime SG-Ready mode semantics. |
| `sensor.enphase_site_<site_id>_heat_pump_energy_meter` | Sensor | Status summary for `ENERGY_METER` heat-pump members. | Common values: `Normal`, `Warning`, `Error`, `Not Reporting`, `Unknown`; backend pass-through status text may appear. | Device-type-specific diagnostic summary. |
| `sensor.enphase_site_<site_id>_heat_pump_last_reported` | Sensor (timestamp) | Latest runtime telemetry timestamp. | Timestamp or `unknown`/`unavailable`. | Most recent report from the runtime-state endpoint for the selected heat-pump UID. |

## Notes

- HEMS-backed discovery now performs an earlier support preflight from the system dashboard summary endpoint, so sites without HEMS support skip optional runtime/power fetches more predictably.
- HEMS support-preflight, inventory, and heat-pump power caches are intentionally short so stale or empty HEMS data is retried sooner instead of lingering for several minutes.
- Runtime-backed entities (`heat_pump_status`, `heat_pump_sg_ready_mode`, `heat_pump_sg_ready_active`, `heat_pump_last_reported`) appear only when the HEMS heat-pump runtime-state endpoint is available for a discovered heat-pump `device_uid`.
- `sensor.enphase_site_<site_id>_heat_pump_connectivity_status` and `sensor.enphase_site_<site_id>_heat_pump_energy_meter` remain inventory/health diagnostics and can still appear even when runtime-state data is unavailable.
- `sensor.enphase_site_<site_id>_heat_pump_sg_ready_gateway` was removed in `v2.4.0` and replaced by the runtime-backed SG-Ready entities above.
- `sensor.enphase_site_<site_id>_site_heat_pump_consumption` is attached to the **Heat Pump** device when heat-pump inventory exists and a supported heat-pump lifetime channel is present.
- Heat-pump discovery prefers the dedicated HEMS device inventory when that payload is available.
- Heat-pump runtime telemetry and consumption reporting follow the dedicated HEMS runtime and energy-consumption endpoints instead of inferring operating state from inventory health.
- Heat-pump runtime telemetry remains available on more sites because the integration can infer common HEMS bucket intervals when `interval_minutes` is missing or loosely typed.
- HEMS heat-pump power and event fallback handling tolerates alternate payload shapes and optional HTML error pages more gracefully, so transient backend differences are less likely to clear runtime diagnostics.
- HEMS power `422` date-validation responses are handled as optional-path failures; filtered requests can retry without `device-uid`.
- Heat-pump sensors appear only when heat-pump inventory members are available.
