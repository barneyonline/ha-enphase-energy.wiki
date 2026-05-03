<img src="images/banners/enphase-cloud.svg" alt="Enphase Cloud Device banner" width="100%">

The **Enphase Cloud** device is always created. It hosts cloud connectivity diagnostics plus site-level energy-flow and live power sensors.

## Contents

- [Where to find it](#where-to-find-it)
- [Controls](#controls)
- [Sensors](#sensors)
- [Diagnostic sensors](#diagnostic-sensors)
- [Notes](#notes)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Enphase Energy -> Devices -> **Enphase Cloud**.

## Controls

| Entity | Type | Description |
| --- | --- | --- |
| None | - | No controls are exposed on this device. |

## Sensors

| Entity | Type | Description |
| --- | --- | --- |
| `sensor.enphase_site_<site_id>_current_production_power` | `Sensor` | Current live site production power in watts from the cloud `get_latest_power` path. Keeps the last good sample and attributes across restart restore and temporary malformed payloads. |
| `sensor.enphase_site_<site_id>_site_solar_production` | `Sensor` | Cumulative solar production in `kWh` from lifetime-energy flow data. |
| `sensor.enphase_site_<site_id>_site_consumption` | `Sensor` | Cumulative total site load or consumption in `kWh`. |
| `sensor.enphase_site_<site_id>_site_grid_import` | `Sensor` | Cumulative imported grid energy in `kWh`. |
| `sensor.enphase_site_<site_id>_grid_power` | `Sensor` | Optional signed live grid power in watts. Positive means import and negative means export. |
| `sensor.enphase_site_<site_id>_site_grid_export` | `Sensor` | Cumulative exported grid energy in `kWh`. |
| `sensor.enphase_site_<site_id>_site_battery_charge` | `Sensor` | Cumulative battery charge energy in `kWh`. |
| `sensor.enphase_site_<site_id>_site_battery_discharge` | `Sensor` | Cumulative battery discharge energy in `kWh`. |
| `sensor.enphase_site_<site_id>_battery_power` | `Sensor` | Optional signed live battery power in watts. Positive means discharge and negative means charge. |
| `sensor.enphase_site_<site_id>_site_evse_charging` | `Sensor` | Cumulative EV charging energy in `kWh` when the site-energy payload includes an EVSE lifetime channel. |
| `sensor.enphase_site_<site_id>_site_heat_pump_consumption` | `Sensor` | Optional cumulative heat-pump consumption in `kWh`; may attach to the [Heat Pump Device](Heat-Pump) when heat-pump inventory exists. |
| `sensor.enphase_site_<site_id>_site_water_heater_consumption` | `Sensor` | Optional cumulative water-heater consumption in `kWh` when a supported lifetime channel is available. |

## Diagnostic sensors

| Entity | Type | Description |
| --- | --- | --- |
| `binary_sensor.enphase_site_<site_id>_cloud_reachable` | `Binary sensor` | Reachability to Enphase cloud. `on` means recent successful updates are within threshold. |
| `sensor.enphase_site_<site_id>_last_successful_update` | `Timestamp sensor` | Last successful cloud update time from the coordinator. |
| `sensor.enphase_site_<site_id>_cloud_latency` | `Sensor` | End-to-end cloud polling latency in milliseconds. |
| `sensor.enphase_site_<site_id>_cloud_error_code` | `Sensor` | Last active cloud or network error code, such as `none`, `dns_error`, `network_error`, or an HTTP status like `401`, `429`, or `500`. |
| `sensor.enphase_site_<site_id>_cloud_backoff_ends` | `Timestamp sensor` | Backoff window end time, or `none` when no active backoff exists. |

## Notes

- Site-energy sensors can restore cached values if the cloud site-energy service is temporarily unavailable.
- Lifetime-energy flow sensors expose `sampled_at_utc` and `last_reset_at` when those values are available from the current payload or restored state.
- The live derived power sensors (`grid_power`, `battery_power`) expose calculation metadata such as `method`, `last_flow_kwh`, `last_window_seconds`, and `source_flows`.
- `Current Grid Power` replaced the old split `grid_import_power` and `grid_export_power` entities. Import is positive and export is negative.
- The derived grid/battery power sensors stay unavailable until the first real lifetime-energy interval arrives after startup or restore. The integration also restores recent live samples and applies interval floors so stale zeroed restore state or tiny timestamp gaps do not create impossible startup spikes.
- `Current Production Power` keeps the last good value and metadata when `get_latest_power` returns a malformed payload, instead of immediately clearing the entity.
- Device lifetime channels (`evse`, `heatpump`, `water_heater`) can be backfilled from the HEMS lifetime endpoint when missing from the primary lifetime-energy payload.
- Optional lifetime entities are skipped when unsupported and stale optional entities are pruned on refresh. Heat-pump lifetime consumption is attached to the **Heat Pump** device when heat-pump inventory exists.
- Site tariff sensors and editable tariff-rate numbers normally attach to the **IQ Gateway** device. On site-only entries without a gateway type device, the same tariff entities can attach here instead; see [IQ Gateway Device](IQ-Gateway#tariff-entities).
- Downloaded diagnostics include refresh performance summaries with per-stage timing, slowest-stage, over-budget-stage, and cloud-call counts for steady and fast polling.
- When cloud/site-energy endpoints are unavailable, integration polling backs off, unaffected entities keep working, and a Repair issue is raised (for example `cloud_unreachable`, `cloud_dns_resolution`, `cloud_service_unavailable`, `site_energy_unavailable`, `rate_limited`). See [Degraded Enphase subservices](Troubleshooting-and-Support#degraded-enphase-subservices).

## Related pages

- [Using the Integration](Using-the-Integration)
- [Troubleshooting and Support](Troubleshooting-and-Support)
- [Service Status History](Service-Status-History)
