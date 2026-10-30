<img src="images/banners/enphase-style/generator.png" alt="Generator Device banner" width="100%">

Generator support is inventory-based.  
If generator members are exposed by the site inventory, a generator inventory sensor is created.

## Contents

- [Where to find it](#where-to-find-it)
- [Controls](#controls)
- [Sensors](#sensors)
- [Diagnostic sensors](#diagnostic-sensors)
- [Attributes](#attributes)
- [Notes](#notes)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Enphase Energy -> Devices -> **Generator**.

## Controls

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| None | - | No controls are exposed. | - | - |

## Sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| None | - | No non-diagnostic generator sensor is currently exposed. | - | - |

## Diagnostic sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Generator Inventory | `Sensor` | Generator inventory summary showing the active member count plus device, model, and status metadata in attributes. | <code>sensor.<wbr>generator_<wbr>inventory</code> | <code>type_key</code><br><code>type_label</code><br><code>device_count</code><br><code>devices</code><br><code>status_counts</code><br><code>model_summary</code> |

## Attributes

| Attribute(s) | Applies to | Description |
| --- | --- | --- |
| `type_key`, `type_label`, `device_count`, `devices`, `status_counts`, `model_summary` | Generator Inventory | Generator inventory bucket details and fleet summary. |

## Notes

### Availability

- The generator inventory sensor appears only when generator inventory exists for the linked site and the device type is selected.

## Related pages

- [Getting Started](Getting-Started#device-selection)
- [Using the Integration](Using-the-Integration#entities-and-services)
- [Troubleshooting and Support](Troubleshooting-and-Support)
