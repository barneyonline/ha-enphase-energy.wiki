<img src="images/banners/generator.svg" alt="Generator Device banner" width="100%">

Generator support is inventory-based.  
If generator members are exposed by the site inventory, a generator inventory sensor is created.

## Contents

- [Where to find it](#where-to-find-it)
- [Controls](#controls)
- [Sensors](#sensors)
- [Diagnostic sensors](#diagnostic-sensors)
- [Notes](#notes)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Enphase Energy -> Devices -> **Generator**.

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

## Related pages

- [Getting Started](Getting-Started#device-selection)
- [Using the Integration](Using-the-Integration#entities-and-services)
- [Troubleshooting and Support](Troubleshooting-and-Support)
