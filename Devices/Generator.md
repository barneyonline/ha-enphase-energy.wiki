Generator support is inventory-based.  
If generator members are exposed by the site inventory, a generator inventory sensor is created.

## Controls

| Entity | Type | Description |
| --- | --- | --- |
| None | - | No controls are exposed. |

## Sensors

| Entity | Type | Description |
| --- | --- | --- |
| None | - | No non-diagnostic generator sensor is currently exposed. |

## Diagnostic sensors

| Entity | Type | Description |
| --- | --- | --- |
| `sensor.generator_inventory` | `Sensor` | Generator inventory summary showing the active member count plus device, model, and status metadata in attributes. |

## Notes

- The generator inventory sensor appears only when generator inventory exists for the linked site and the device type is selected.
