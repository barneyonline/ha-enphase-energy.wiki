# Enphase Cloud Device

The **Enphase Cloud** device is always created. It hosts cloud connectivity diagnostics plus site-level energy-flow and live power sensors.

## Controls

No controls are exposed on this device.

## Sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `sensor.enphase_site_<site_id>_current_production_power` | Sensor | Current live site production power. | Numeric watts (`W`) or `unknown`/`unavailable`. | Latest live production reading from the cloud `get_latest_power` path. The entity keeps the last good sample and attributes across restart restore and temporary malformed payloads. |
| `sensor.enphase_site_<site_id>_site_solar_production` | Sensor | Site solar production energy flow. | Numeric `kWh` total-increasing value. | Cumulative solar production from lifetime-energy flow data. |
| `sensor.enphase_site_<site_id>_site_consumption` | Sensor | Site consumption energy flow. | Numeric `kWh` total-increasing value. | Cumulative total site load/consumption. |
| `sensor.enphase_site_<site_id>_site_grid_import` | Sensor | Grid import energy flow. | Numeric `kWh` total-increasing value. | Cumulative energy imported from grid. |
| `sensor.enphase_site_<site_id>_grid_power` | Sensor (optional) | Current signed grid power. | Numeric watts (`W`) or `unknown`/`unavailable`; positive = import, negative = export. | Derived from lifetime grid-import and grid-export energy deltas between Enphase site-energy samples. |
| `sensor.enphase_site_<site_id>_site_grid_export` | Sensor | Grid export energy flow. | Numeric `kWh` total-increasing value. | Cumulative energy exported to grid. |
| `sensor.enphase_site_<site_id>_site_battery_charge` | Sensor | Battery charge energy flow. | Numeric `kWh` total-increasing value. | Cumulative energy charged into battery. |
| `sensor.enphase_site_<site_id>_site_battery_discharge` | Sensor | Battery discharge energy flow. | Numeric `kWh` total-increasing value. | Cumulative energy discharged from battery. |
| `sensor.enphase_site_<site_id>_battery_power` | Sensor (optional) | Current signed battery power. | Numeric watts (`W`) or `unknown`/`unavailable`; positive = discharge, negative = charge. | Derived from lifetime battery charge/discharge deltas; created only when both battery lifetime channels are supported. |
| `sensor.enphase_site_<site_id>_site_evse_charging` | Sensor | EVSE charging lifetime energy flow (when present in site-energy payload). | Numeric `kWh` total-increasing value. | Cumulative EV charging energy attributed by lifetime-energy flow data. |
| `sensor.enphase_site_<site_id>_site_heat_pump_consumption` | Sensor | Heat-pump lifetime consumption flow (optional). | Numeric `kWh` total-increasing value. | Cumulative heat-pump consumption; created only when a heat-pump lifetime channel is available, and may attach to the [Heat Pump Device](Heat-Pump) when inventory exists. |
| `sensor.enphase_site_<site_id>_site_water_heater_consumption` | Sensor | Water-heater lifetime consumption flow (optional). | Numeric `kWh` total-increasing value. | Cumulative water-heater consumption from lifetime-energy flow data; created only when a supported water-heater channel is available. |

## Diagnostic sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `binary_sensor.enphase_site_<site_id>_cloud_reachable` | Binary Sensor | Reachability to Enphase cloud. | `on`, `off` | `on`: recent successful updates within threshold. `off`: stale/no recent success. |
| `sensor.enphase_site_<site_id>_last_successful_update` | Sensor (timestamp) | Last successful cloud update time. | Timestamp or `unknown`/`unavailable`. | Latest successful coordinator fetch. |
| `sensor.enphase_site_<site_id>_cloud_latency` | Sensor | Request latency to cloud API. | Numeric milliseconds or `unknown`/`unavailable`. | End-to-end cloud polling latency. |
| `sensor.enphase_site_<site_id>_cloud_error_code` | Sensor | Last active cloud/network error code. | `none`, `dns_error`, `network_error`, or HTTP status code text (for example `401`, `429`, `500`) | `none`: no active failure newer than last success. `dns_error`: name-resolution failure. `network_error`: transport error. Numeric: HTTP response status from last active failure. |
| `sensor.enphase_site_<site_id>_cloud_backoff_ends` | Sensor (timestamp) | Backoff window end time. | Timestamp or `none` | Timestamp while backoff is active; `none` when no active backoff. |

## Notes

- Site-energy sensors can restore cached values if the cloud site-energy service is temporarily unavailable.
- Flow sensors include metadata attributes such as `start_date`, `last_report_date`, `bucket_count`, `source_fields`, `interval_minutes`, `last_reset_at`, and `update_pending`.
- The live derived power sensors (`grid_power`, `battery_power`) expose calculation metadata such as `method`, `last_flow_kwh`, `last_window_seconds`, and `source_flows`.
- `Current Grid Power` replaced the old split `grid_import_power` and `grid_export_power` entities. Import is positive and export is negative.
- The derived grid/battery power sensors stay unavailable until the first real lifetime-energy interval arrives after startup or restore. The integration also restores recent live samples and applies interval floors so stale zeroed restore state or tiny timestamp gaps do not create impossible startup spikes.
- `Current Production Power` keeps the last good value and attributes when `get_latest_power` returns a malformed payload, instead of immediately clearing the entity.
- Device lifetime channels (`evse`, `heatpump`, `water_heater`) can be backfilled from the HEMS lifetime endpoint when missing from the primary lifetime-energy payload.
- Optional lifetime entities (notably heat-pump/water-heater channels) are skipped when unsupported and stale entities are pruned on refresh.
- When cloud/site-energy endpoints are unavailable, integration polling backs off, unaffected entities keep working, and a Repair issue is raised (for example `cloud_unreachable`, `cloud_dns_resolution`, `cloud_service_unavailable`, `site_energy_unavailable`, `rate_limited`). See [Degraded Enphase subservices](Troubleshooting-and-Support#degraded-enphase-subservices).
