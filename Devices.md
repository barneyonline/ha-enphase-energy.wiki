# Devices

Each supported device now has its own page with full entity details (controls, sensors, diagnostics, and all states/options).

## Device pages

- Enphase Cloud: [Enphase Cloud Device](Enphase-Cloud)
- IQ Gateway: [IQ Gateway Device](IQ-Gateway)
- IQ Battery: [IQ Battery Device](IQ-Battery)
- AC Battery: [AC Battery Device](AC-Battery)
- IQ EV Charger: [IQ EV Charger Device](IQ-EV-Charger)
- IQ Microinverters: [IQ Microinverters Device](IQ-Microinverters)
- Heat Pump: [Heat Pump Device](Heat-Pump)
- Generator: [Generator Device](Generator)

## Notes

- Device/entity availability depends on selected categories and site hardware/capabilities.
- **AC Battery** is new in `v2.7.5` and is currently **BETA**. Its category only appears when the site reports `BatteryConfig.hasAcb=true`.
- System-controller and grid-control entities are documented on the **IQ Gateway** page.
- Site tariff sensors and editable tariff-rate number entities attach to the **IQ Gateway** device when available, otherwise to the cloud/site device.
- Advisory firmware update entities can appear on **IQ Gateway** and **IQ EV Charger** devices when Enphase firmware metadata is available. They report status and release-note links only; firmware installation remains controlled by Enphase.
- **IQ Gateway** can also expose IQ Energy Router diagnostics sourced from dedicated HEMS inventory.
- **Heat Pump** can now appear from dedicated HEMS inventory even when legacy inventory omits heat-pump members, and can expose daily-energy plus SG-Ready gateway diagnostics when those HEMS endpoints are available.

## Related pages

- [Using the Integration](Using-the-Integration)
- [Device Model and Migration](Device-Model-and-Migration)
- [Battery and Grid Controls](Battery-and-Grid-Controls)
- [IQ Microinverters Device](IQ-Microinverters)
