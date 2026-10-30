<img src="images/banners/enphase-style/iq-microinverters.png" alt="IQ Microinverters Device banner" width="100%">

The shared **IQ Microinverters** device appears when microinverters are enabled and detected.

This page also covers inventory diagnostics that used to live on the separate **Device Inventory and Microinverters** page.

## Contents

- [Where to find it](#where-to-find-it)
- [Feature controls](#feature-controls)
- [Device views](#device-views)
- [Controls](#controls)
- [Inventory diagnostics](#inventory-diagnostics)
- [Sensors](#sensors)
- [Per-array production](#per-array-production)
- [Diagnostic sensors](#diagnostic-sensors)
- [Attributes](#attributes)
- [Notes](#notes)
  - [Inventory behavior](#inventory-behavior)
  - [Dedicated device surfaces](#dedicated-device-surfaces)
  - [Installer parameter telemetry](#installer-parameter-telemetry)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Enphase Energy -> Devices -> **IQ Microinverters**.

## Feature controls

Enable the category under **Options -> Devices -> Microinverters**, then open **Options -> Features** for its independent features:

| Setting | Default | Effect |
| --- | ---: | --- |
| **Devices -> Microinverters** | Site selection | Enables the shared IQ Microinverters device, connectivity/inventory information, and related category entities. |
| **Features -> Device Features -> Enable Microinverter Lifetime Energy** | Off | Creates all supported per-inverter lifetime-production sensors. This is independent of the shared device/category entities. |
| **Features -> Advanced Features -> Enable Microinverter Power** | Off | Creates per-inverter parameter telemetry only when Enphase exposes installer-level parameters for the account/site. |

Power telemetry can include current power, available AC/DC voltage and current, frequency, temperature, signal/communication information, firmware, and last-reported/sample metadata. Enabling the option does not guarantee data for every inverter or every parameter; fields vary by model, site, and the values returned by Enphase.

<a href="images/options-v5-features-advanced.png" target="_blank" rel="noopener"><img src="images/options-v5-features-advanced.png" alt="Advanced Features with example saved selections. Export Limit and Installer Grid Profile are enabled here; all three feature defaults are off." width="420"></a>

## Device views

The **Sensors** section shows the active count, per-array Lifetime Energy and Current Power when supported, and optional individual Lifetime Energy/Power entities. **Diagnostic** contains connectivity, Last Reported, Total Array Size, and Total Inverter Capacity.

## Controls

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| None | - | No controls are exposed on this device. | - | - |

## Inventory diagnostics

Type inventory sensors are exposed for applicable non-device-specific inventory types, such as Generator when present:

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Type Inventory | `Sensor` | Inventory summary for an applicable non-device-specific device family. The state is the active member count. | <code>sensor.<wbr>&lt;type&gt;_<wbr>inventory</code> | <code>type_key</code><br><code>type_label</code><br><code>device_count</code><br><code>devices</code><br><code>status_counts</code><br><code>status_summary</code><br><code>model_counts</code><br><code>model_summary</code> |

## Sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Active Microinverters | `Sensor` | Count of currently reporting microinverters from the inventory snapshot. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>active_<wbr>microinverters</code> | <code>type_key</code><br><code>device_count</code><br><code>devices</code><br><code>model_counts</code><br><code>firmware_counts</code><br><code>status_type_counts</code> |
| Lifetime Energy | `Sensor` | Per-inverter lifetime production energy in `kWh`. High-cardinality device metadata was removed from state attributes in v4; use diagnostics for the full device payload. | <code>sensor.<wbr>&lt;inverter_<wbr>serial&gt;_<wbr>lifetime_<wbr>energy</code> | <code>sampled_at_utc</code><br><code>status</code><br><code>status_text</code><br><code>rssi</code> |
| Power | `Sensor` | Installer-only per-inverter parameter telemetry. The state is live power in watts; available AC/DC electrical values, temperature, signal, firmware, sample times, and parameter IDs appear as attributes. Disabled by default. | <code>sensor.<wbr>&lt;inverter_<wbr>serial&gt;_<wbr>power</code> | <code>power_w</code><br><code>ac_voltage_v</code><br><code>dc_voltage_v</code><br><code>ac_current_a</code><br><code>dc_current_a</code><br><code>ac_frequency_hz</code><br><code>temperature_c</code><br><code>signal_strength</code><br><code>firmware</code><br><code>sampled_at</code><br><code>parameter_ids</code> |

## Per-array production

Each nonempty array name in current inventory can expose **<array> Lifetime Energy** (`kWh`) and **<array> Current Power** (`W`). Both sum existing member readings, and become unavailable rather than publishing a partial total if a required member reading is missing, invalid, or negative. Attributes include `array_name` and `inverter_count`.

Array Lifetime Energy is independent of the individual Lifetime Energy feature. Array Current Power depends on available installer telemetry but remains enabled independently of the individual Power sensor feature setting. These entities do not themselves make extra cloud requests. Power has a 30-minute freshness limit based on the oldest required member reading. Lifetime Energy uses state class `total`, since an inventory/array-membership change can reduce the sum without being a meter reset. Do not substitute it blindly for the site total used in the Energy dashboard.

<a href="images/iq-microinverters-sensors-v5.png" target="_blank" rel="noopener"><img src="images/iq-microinverters-sensors-v5.png" alt="Microinverters Sensors card with named-array Lifetime Energy and Current Power; include individual sensors only if deliberately enabled." width="420"></a>

## Diagnostic sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Microinverter Connectivity Status | `Sensor` | Fleet connectivity summary: `Online`, `Offline`, `Degraded`, or `Unknown`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>microinverter_<wbr>connectivity_<wbr>status</code> | <code>total_inverters</code><br><code>reporting_inverters</code><br><code>status_counts</code><br><code>status_summary</code><br><code>power_telemetry_status</code><br><code>power_telemetry_next_retry</code> |
| Total Array Size | `Diagnostic sensor` | Static total DC panel nameplate capacity in `kW`, with per-array capacities in `arrays`. Discovered when panel capacity data is accessible and complete. | Select the actual entity in Home Assistant. | `arrays` |
| Total Inverter Capacity | `Diagnostic sensor` | Static total AC inverter nameplate capacity in `kVA`, with per-array capacities in `arrays`. Discovered independently of panel capacity. | Select the actual entity in Home Assistant. | `arrays` |
| Microinverter Last Reported | `Timestamp sensor` | Newest valid report time across the topology summary and every current microinverter. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>microinverter_<wbr>last_<wbr>reported</code> | <code>latest_reported_device</code> |

<a href="images/iq-microinverters-capacity-details-v5.png" target="_blank" rel="noopener"><img src="images/iq-microinverters-capacity-details-v5.png" alt="Total Array Size detail for this example site, with separate North/West array ratings in kW. Total Inverter Capacity is not shown." width="420"></a>

Example **Total Array Size** details in kW DC; this capture does not show the separate **Total Inverter Capacity** entity.

## Attributes

| Attribute(s) | Applies to | Description |
| --- | --- | --- |
| `type_key`, `type_label`, `device_count`, `devices`, `status_counts`, `status_summary`, `model_counts`, `model_summary` | Type Inventory | Inventory bucket details and summaries for applicable non-device-specific device families. |
| `type_key`, `device_count`, `devices`, `model_counts`, `firmware_counts`, `status_type_counts` | Active Microinverters | Inventory bucket details and fleet summaries. |
| `sampled_at_utc`, `status`, `status_text`, `rssi` | Lifetime Energy | Operational sample, state, and signal details. Stable/high-cardinality device metadata is intentionally omitted to reduce Recorder growth; these remaining attributes are excluded from Recorder history. |
| `power_w`, AC/DC voltage/current, frequency, temperature, signal, firmware, `sampled_at`, `parameter_ids` | Power | Installer bulk-parameter telemetry and the source parameter mapping. |
| `total_inverters`, `reporting_inverters`, `status_counts`, `status_summary` | Microinverter Connectivity Status | Fleet reporting and status summary. |
| `latest_reported_device` | Total Array Size | `Diagnostic sensor` | Static total DC panel nameplate capacity in `kW`, with per-array capacities in `arrays`. Discovered when panel capacity data is accessible and complete. | Select the actual entity in Home Assistant. | `arrays` |
| Total Inverter Capacity | `Diagnostic sensor` | Static total AC inverter nameplate capacity in `kVA`, with per-array capacities in `arrays`. Discovered independently of panel capacity. | Select the actual entity in Home Assistant. | `arrays` |
| Microinverter Last Reported | Metadata for the latest reporting inverter. |

## Notes

### Inventory behavior

- Retired devices are filtered from inventory-backed entities.
- In v4.3.0, incomplete, repeated, or malformed inventory pages preserve known inverters; pruning requires a complete inventory result.
- Mixed hardware sites can add or remove entities dynamically as inventory changes.
- Entity and device parent links are synchronized as inventory updates.

Invalid nonfinite lifetime-energy readings retain the last valid measurement. v4.3.0 also refreshes inverter snapshots when underlying telemetry changes, so delayed updates reach existing entities.

### Dedicated device surfaces

- Microinverter, IQ Battery, IQ EV Charger, Heat Pump, and IQ Gateway type-inventory sensors are not created. Legacy AC Battery support is removed in v5.
- Use the dedicated device pages and diagnostics for those device families.
- Inventory attributes for the active-count sensor include model, firmware, and array summaries when available.

### Installer parameter telemetry

- Power entities are created only after installer-level bulk parameter reads return data and are disabled by default. Enable the feature under **Options -> Features -> Advanced Features**, then enable individual entities if required from the IQ Microinverters device page.
- These entities were previously named Telemetry and categorized as Diagnostic. In v4 they are named Power and appear under Sensors without changing their registry identity.
- Power reads are paced and prioritized; successful power acquisition runs no more than once every 15 minutes, and diagnostic parameters refresh hourly. Requests are bounded with an independent timeout for each parameter; remaining requests stop immediately after rate limiting. Results are paginated until every requested inverter resolves, paging metadata reaches the end, or a bounded safety limit is reached. Fresh results from completed pages are published while only unresolved inverters retain bounded stale data; empty authoritative reads clear old values.
- Disabling the individual Lifetime Energy or Power feature removes its individual entities; enabling rediscovers them without changing capacity or connectivity entities. Fresh-install defaults are off; upgrades preserve saved choices.
- Total Array Size and Total Inverter Capacity are static metadata rather than live power, and are discovered independently of individual-sensor switches.
- Partial results retain useful readings with a 30-minute per-reading freshness limit. Full-batch failures retry after one, two, four, then six hours; a partial HTTP 429 keeps successful readings and the same cooldown. Optional telemetry HTTP 429 responses do not degrade overall Service Status and use concise, URL-free diagnostic reasons. Cooldown survives settings reload and Home Assistant restart. Microinverter Connectivity Status exposes telemetry status and next retry even before individual Power sensors are discovered.
- Per-inverter entities and telemetry capabilities discovered during delayed warmup are published after the later inventory/parameter response instead of remaining unavailable from the startup snapshot.

## Related pages

- [Enphase Cloud Device](Enphase-Cloud)
- [Getting Started: Features](Getting-Started#features)
- [Requesting Enphase Installer Access](Installer-Access)
- [Troubleshooting and Support](Troubleshooting-and-Support#missing-entities-or-controls)
