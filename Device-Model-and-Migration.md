# Device Model and Migration

This page is the canonical reference for category selection, type-device mapping, and migration behavior.

## Current device model

The integration no longer uses one legacy site-anchor device. It creates Home Assistant devices by role:

- Enphase Cloud
- IQ Gateway
- IQ Battery
- AC Battery (BETA, when supported)
- IQ EV Charger (one per charger serial)
- IQ Microinverters (shared)
- Heat Pump (when present)
- Generator (when present)

System-controller and grid-control entities are documented under **IQ Gateway**.

See [Devices](Devices) for per-device entity details.

## Category-based onboarding

Setup and reconfigure use category toggles:

- `Gateway`
- `Battery`
- `AC Battery`
- `EV Chargers`
- `Heat Pump`
- `Microinverters`

These toggles control which device families and entities are created.

`AC Battery` only appears as a selectable category when the site reports `BatteryConfig.hasAcb=true`.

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
- `v2.7.5` adds **BETA** support for **AC Battery** as a dedicated type device with its own entities and controls.

## Recent entity-surface changes

- The cloud live-power entity was renamed from `sensor.enphase_site_<site_id>_current_power_consumption` to `sensor.enphase_site_<site_id>_current_production_power` (`Current Production Power`) to match the observed `get_latest_power` endpoint semantics.
- The old split `sensor.enphase_site_<site_id>_grid_import_power` and `sensor.enphase_site_<site_id>_grid_export_power` entities were replaced by one signed `sensor.enphase_site_<site_id>_grid_power` entity (`Current Grid Power`). Import is positive and export is negative.
- `sensor.enphase_site_<site_id>_heat_pump_status` now reports runtime activity (`Idle`/`Running`) instead of the old overall health summary.
- `sensor.enphase_site_<site_id>_heat_pump_daily_energy` was added in `v2.6.1`. It now follows `/pv/systems/<site>/today`, while the optional disabled-by-default grid/solar/battery breakdown sensors remain diagnostic HEMS daily-consumption entities.
- The legacy `sensor.enphase_site_<site_id>_heat_pump_sg_ready_gateway` entity was removed in `v2.4.0`, but `v2.6.1` reintroduced it as a dedicated inventory diagnostic for discovered `SG_READY_GATEWAY` members. Runtime SG-Ready diagnostics still live on `sensor.enphase_site_<site_id>_heat_pump_connectivity_status`, `sensor.enphase_site_<site_id>_heat_pump_sg_ready_mode`, `binary_sensor.enphase_site_<site_id>_heat_pump_sg_ready_active`, and `sensor.enphase_site_<site_id>_heat_pump_last_reported`.
- `sensor.<battery_serial>_status` now reports IQ Battery runtime state (`Charging`, `Discharging`, `Idle`, `Unknown`) instead of the older diagnostic health label.
- `sensor.enphase_site_<site_id>_battery_active_microinverters` and `sensor.battery_inventory` were removed in `v2.5.0`.
- `v2.7.5` adds the new **AC Battery** device surface, including `AC Battery Sleep Mode`, `AC Battery Target State of Charge`, aggregate status/power/last-reported sensors, and per-battery telemetry entities.
- `v2.8.0` adds optional battery schedule inventory sensors and a shared battery schedule editor on the **IQ Battery** device when **Battery Scheduler** is enabled in integration options.
- The EV charger scheduler surface now uses on-device editor entities (`Schedule`, weekday switches, start/end time, refresh/save/delete) instead of Home Assistant `schedule` helpers.
- The older standalone IQ Battery CFG/DTG/RBD time and limit entities were folded into the shared battery schedule editor and switch attributes. Use the battery schedule editor or `enphase_ev.update_cfg_schedule` for edits.
- Review dashboards, template sensors, statistics cards, and automations if they referenced the removed split grid-power entities, older heat-pump SG-Ready assumptions, the removed battery inventory / active-microinverter entities, or the old per-battery `Status` meaning.

## Upgrade checklist

1. Update the integration and restart Home Assistant.
2. Open automations/scripts that target Enphase devices.
3. Re-select targets if they still point to legacy site-anchored devices.
4. Update any cards, templates, or automations that still reference removed split grid-power entities, older heat-pump SG-Ready assumptions, removed battery inventory / active-microinverter entities, or the old per-battery `Status` meaning.
5. Validate category toggles in integration options.
6. If upgrading to `v2.7.5` or later and your site supports AC Battery, enable the new **AC Battery** category and review the new device/entities.
7. If you previously used charger schedule helpers, move to the new on-device charger schedule editor entities on each IQ EV Charger.
8. If you previously used standalone battery CFG/DTG/RBD time or limit entities, move those workflows to the shared battery schedule editor, schedule-family switch attributes, or `enphase_ev.update_cfg_schedule`.

## Related pages

- [Getting Started](Getting-Started)
- [Using the Integration](Using-the-Integration)
- [Envoy History Migration](Envoy-History-Migration)
- [Troubleshooting and Support](Troubleshooting-and-Support)
- [IQ Microinverters Device](IQ-Microinverters)
