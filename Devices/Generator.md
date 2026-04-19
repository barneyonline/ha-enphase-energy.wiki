# Generator Device

Generator support is inventory-based.  
If generator members are exposed by the site inventory, a generator inventory sensor is created.

## Controls

No controls are exposed.

## Sensors

No non-diagnostic generator sensor is currently exposed.

## Diagnostic sensors

- `sensor.generator_inventory`: `Sensor`. Generator inventory summary showing the active member count plus device, model, and status metadata in attributes.

## Notes

- This entity appears only when generator inventory exists for the linked site.
