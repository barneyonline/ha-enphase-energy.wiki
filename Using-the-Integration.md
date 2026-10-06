<img src="images/banners/using-the-integration.svg" alt="Using the Integration banner" width="100%">

Use this page as the operating reference for services, entity locations, tariff actions, and Energy Dashboard setup.

## Contents

- [Common tasks](#common-tasks)
- [Entities and services](#entities-and-services)
  - [Services (actions)](#services-actions)
- [Control confirmation](#control-confirmation)
- [Energy dashboard](#energy-dashboard)
- [Related pages](#related-pages)

## Common tasks

- [Entities and services reference](Using-the-Integration#entities-and-services)
- [Battery scheduler](Battery-Scheduler)
- [Charge from grid schedule](Charge-From-Grid-Schedule)
- [Grid control OTP workflow](Grid-Control-OTP)
- [Grid profile control](Grid-Profile-Control)
- [VPP/ELRP event monitoring](Enphase-Cloud#vpp-events-calendar-and-sensors)
- [Envoy history migration](Envoy-History-Migration)
- [Inventory and microinverters](IQ-Microinverters)
- [Energy dashboard](Using-the-Integration#energy-dashboard)
- [IQ EV Charger](IQ-EV-Charger)
- [Update tariff action](Using-the-Integration#update-tariff-action)

## Entities and services

See [Upgrade to v5](Upgrade-to-v5) for retired entities and display-name changes. The action domain remains `enphase_ev`.

Entity details are organized by device. For controls, sensors, diagnostics, and state meanings, use:

- [Enphase Cloud Device](Enphase-Cloud)
- [IQ Gateway Device](IQ-Gateway)
- [IQ Battery Device](IQ-Battery)
- [IQ EV Charger Device](IQ-EV-Charger)
- [IQ Microinverters Device](IQ-Microinverters)
- [Heat Pump Device](Heat-Pump)
- [Generator Device](Generator)

### Services (actions)

Export Limit, Grid Profile, and Microinverter Power toggles are under **Features -> Advanced Features**. See [Export Limit](Export-Limit) for its guided flow and [Activity](Activity) for optional descriptive event messages.

Use these from Developer Tools -> Actions, scripts, automations, or dashboard actions. Prefer selecting the relevant Enphase entity/device as the target; use `site_id` or `config_entry_id` only when an action needs an explicit site and no target is available. The two Grid Mode actions require `config_entry_id` without an entity/device target or `site_id` fallback. Administrator requirements are listed below.

| Action | Use it for | Required data | How to use it | Home Assistant admin |
| --- | --- | --- | --- | --- |
| `enphase_ev.start_charging` | Start an EV charging session on a selected charger. | None. | Target the Charging switch, an existing charger entity, or the charger device. Optional advanced fields: `charging_level` in amps (`6`-`40`) and `connector_id` (`1` or `2`). The charger still follows its configured mode and authentication requirements. | Yes |
| `enphase_ev.stop_charging` | Stop an active EV charging session. | None. | Target the Charging switch, an existing charger entity, or the charger device. Use this for manual stop buttons, automations, or emergency stop flows. | Yes |
| `enphase_ev.trigger_message` | Ask a charger to send an OCPP message and return the cloud response. | `requested_message`. | Target a charger and choose one of `BootNotification`, `DiagnosticsStatusNotification`, `FirmwareStatusNotification`, `Heartbeat`, `MeterValues`, or `StatusNotification`. Diagnostic/firmware/boot requests may require `confirm_advanced: true`. | Yes |
| `enphase_ev.clear_reauth_issue` | Clear auth-related Home Assistant repair issues after credentials or cloud access have recovered. | None. | Target an Enphase site/device or provide `site_id`. Use only after the underlying auth problem is resolved; it clears repair notifications such as `reauth_required` and `auth_blocked`. | No |
| `enphase_ev.try_reauth_now` | Retry reauthentication immediately using stored credentials. | None. | Target an Enphase site/device or provide `site_id`. This only works when the password was stored and should not be looped aggressively while Enphase is blocking authentication. | Yes |
| `enphase_ev.clear_hems_auth_backoff` | Clear the optional HEMS authentication cooldown after HEMS access has recovered. | None. | Target an Enphase site/device or provide `site_id`. Use for HEMS-only backoff recovery; it does not replace normal Enlighten reauthentication. | Yes |
| `enphase_ev.start_live_stream` | Temporarily request faster cloud status updates. | None. | Target any Enphase entity/device for the site or provide `site_id`. Useful before dashboards or automations need short-lived faster charger status updates. | Yes |
| `enphase_ev.stop_live_stream` | Stop the live-stream fast-update request. | None. | Target any Enphase entity/device for the site or provide `site_id`. Use when a manual live-stream request is no longer needed. | Yes |
| `enphase_ev.sync_schedules` | Refresh EV charger schedules and scheduler editor state from Enphase. | None. | Optionally pass one or more charger `device_id` values for a targeted sync. Use after editing schedules in Enphase or when the on-device editor looks stale. | No |
| `enphase_ev.browse_grid_profiles` | Browse/search installer-only Activation grid profiles for the site's country. Returns response data. | None. | Optionally set `region_code`, `query`, and `commonly_used`. Target a site device or provide `site_id`/`config_entry_id`. Requires confirmed installer access. | No |
| `enphase_ev.refresh_grid_profiles` | Force-refresh Activation reference, site, and selected-region profile data. Returns response data. | None. | Optionally set `region_code` and `commonly_used`. Use after Enphase-side profile/catalog changes, not as a frequent poll. | No |
| `enphase_ev.set_grid_profile` | Apply an installer-only cloud Activation grid profile. | `profile_id`, `confirm`. | Pass the exact `agf:` profile ID returned by Browse, set `confirm: true`, and optionally specify `region_code` or `gateway_serial`. See [Grid Profile Control](Grid-Profile-Control). | Yes |
| `enphase_ev.set_export_limit` | Set installer export limiting, including zero export. | `limit_watts` (0–100,000 whole watts). | Optional positive `slew_rate`; feature must be enabled. See [Export Limit](Export-Limit). | Yes |
| `enphase_ev.disable_export_limit` | Remove the configured installer export limit. | None. | Optional positive `slew_rate`; same feature/installer gates. | Yes |
| `enphase_ev.refresh_export_limit` | Fetch current Export Limit settings. | None. | Select one loaded site; feature and Enphase access checks remain. | Yes |
| `enphase_ev.update_tariff` | Update IQ Gateway tariff rate entities, billing-cycle details, or tariff structures. | Depends on update type. | See [Update tariff action](Using-the-Integration#update-tariff-action) below. Tariff entities are documented on [IQ Gateway](IQ-Gateway#tariff-entities). | Yes |
| `enphase_ev.update_cfg_schedule` | Update the existing Charge From Grid schedule in one cloud write. | At least one of `start_time`, `end_time`, or `limit`. | Target the battery/site or provide `site_id`. Omitted values are preserved from the current CFG schedule. This is the simplest automation path when you only need to adjust the existing CFG window or charge limit. | Yes |
| `enphase_ev.force_refresh` | Refresh battery schedule data immediately. | None. | Target the battery/site or provide `site_id`/`config_entry_id`. This refreshes battery schedule inventory only; it does not change schedules. | No |
| `enphase_ev.add_schedule` | Create a battery schedule for CFG, DTG, or RBD. | `schedule_type`, `start_time`, `end_time`, `limit`, `days`. | Use `schedule_type: cfg`, `dtg`, or `rbd`. `days` uses Monday=`1` through Sunday=`7`. Target the battery/site or provide `site_id`/`config_entry_id`. | Yes |
| `enphase_ev.update_schedule` | Update a battery schedule by Enphase schedule ID. | `schedule_id`, `schedule_type`, `start_time`, `end_time`, `limit`, `days`, `confirm`. | Use schedule IDs from the battery schedule summary sensors. Set `confirm: true` to apply the update. Target the battery/site or provide `site_id`/`config_entry_id`. | Yes |
| `enphase_ev.delete_schedule` | Delete one or more battery schedules by Enphase schedule ID. | `confirm` plus `schedule_id` or `schedule_ids`. | Use `schedule_id` for one schedule or `schedule_ids` for multiple IDs. Set `confirm: true`; blank or unconfirmed deletes are rejected. | Yes |
| `enphase_ev.validate_schedule` | Check whether battery schedule editing is available for a schedule family. | `schedule_type`. | Use before creating automation-heavy schedule workflows. Returns whether the selected family (`cfg`, `dtg`, or `rbd`) is currently writable for the site/account. | No |
| `enphase_ev.request_grid_toggle_otp` | Refresh eligibility and request the one-time code needed for a Grid Mode change. | `config_entry_id`. | Admin-only. Select the exact loaded Enphase config entry. Device/entity targets and `site_id` are not accepted. | Yes |
| `enphase_ev.set_grid_mode` | Revalidate eligibility and change Grid Mode after receiving the OTP. | `config_entry_id`, `mode`, `otp`. | Admin-only. Use `mode: on_grid` or `off_grid` with the four-digit OTP. Cloud acceptance is not proof that the physical relay has finished moving. | Yes |

#### Action permissions

Since v4.2.4, actions marked **Yes** above require a Home Assistant administrator when called with a user context. A dashboard or manually run script can inherit its caller's context; a non-admin call can therefore fail even when the Enphase account has owner/installer access. Home Assistant administrator status and Enphase account permissions are separate requirements. Actions marked **No** retain their normal target, feature, and Enphase permission checks.

#### Selecting action targets

In v4.3.0, charging, battery schedule, Grid Profile, refresh, and authentication actions accept the entity targets offered by the action editor, along with supported device, area, floor, and label selectors. Charging resolves an entity to its owning charger; site actions resolve it to the owning Enphase site. Charging ignores unrelated devices included indirectly through areas, floors, or labels, while an explicitly selected invalid device is rejected. A single-site action rejects targets spanning multiple Enphase sites.

In YAML, `target.device_id` is the **Home Assistant device-registry ID**, not the numeric Enphase site ID. Use `data.site_id` for the Enphase identifier, or `data.config_entry_id` where the action offers it. Select targets in the action editor to avoid confusing these identifiers. Actions remain registered during unload/setup retries, but executing them requires a loaded target entry.

```yaml
action: enphase_ev.validate_schedule
target:
  entity_id: switch.my_discharge_to_grid_schedule
data:
  schedule_type: dtg
```

Replace the example entity with your own battery schedule switch.

#### Live-stream actions

`enphase_ev.start_live_stream` and `enphase_ev.stop_live_stream` are administrator-only, site-scoped actions for **IQ EV Charger live updates**. An Enphase entity, device, area, floor, or label selects the owning site; it does not restrict updates to that entity. Explicit `site_id` or `config_entry_id` selection is also supported. Select one site only.

<a href="images/start-live-stream-action.png" target="_blank" rel="noopener"><img src="images/start-live-stream-action.png" alt="Start Live Stream action with an IQ EV Charger Power entity selected and Advanced options expanded" width="720"></a>

When an entity target identifies the site, leave the optional **Site ID** field unchecked and empty, as shown above.

```yaml
action: enphase_ev.start_live_stream
data:
  site_id: "1234567"
```

Replace `1234567` with your numeric Enphase site ID. Use `enphase_ev.stop_live_stream` with the same selection to stop the request.

#### Grid Mode actions

Prefer the guided **Configure -> Advanced -> Grid Mode** flow for manual operation. It presents the current/target mode, Enphase guard failures, explicit safety confirmation, OTP entry, and accepted-result screen.

The advanced actions are intended for the bundled blueprints or carefully controlled scripts and automations. Both resolve one loaded integration instance only from `config_entry_id`; the former target, entity, device, and `site_id` routing is intentionally rejected. See [Grid Control OTP Workflow](Grid-Control-OTP#advanced-actions) for examples and safety semantics.

#### Grid Profile actions

All three actions require **Enable Installer Grid Profile Controls** under **Options -> Features -> Advanced Features** and confirmed installer-level Activation access. Applying a profile also requires a Home Assistant administrator. A Grid Profile sensor with `support_state: read_only_available` does not grant action access. Prefer a site device/entity target; `site_id` and `config_entry_id` are advanced alternatives.

##### Browse Grid Profiles

`enphase_ev.browse_grid_profiles` returns regions and profiles for the site country. Optional inputs are `region_code`, search `query`, and `commonly_used` (default `true`). Search matches region and profile information within the site's country-scoped catalog.

##### Refresh Grid Profiles

`enphase_ev.refresh_grid_profiles` bypasses cached reference/profile data and reloads Activation. Optional inputs are `region_code` and `commonly_used` (default `true`). Use it after an Enphase-side catalog change or after the profile-apply processing window, not as a frequent poll.

##### Set Grid Profile

`enphase_ev.set_grid_profile` requires an exact `profile_id`, including its `agf:` prefix, plus `confirm: true`. Optional inputs are `region_code` for validation and `gateway_serial` for multi-Gateway Activation records. An unconfirmed request or a profile outside the site's valid country/region catalog is rejected. See [Grid Profile Control](Grid-Profile-Control) before applying a profile.

#### Update tariff action

This action requires a Home Assistant administrator.

Open Home Assistant at **Developer Tools -> Actions** and choose **Enphase Energy: Update Tariff**. Tariff entities are documented on [IQ Gateway](IQ-Gateway#tariff-entities).

The editable tariff number entities are controlled by **Options -> Features -> Device Features -> Enable Pricing Edits** (default on). Turning it off hides/removes editable import/export number entities and blocks direct writes through them. Read-only current prices, billing-cycle data, and next-billing-date data remain, and this advanced action remains available for deliberate billing, rate, or tariff-structure updates.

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

## Control confirmation

In v5, confirmed control values remain visible while requests are processed. Use the owning device’s diagnostic **Update Status** to inspect pending/unconfirmed/failed progress and requested/confirmed attributes. The central b5 sensor and the profile cancellation button are removed in b6. See [Control Updates](Control-Updates) for ownership and the overdue profile Repair.

## Energy dashboard

Site energy flow sensors live on the **Enphase Cloud** device and are enabled by default.

In Settings -> Dashboards -> Energy, map:

- Grid Consumption -> Site Grid Import
- Return to Grid -> Site Grid Export
- Solar Production -> Site Solar Production
- Battery Charge / Discharge -> Site Battery Charge and Site Battery Discharge

Site Consumption is available for total usage dashboards but is optional for Energy.

From v4.2.0, **Site Grid Export** includes solar-to-grid, battery-to-grid, and generator-to-grid energy when Enphase supplies those channels. The upgrade preserves existing total-increasing statistics continuity when moving from the former solar-only composition.

For live dashboard cards, graphs, or automation conditions, the cloud device can also expose:

- `Consumption Power` (production + signed grid + signed battery power, with consumption bucket fallback)
- `Production Power`
- `Grid Power`
- `Battery Power`

**Consumption Power** calculates immediately from valid published power inputs in v5, with consecutive consumption-energy samples as a fallback. Use it for power cards and conditions; retain cumulative **Site Consumption** and the energy totals above for energy statistics. See [the sensor details](Enphase-Cloud#consumption-power) for startup and freshness behavior.

`Grid Power` is signed: positive means grid import and negative means grid export. `Battery Power` is also signed: positive means battery discharge and negative means battery charge.

These live power sensors are informational and are not used for Energy Dashboard totals.
The derived grid/battery power sensors stay unavailable until the first real lifetime-energy interval arrives after startup or restore, which avoids showing lifetime totals as instantaneous watts or impossible startup spikes. `Production Power` also keeps the last good live sample if the upstream live-power payload is temporarily malformed.

Additional lifetime-energy sensors can appear when supported by your site payloads:

- `Site EVSE Charging`
- `Site Heat Pump Consumption`
- `Site Water Heater Consumption`

Optional Heat Pump and Water Heater lifetime entities are only created when those channels are present in the current lifetime-energy/HEMS payloads; unsupported channels are skipped and stale entities are removed.

<a href="images/enphase-cloud-sensors-v5.png" target="_blank" rel="noopener"><img src="images/enphase-cloud-sensors-v5.png" alt="Enphase Cloud Sensors card with Battery Power, Grid Power, Consumption Power, Production Power and cumulative site energy totals. Used for Energy dashboard/migration examples too." width="420"></a>

## Related pages

- [Getting Started](Getting-Started)
- [Troubleshooting and Support](Troubleshooting-and-Support)
- [Automation Examples](Automation-Examples)
