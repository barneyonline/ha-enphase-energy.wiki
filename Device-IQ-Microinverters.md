# IQ Microinverters Device

The shared **IQ Microinverters** device appears when microinverters are enabled and detected.

## Controls

No controls are exposed on this device.

## Sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `sensor.enphase_site_<site_id>_active_microinverters` | Sensor | Count of currently reporting microinverters. | Integer `0..n` or `unknown`/`unavailable`. | Number of reporting microinverters in inventory snapshot. |
| `sensor.<inverter_serial>_lifetime_energy` | Sensor | Per-inverter lifetime production energy. | Numeric `kWh` total-increasing. | Lifetime energy for each microinverter serial. |

## Diagnostic sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `sensor.enphase_site_<site_id>_microinverter_connectivity_status` | Sensor | Fleet connectivity summary. | `Online`, `Offline`, `Degraded`, `Unknown` | `Online`: all reporting. `Offline`: none reporting and not-reporting members exist. `Degraded`: partial reporting. `Unknown`: only unknown status available. |
| `sensor.enphase_site_<site_id>_microinverter_last_reported` | Sensor (timestamp) | Latest report timestamp across microinverters. | Timestamp or `unknown`/`unavailable`. | Most recent telemetry timestamp among microinverter members. |

## Notes

- Microinverter type-inventory sensor is not created; dedicated fleet diagnostics above are used instead.
- Inventory attributes for active-count sensor include model/firmware/array summaries when available.
