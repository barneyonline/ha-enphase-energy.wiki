# Device Model and Migration

This page is the canonical reference for category selection, type-device mapping, and migration behavior.

## Current device model

The integration no longer uses one legacy site-anchor device. It creates Home Assistant devices by role:

- Enphase Cloud
- IQ Gateway
- IQ System Controller (when exposed)
- IQ Battery
- IQ EV Charger (one per charger serial)
- IQ Microinverters (shared)
- Heat Pump (when present)
- Generator (when present)

See [Devices](Devices) for per-device entity details.

## Category-based onboarding

Setup and reconfigure use category toggles:

- `Gateway`
- `Battery`
- `EV Chargers`
- `Heat Pump`
- `Microinverters`

These toggles control which device families and entities are created.

## Reconfigure behavior

Reconfigure updates category selection and credentials without removing the integration.

- Reconfigure stays bound to the original site.
- To move to a different site/account, remove the entry and add a new integration entry.
- Entry titles normalize to `Site: <site_id>`.

## Migration impact

Legacy site-anchored entities are migrated to type devices.

- Existing automations and scripts that target old devices/entities may need target re-selection.
- Device parent links may adjust as inventory refreshes.
- Mixed-hardware sites can add or remove entities dynamically as inventory changes.
- Heat Pump and IQ Energy Router entities can now appear from dedicated HEMS inventory even when older inventory payloads did not expose them.

## Upgrade checklist

1. Update the integration and restart Home Assistant.
2. Open automations/scripts that target Enphase devices.
3. Re-select targets if they still point to legacy site-anchored devices.
4. Validate category toggles in integration options.

## Related pages

- [Getting Started](Getting-Started)
- [Using the Integration](Using-the-Integration)
- [Troubleshooting and Support](Troubleshooting-and-Support)
- [Device Inventory and Microinverters](Inventory-and-Microinverters)
