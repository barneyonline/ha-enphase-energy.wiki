<img src="images/banners/using-the-integration.svg" alt="Using the Integration banner" width="100%">

Use this page as the operating reference for services, entity locations, tariff actions, and Energy Dashboard setup.

## Contents

- [Common tasks](#common-tasks)
- [Entities and services](#entities-and-services)
- [Energy dashboard](#energy-dashboard)
- [Related pages](#related-pages)

## Common tasks

- [Entities and services reference](Using-the-Integration#entities-and-services)
- [Battery scheduler](Battery-Scheduler)
- [Charge from grid schedule](Charge-From-Grid-Schedule)
- [Grid control OTP workflow](Grid-Control-OTP)
- [Envoy history migration](Envoy-History-Migration)
- [Inventory and microinverters](IQ-Microinverters)
- [Energy dashboard](Using-the-Integration#energy-dashboard)
- [IQ EV Charger](IQ-EV-Charger)
- [Update tariff action](Using-the-Integration#update-tariff-action)

## Entities and services

Entity details are organized by device. For controls, sensors, diagnostics, and state meanings, use:

- [Enphase Cloud Device](Enphase-Cloud)
- [IQ Gateway Device](IQ-Gateway)
- [IQ Battery Device](IQ-Battery)
- [AC Battery Device](AC-Battery)
- [IQ EV Charger Device](IQ-EV-Charger)
- [IQ Microinverters Device](IQ-Microinverters)
- [Heat Pump Device](Heat-Pump)
- [Generator Device](Generator)

| View | Screenshot |
| --- | --- |
| Controls | <img src="images/controls-card.png" alt="Controls card" width="420"> |
| Sensors | <img src="images/sensors-card.png" alt="Sensors card" width="420"> |
| Diagnostic sensors | <img src="images/diagnostic-card.png" alt="Diagnostic card" width="420"> |

### Services (actions)

Use these from Developer Tools -> Actions, scripts, automations, or dashboard actions. Prefer selecting the relevant Enphase entity/device as the target; use `site_id` or `config_entry_id` only when an action needs an explicit site and no target is available.

| Action | Use it for | Required data | How to use it |
| --- | --- | --- | --- |
| `enphase_ev.start_charging` | Start an EV charging session on a selected charger. | None. | Target a charger start button/entity or charger device. Optional advanced fields: `charging_level` in amps (`6`-`40`) and `connector_id` (`1` or `2`). The charger still follows its configured mode and authentication requirements. |
| `enphase_ev.stop_charging` | Stop an active EV charging session. | None. | Target the charger stop button/entity or charger device. Use this for manual stop buttons, automations, or emergency stop flows. |
| `enphase_ev.trigger_message` | Ask a charger to send an OCPP message and return the cloud response. | `requested_message`. | Target a charger and choose one of `BootNotification`, `DiagnosticsStatusNotification`, `FirmwareStatusNotification`, `Heartbeat`, `MeterValues`, or `StatusNotification`. Diagnostic/firmware/boot requests may require `confirm_advanced: true`. |
| `enphase_ev.clear_reauth_issue` | Clear auth-related Home Assistant repair issues after credentials or cloud access have recovered. | None. | Target an Enphase site/device or provide `site_id`. Use only after the underlying auth problem is resolved; it clears repair notifications such as `reauth_required` and `auth_blocked`. |
| `enphase_ev.try_reauth_now` | Retry reauthentication immediately using stored credentials. | None. | Target an Enphase site/device or provide `site_id`. This only works when the password was stored and should not be looped aggressively while Enphase is blocking authentication. |
| `enphase_ev.start_live_stream` | Temporarily request faster cloud status updates. | None. | Target any Enphase entity/device for the site or provide `site_id`. Useful before dashboards or automations need short-lived faster charger status updates. |
| `enphase_ev.stop_live_stream` | Stop the live-stream fast-update request. | None. | Target any Enphase entity/device for the site or provide `site_id`. Use when a manual live-stream request is no longer needed. |
| `enphase_ev.sync_schedules` | Refresh EV charger schedules and scheduler editor state from Enphase. | None. | Optionally pass one or more charger `device_id` values for a targeted sync. Use after editing schedules in Enphase or when the on-device editor looks stale. |
| `enphase_ev.update_tariff` | Update IQ Gateway tariff rate entities, billing-cycle details, or tariff structures. | Depends on update type. | See [Update tariff action](Using-the-Integration#update-tariff-action) below. Tariff entities are documented on [IQ Gateway](IQ-Gateway#tariff-entities). |
| `enphase_ev.update_cfg_schedule` | Update the existing Charge From Grid schedule in one cloud write. | At least one of `start_time`, `end_time`, or `limit`. | Target the battery/site or provide `site_id`. Omitted values are preserved from the current CFG schedule. This is the simplest automation path when you only need to adjust the existing CFG window or charge limit. |
| `enphase_ev.force_refresh` | Refresh battery schedule data immediately. | None. | Target the battery/site or provide `site_id`/`config_entry_id`. This refreshes battery schedule inventory only; it does not change schedules. |
| `enphase_ev.add_schedule` | Create a battery schedule for CFG, DTG, or RBD. | `schedule_type`, `start_time`, `end_time`, `limit`, `days`. | Use `schedule_type: cfg`, `dtg`, or `rbd`. `days` uses Monday=`1` through Sunday=`7`. Target the battery/site or provide `site_id`/`config_entry_id`. |
| `enphase_ev.update_schedule` | Update a battery schedule by Enphase schedule ID. | `schedule_id`, `schedule_type`, `start_time`, `end_time`, `limit`, `days`, `confirm`. | Use schedule IDs from the battery schedule summary sensors. Set `confirm: true` to apply the update. Target the battery/site or provide `site_id`/`config_entry_id`. |
| `enphase_ev.delete_schedule` | Delete one or more battery schedules by Enphase schedule ID. | `confirm` plus `schedule_id` or `schedule_ids`. | Use `schedule_id` for one schedule or `schedule_ids` for multiple IDs. Set `confirm: true`; blank or unconfirmed deletes are rejected. |
| `enphase_ev.validate_schedule` | Check whether battery schedule editing is available for a schedule family. | `schedule_type`. | Use before creating automation-heavy schedule workflows. Returns whether the selected family (`cfg`, `dtg`, or `rbd`) is currently writable for the site/account. |
| `enphase_ev.request_grid_toggle_otp` | Request the one-time code needed for grid mode changes. | None. | Target the gateway/site or provide `site_id`. Use only when `Grid Control Status` is ready; the OTP is sent by Enphase to the registered email/SMS destination. |
| `enphase_ev.set_grid_mode` | Change grid mode after receiving the OTP. | `mode`, `otp`. | Use `mode: on_grid` or `off_grid` with the 4-digit OTP. Target the gateway/site or provide `site_id`. The action is blocked when grid-control guards are active. |

#### Update tariff action

Open Home Assistant at **Developer Tools -> Actions** and choose **Enphase EV Charger: Update Tariff**. Tariff entities are documented on [IQ Gateway](IQ-Gateway#tariff-entities).

The action can update billing details, existing rate entities, and full tariff structures. Combined writes are validated before the first write, but Enphase uses separate billing and tariff endpoints. A network failure after one endpoint succeeds can leave a partial remote update.

##### Simple rate edits

Use this when the tariff structure already exists and you only want to change a visible import/export tariff rate.

Option 1: select a tariff rate number entity as the action target, then set:

```yaml
rate: 0.31
```

Option 2: specify the entity directly:

```yaml
rate_entity: number.iq_gateway_import_rate_peak
rate: 0.31
```

Option 3: use explicit import/export fields:

```yaml
import_rate_entity: number.iq_gateway_import_rate_peak
import_rate: 0.31
export_rate_entity: number.iq_gateway_export_rate_peak
export_rate: 0.08
```

Option 4: update several rate entities at once:

```yaml
rates:
  - entity_id: number.iq_gateway_import_rate_peak
    rate: 0.31
  - entity_id: number.iq_gateway_export_rate_solar_peak
    rate: 0.08
```

##### Billing cycle

If you provide any billing field, provide all three:

```yaml
billing_start_date: "2026-05-01"
billing_frequency: MONTH
billing_interval_value: 1
```

Valid billing frequencies are `MONTH` and `DAY`. Month intervals support `1..24`; day intervals support `1..100`.

##### Guided structural edits

Use these when changing the tariff shape. Start by enabling one or both toggles:

```yaml
configure_import_tariff: true
configure_export_tariff: true
```

Then choose the tariff type:

```yaml
import_tariff_type: flat      # flat, tou, tiered
export_tariff_type: tou       # flat, tou, tiered
```

Choose the variation:

```yaml
import_variation: single      # single, seasonal, weekends, seasonal-and-weekends
export_variation: weekends
```

For export, choose the export plan:

```yaml
export_plan: netFit           # netFit, grossFit, nem
```

##### Flat tariff example

```yaml
site_id: "3381244"
configure_import_tariff: true
import_tariff_type: flat
import_flat_rate: 0.25

configure_export_tariff: true
export_tariff_type: flat
export_plan: netFit
export_flat_rate: 0.08
```

##### Time-of-use example

Use `*_periods` rows. Days are `1..7` for Monday through Sunday. Times can be `HH:MM` or minutes after midnight. Empty start/end means an all-day/default period.

```yaml
site_id: "3381244"
configure_import_tariff: true
import_tariff_type: tou
import_variation: weekends
import_periods:
  - season_id: default
    day_group_id: weekday
    days: [1, 2, 3, 4, 5]
    period_id: peak
    period_type: peak
    start_time: "15:00"
    end_time: "21:00"
    rate: 0.42
  - season_id: default
    day_group_id: weekend
    days: [6, 7]
    period_id: off-peak
    period_type: off-peak
    start_time: ""
    end_time: ""
    rate: 0.24
```

##### Seasonal TOU example

```yaml
configure_import_tariff: true
import_tariff_type: tou
import_variation: seasonal-and-weekends
import_periods:
  - season_id: summer
    start_month: 1
    end_month: 3
    day_group_id: weekday
    days: [1, 2, 3, 4, 5]
    period_id: peak
    period_type: peak
    start_time: "15:00"
    end_time: "21:00"
    rate: 0.44
  - season_id: winter
    start_month: 4
    end_month: 12
    day_group_id: weekend
    days: [6, 7]
    period_id: off-peak
    period_type: off-peak
    start_time: ""
    end_time: ""
    rate: 0.16
```

##### Tiered tariff example

Use `end_value: -1` for the final unbounded tier.

```yaml
site_id: "3381244"
configure_import_tariff: true
import_tariff_type: tiered
import_variation: single
import_off_peak_rate: 0.04
import_tiers:
  - season_id: default
    tier_id: tier-1
    start_value: 0
    end_value: 10
    rate: 0.18
  - season_id: default
    tier_id: tier-2
    start_value: 10
    end_value: -1
    rate: 0.27
```

##### Advanced raw payloads

For exact control, use one of:

```yaml
purchase_tariff: {...}
buyback_tariff: {...}
tariff_payload: {...}
```

`purchase_tariff` replaces only import, `buyback_tariff` replaces only export, and `tariff_payload` replaces the full tariff payload. These are powerful fields and should be used only when you know the Enphase payload shape.

## Energy dashboard

Site energy flow sensors live on the **Enphase Cloud** device and are enabled by default.

In Settings -> Dashboards -> Energy, map:

- Grid Consumption -> Site Grid Import
- Return to Grid -> Site Grid Export
- Solar Production -> Site Solar Production
- Battery Charge / Discharge -> Site Battery Charge and Site Battery Discharge

Site Consumption is available for total usage dashboards but is optional for Energy.

For live dashboard cards, graphs, or automation conditions, the cloud device can also expose:

- `Current Production Power`
- `Current Grid Power`
- `Current Battery Power`

`Current Grid Power` is signed: positive means grid import and negative means grid export. `Current Battery Power` is also signed: positive means battery discharge and negative means battery charge.

These live power sensors are informational and are not used for Energy Dashboard totals.
The derived grid/battery power sensors stay unavailable until the first real lifetime-energy interval arrives after startup or restore, which avoids showing lifetime totals as instantaneous watts or impossible startup spikes. `Current Production Power` also keeps the last good live sample if the upstream live-power payload is temporarily malformed.

Additional lifetime-energy sensors can appear when supported by your site payloads:

- `Site EVSE Charging`
- `Site Heat Pump Consumption`
- `Site Water Heater Consumption`

Optional Heat Pump and Water Heater lifetime entities are only created when those channels are present in the current lifetime-energy/HEMS payloads; unsupported channels are skipped and stale entities are removed.

![Site energy sensors enabled](images/site-energy-sensors.png)

## Related pages

- [Getting Started](Getting-Started)
- [Troubleshooting and Support](Troubleshooting-and-Support)
- [Automation Examples](Automation-Examples)
