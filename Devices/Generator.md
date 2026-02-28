# Generator Device

Generator support is inventory-based.  
If generator members are exposed by the site inventory, a generator inventory sensor is created.

## Controls

No controls are exposed.

## Sensors

No non-diagnostic generator sensor is currently exposed.

## Diagnostic sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `sensor.generator_inventory` | Sensor | Generator inventory summary. | Integer count (`0..n`). | Number of active generator members in inventory; attributes include device/member and status/model summaries when available. |

## Notes

- This entity appears only when generator inventory exists for the linked site.
