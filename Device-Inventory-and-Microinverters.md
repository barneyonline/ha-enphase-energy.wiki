# Device Inventory and Microinverters

This page describes the v2 inventory model and microinverter behavior.

## Device model

The integration no longer uses a single legacy site anchor device. It now builds Home Assistant devices by role:

- **Enphase Cloud** (cloud diagnostics + site energy sensors)
- **Gateway**
- **Battery**
- **EV Chargers**
- **Microinverters** (when enabled)

`System Controller` and meter data are surfaced through dedicated Gateway diagnostics entities.

![Integration devices showing type buckets](images/integration-devices-type-buckets.png)

## Category-based onboarding

Setup and reconfigure use category toggles instead of per-charger selection.

- `Gateway`
- `Battery`
- `EV Chargers`
- `Microinverters`

Use reconfigure to turn categories on/off later.

![Reconfigure with category toggles](images/reconfigure-device-categories.png)

## Inventory diagnostics

Type inventory sensors are exposed for applicable non-gateway types (for example Battery, EV Chargers, System Controller, Generator when present):

- `sensor.<type>_inventory`

State:

- Active member count.

Key attributes:

- `type_key`, `type_label`, `device_count`
- `devices`
- `status_counts`, `status_summary`
- `model_counts`, `model_summary`

## Microinverter entities

When `Microinverters` is enabled:

- A shared **Microinverters** device is created.
- One lifetime energy sensor is created per inverter:
  - `sensor.<inverter_serial>_lifetime_energy`
- Units are `kWh`.
- Additional microinverter diagnostics are provided:
  - `Microinverter Connectivity Status`
  - `Active Microinverters`
  - `Microinverter Last Reported`

![Microinverters device with sensors](images/microinverters-device-sensors.png)

## Notes

- Retired devices are filtered from inventory-backed entities.
- Entity/device parent links are synchronized as inventory updates.
- Mixed hardware sites can add/remove entities dynamically as inventory changes.
