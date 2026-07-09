<img src="images/banners/enphase-cloud.svg" alt="Enphase Cloud Device banner" width="100%">

The **Enphase Cloud** device is always created. It hosts cloud connectivity diagnostics plus site-level energy-flow and live power sensors.

## Contents

- [Where to find it](#where-to-find-it)
- [Device views](#device-views)
- [Controls](#controls)
- [Sensors](#sensors)
- [Diagnostic sensors](#diagnostic-sensors)
- [Attributes](#attributes)
- [Notes](#notes)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Enphase Energy -> Devices -> **Enphase Cloud**.

## Device views

| View | Screenshot |
| --- | --- |
| **Sensors** show site energy totals, current power values, and cloud reachability. | <a href="images/enphase-cloud-sensors.png" target="_blank" rel="noopener"><img src="images/enphase-cloud-sensors.png" alt="Enphase Cloud sensors" width="360"></a> |
| **Diagnostic** shows cloud polling health, latency, error, and backoff status. | <a href="images/enphase-cloud-diagnostic.png" target="_blank" rel="noopener"><img src="images/enphase-cloud-diagnostic.png" alt="Enphase Cloud diagnostic sensors" width="360"></a> |

## Controls

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| None | - | No controls are exposed on this device. | - | - |

## Sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Current Production Power | `Sensor` | Current live site production power in watts from the cloud `get_latest_power` path. Keeps the last good sample and attributes across restart restore and temporary malformed payloads. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>current_<wbr>production_<wbr>power</code> | <code>sampled_at_utc</code><br><code>cached_at_utc</code><br><code>source</code><br><code>reported_units</code><br><code>reported_precision</code> |
| Site Solar Production | `Sensor` | Cumulative solar production in `kWh` from lifetime-energy flow data. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>solar_<wbr>production</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Site Consumption | `Sensor` | Cumulative total site load or consumption in `kWh`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>consumption</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Site Grid Import | `Sensor` | Cumulative imported grid energy in `kWh`. Sparse direct import buckets can fall back to fuller component totals so the lifetime value does not remain stale when Enphase omits some direct samples. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>grid_<wbr>import</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Grid Power | `Sensor` | Optional signed live grid power in watts. Positive means import and negative means export. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>grid_<wbr>power</code> | <code>sampled_at_utc</code><br><code>last_flow_kwh</code><br><code>last_window_seconds</code><br><code>method</code><br><code>source_flows</code> |
| Site Grid Export | `Sensor` | Cumulative exported grid energy in `kWh`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>grid_<wbr>export</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Site Battery Charge | `Sensor` | Cumulative battery charge energy in `kWh`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>battery_<wbr>charge</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Site Battery Discharge | `Sensor` | Cumulative battery discharge energy in `kWh`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>battery_<wbr>discharge</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Battery Power | `Sensor` | Optional signed live battery power in watts. Positive means discharge and negative means charge. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>power</code> | <code>sampled_at_utc</code><br><code>last_flow_kwh</code><br><code>last_window_seconds</code><br><code>method</code><br><code>source_flows</code> |
| Site EVSE Charging | `Sensor` | Cumulative EV charging energy in `kWh` when the site-energy payload includes an EVSE lifetime channel. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>evse_<wbr>charging</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Site Heat Pump Consumption | `Sensor` | Optional cumulative heat-pump consumption in `kWh`; may attach to the [Heat Pump Device](Heat-Pump) when heat-pump inventory exists. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>heat_<wbr>pump_<wbr>consumption</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code><br><code>heat_pump_power_w</code><br><code>daily_source</code> |
| Site Water Heater Consumption | `Sensor` | Optional cumulative water-heater consumption in `kWh` when a supported lifetime channel is available. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>water_<wbr>heater_<wbr>consumption</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |

## Diagnostic sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Cloud Reachable | `Binary sensor` | Reachability to Enphase cloud. `on` means recent successful updates are within threshold. | <code>binary_<wbr>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>cloud_<wbr>reachable</code> | - |
| Last Successful Update | `Timestamp sensor` | Last successful cloud update time from the coordinator. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>last_<wbr>successful_<wbr>update</code> | <code>last_failure_utc</code><br><code>last_failure_status</code><br><code>code_description</code><br><code>backoff_ends_utc</code> |
| Cloud Latency | `Sensor` | End-to-end cloud polling latency in milliseconds. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>cloud_<wbr>latency</code> | - |
| Cloud Error Code | `Sensor` | Last active cloud or network error code, such as `none`, `dns_error`, `network_error`, or an HTTP status like `401`, `429`, or `500`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>cloud_<wbr>error_<wbr>code</code> | - |
| Cloud Backoff Ends | `Timestamp sensor` | Backoff window end time, or `none` when no active backoff exists. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>cloud_<wbr>backoff_<wbr>ends</code> | - |

## Attributes

| Attribute(s) | Applies to | Description |
| --- | --- | --- |
| `sampled_at_utc`, `last_reset_at` | Site lifetime energy sensors | Source sample time and reset boundary used for long-term statistics. |
| `sampled_at_utc`, `cached_at_utc`, `source`, `reported_units`, `reported_precision` | Current Production Power | Live-power sample metadata and unit normalization details. |
| `last_flow_kwh`, `last_window_seconds`, `method`, `source_flows` | Grid Power, Battery Power | Calculation context for derived live power from lifetime-energy deltas. |
| `last_failure_utc`, `last_failure_status`, `code_description`, `backoff_ends_utc` | Last Successful Update | Sanitized cloud failure and retry context retained for troubleshooting. |

## Notes

### Cloud resilience

- Site-energy sensors can restore cached values if the cloud site-energy service is temporarily unavailable.
- `Current Production Power` keeps the last good value and metadata when `get_latest_power` returns a malformed payload instead of immediately clearing the entity.
- When cloud or site-energy endpoints are unavailable, polling backs off, unaffected entities keep working, and a Repair issue is raised. See [Degraded Enphase subservices](Troubleshooting-and-Support#degraded-enphase-subservices).

### Energy sensors

- Lifetime-energy flow sensors expose `sampled_at_utc` and `last_reset_at` when those values are available from the current payload or restored state.
- `Site Grid Import` prefers direct lifetime-energy channels when they are complete enough, and can fall back to richer component totals when the direct channel is sparse.
- `Current Grid Power` replaced the old split `grid_import_power` and `grid_export_power` entities. Import is positive and export is negative.
- Derived grid and battery power sensors stay unavailable until the first real lifetime-energy interval arrives after startup or restore.
- Device lifetime channels (`evse`, `heatpump`, `water_heater`) can be backfilled from the HEMS lifetime endpoint when missing from the primary lifetime-energy payload.

### Device placement

- Optional lifetime entities are skipped when unsupported, and stale optional entities are pruned on refresh.
- Heat-pump lifetime consumption attaches to the **Heat Pump** device when heat-pump inventory exists.
- Site tariff sensors and editable tariff-rate numbers normally attach to the **IQ Gateway** device. On site-only entries without a gateway type device, the same tariff entities can attach here instead; see [IQ Gateway Device](IQ-Gateway#tariff-entities).

### Diagnostics

- Downloaded diagnostics include refresh performance summaries with per-stage timing, slowest-stage, over-budget-stage, and cloud-call counts for steady and fast polling.
- Attribute details are summarized in the entity table and expanded in [Attributes](#attributes).

## Related pages

- [Using the Integration](Using-the-Integration)
- [Troubleshooting and Support](Troubleshooting-and-Support)
- [Service Status History](Service-Status-History)
