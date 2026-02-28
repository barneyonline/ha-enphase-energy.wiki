# Device Inventory and Microinverters

This page focuses on inventory diagnostics and microinverter behavior.
For category setup, device-model mapping, and migration impact, see [Device Model and Migration](../Device-Model-and-Migration).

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

When `Microinverters` is enabled, a shared **Microinverters** device is created and populated from inventory.
For complete entity details (including states and meanings), use [IQ Microinverters Device](IQ-Microinverters).

![Microinverters device with sensors](../images/microinverters-device-sensors.png)

## Notes

- Retired devices are filtered from inventory-backed entities.
- Entity/device parent links are synchronized as inventory updates.
- Mixed hardware sites can add or remove entities dynamically as inventory changes.

## Related pages

- [Device Model and Migration](../Device-Model-and-Migration)
- [Devices](../Devices)
- [Using the Integration](../Using-the-Integration)
