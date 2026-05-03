<img src="images/banners/iq-microinverters.svg" alt="IQ Microinverters Device banner" width="100%">

The shared **IQ Microinverters** device appears when microinverters are enabled and detected.

This page also covers inventory diagnostics that used to live on the separate **Device Inventory and Microinverters** page.

## Contents

- [Where to find it](#where-to-find-it)
- [Controls](#controls)
- [Inventory diagnostics](#inventory-diagnostics)
- [Sensors](#sensors)
- [Diagnostic sensors](#diagnostic-sensors)
- [Notes](#notes)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Enphase Energy -> Devices -> **IQ Microinverters**.

## Controls

| Entity | Type | Description |
| --- | --- | --- |
| None | - | No controls are exposed on this device. |

## Inventory diagnostics

Type inventory sensors are exposed for applicable non-device-specific inventory types, such as Generator when present:

- `sensor.<type>_inventory`: `Sensor`. Inventory summary for that device family.

State:

- Active member count.

Key attributes:

- `type_key`, `type_label`, `device_count`
- `devices`
- `status_counts`, `status_summary`
- `model_counts`, `model_summary`

## Sensors

| Entity | Type | Description |
| --- | --- | --- |
| `sensor.enphase_site_<site_id>_active_microinverters` | `Sensor` | Count of currently reporting microinverters from the inventory snapshot. |
| `sensor.<inverter_serial>_lifetime_energy` | `Sensor` | Per-inverter lifetime production energy in `kWh`. |

## Diagnostic sensors

| Entity | Type | Description |
| --- | --- | --- |
| `sensor.enphase_site_<site_id>_microinverter_connectivity_status` | `Sensor` | Fleet connectivity summary: `Online`, `Offline`, `Degraded`, or `Unknown`. |
| `sensor.enphase_site_<site_id>_microinverter_last_reported` | `Timestamp sensor` | Most recent telemetry report time across microinverter members. |

## Notes

- Retired devices are filtered from inventory-backed entities.
- Entity and device parent links are synchronized as inventory updates.
- Mixed hardware sites can add or remove entities dynamically as inventory changes.
- Microinverter, IQ Battery, AC Battery, IQ EV Charger, Heat Pump, and IQ Gateway type-inventory sensors are not created; their dedicated device pages and diagnostics are used instead.
- Inventory attributes for active-count sensor include model/firmware/array summaries when available.

![Microinverters device with sensors](images/microinverters-device-sensors.png)

## Related pages

- [Enphase Cloud Device](Enphase-Cloud)
- [Getting Started](Getting-Started#device-selection)
- [Troubleshooting and Support](Troubleshooting-and-Support#missing-entities-or-controls)
