<img src="images/banners/iq-microinverters.svg" alt="IQ Microinverters Device banner" width="100%">

The shared **IQ Microinverters** device appears when microinverters are enabled and detected.

This page also covers inventory diagnostics that used to live on the separate **Device Inventory and Microinverters** page.

## Contents

- [Where to find it](#where-to-find-it)
- [Device views](#device-views)
- [Controls](#controls)
- [Inventory diagnostics](#inventory-diagnostics)
- [Sensors](#sensors)
- [Diagnostic sensors](#diagnostic-sensors)
- [Attributes](#attributes)
- [Notes](#notes)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Enphase Energy -> Devices -> **IQ Microinverters**.

## Device views

| View | Screenshot |
| --- | --- |
| **Sensors** show active microinverter summary data plus per-inverter lifetime production energy. | <a href="images/iq-microinverters-sensors.png" target="_blank" rel="noopener"><img src="images/iq-microinverters-sensors.png" alt="IQ Microinverters sensors" width="360"></a> |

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
| Lifetime Energy | `Sensor` | Per-inverter lifetime production energy in `kWh`. | <code>sensor.<wbr>&lt;inverter_<wbr>serial&gt;_<wbr>lifetime_<wbr>energy</code> | <code>sampled_at_utc</code><br><code>serial_number</code><br><code>inverter_id</code><br><code>status_text</code><br><code>lifetime_production_wh</code> |

## Diagnostic sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Microinverter Connectivity Status | `Sensor` | Fleet connectivity summary: `Online`, `Offline`, `Degraded`, or `Unknown`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>microinverter_<wbr>connectivity_<wbr>status</code> | <code>total_inverters</code><br><code>reporting_inverters</code><br><code>status_counts</code><br><code>status_summary</code> |
| Microinverter Last Reported | `Timestamp sensor` | Most recent telemetry report time across microinverter members. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>microinverter_<wbr>last_<wbr>reported</code> | <code>latest_reported_device</code> |

## Attributes

| Attribute(s) | Applies to | Description |
| --- | --- | --- |
| `type_key`, `type_label`, `device_count`, `devices`, `status_counts`, `status_summary`, `model_counts`, `model_summary` | Type Inventory | Inventory bucket details and summaries for applicable non-device-specific device families. |
| `type_key`, `device_count`, `devices`, `model_counts`, `firmware_counts`, `status_type_counts` | Active Microinverters | Inventory bucket details and fleet summaries. |
| `sampled_at_utc`, `serial_number`, `inverter_id`, `status_text`, `lifetime_production_wh` | Lifetime Energy | Per-inverter identity, status, and raw lifetime production value. |
| `total_inverters`, `reporting_inverters`, `status_counts`, `status_summary` | Microinverter Connectivity Status | Fleet reporting and status summary. |
| `latest_reported_device` | Microinverter Last Reported | Metadata for the latest reporting inverter. |

## Notes

### Inventory behavior

- Retired devices are filtered from inventory-backed entities.
- Mixed hardware sites can add or remove entities dynamically as inventory changes.
- Entity and device parent links are synchronized as inventory updates.

### Dedicated device surfaces

- Microinverter, IQ Battery, AC Battery, IQ EV Charger, Heat Pump, and IQ Gateway type-inventory sensors are not created.
- Use the dedicated device pages and diagnostics for those device families.
- Inventory attributes for the active-count sensor include model, firmware, and array summaries when available.

## Related pages

- [Enphase Cloud Device](Enphase-Cloud)
- [Getting Started](Getting-Started#device-selection)
- [Troubleshooting and Support](Troubleshooting-and-Support#missing-entities-or-controls)
