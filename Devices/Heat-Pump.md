# Heat Pump Device

The **Heat Pump** device appears when dedicated HEMS inventory or fallback inventory exposes active heat-pump members.

## Controls

No controls are exposed on this device.

## Sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `sensor.enphase_site_<site_id>_heat_pump_status` | Sensor | Overall heat-pump status summary. | Common values: `Normal`, `Warning`, `Error`, `Not Reporting`, `Unknown`; backend pass-through status text may appear. | Worst/overall status across heat-pump members. |
| `sensor.enphase_site_<site_id>_heat_pump_power` | Sensor | Current heat-pump power from HEMS timeseries. | Numeric watts (`W`) or `unknown`/`unavailable`. | Latest sampled heat-pump power. The integration tries heat-pump member `device_uid` values first, then falls back to unfiltered HEMS series when needed; if interval metadata is omitted or returned as a float, the integration infers a usable interval from the series timing. |
| `sensor.enphase_site_<site_id>_site_heat_pump_consumption` | Sensor | Heat-pump lifetime consumption energy (optional channel). | Numeric `kWh` total-increasing value. | Cumulative heat-pump energy from lifetime-energy buckets with optional HEMS lifetime fallback; created only when a heat-pump energy channel is available. |

## Diagnostic sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `sensor.enphase_site_<site_id>_heat_pump_sg_ready_gateway` | Sensor | Status summary for `SG_READY_GATEWAY` heat-pump members. | Common values: `Normal`, `Warning`, `Error`, `Not Reporting`, `Unknown`; backend pass-through status text may appear. | Device-type-specific diagnostic summary. |
| `sensor.enphase_site_<site_id>_heat_pump_energy_meter` | Sensor | Status summary for `ENERGY_METER` heat-pump members. | Common values: `Normal`, `Warning`, `Error`, `Not Reporting`, `Unknown`; backend pass-through status text may appear. | Device-type-specific diagnostic summary. |
| `sensor.enphase_site_<site_id>_heat_pump_last_reported` | Sensor (timestamp) | Latest heat-pump telemetry timestamp. | Timestamp or `unknown`/`unavailable`. | Most recent report among heat-pump members. |

## Notes

- `sensor.enphase_site_<site_id>_site_heat_pump_consumption` is attached to the **Heat Pump** device when heat-pump inventory exists and a supported heat-pump lifetime channel is present.
- Heat-pump discovery now prefers the dedicated HEMS device inventory when that payload is available.
- Heat-pump runtime telemetry remains available on more sites because the integration can infer common HEMS bucket intervals when `interval_minutes` is missing or loosely typed.
- HEMS power `422` date-validation responses are handled as optional-path failures; filtered requests can retry without `device-uid`.
- Heat-pump sensors appear only when heat-pump inventory members are available.
