<img src="images/banners/energy-manager/iq-battery.png" alt="IQ Battery" width="100%">

The **IQ Battery** device is created when battery category/capability is present.
This page covers controls, sensors, diagnostics, and the backup-history calendar attached to the battery device.

## Contents

- [Where to find it](#where-to-find-it)
- [Scope and availability](#scope-and-availability)
- [Locate controls](#locate-controls)
- [Controls](#controls)
- [Battery scheduler editor controls](#battery-scheduler-editor-controls)
- [Calendar entity](#calendar-entity)
  - [Backup history](#backup-history)
- [Sensors](#sensors)
- [Diagnostic sensors](#diagnostic-sensors)
- [Attributes](#attributes)
- [Recovery and freshness](#recovery-and-freshness)
- [Notes](#notes)
  - [Device placement](#device-placement)
  - [Controls and access](#controls-and-access)
  - [AI Optimisation](#ai-optimisation)
  - [Scheduler behavior](#scheduler-behavior)
  - [Per-battery state](#per-battery-state)
- [Scheduler workflow](#scheduler-workflow)
  - [Scheduler troubleshooting](#scheduler-troubleshooting)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Energy Manager for Enphase -> Devices -> **IQ Battery**.

> **Requires write access:** Battery write controls only appear when Enphase reports confirmed owner or installer battery write access for the site.

## Scope and availability

These entities appear only when the site reports compatible battery or system-controller capabilities.

- Battery control entities attach to the **IQ Battery** device.
- System profile, storm, and grid-control entities attach to the **IQ Gateway** device.
- Integration options expose **Enable Battery Scheduler** separately from **Enable EV Charger Scheduler**.
- Write controls stay hidden when Enphase reports the capability as unavailable or the account does not have confirmed owner/installer write access.
- Battery reserve and charge-from-grid availability prefer Enphase `cfgControl` visibility flags when those are present.
- The `PowerMatch` switch appears only when Enphase returns an unlocked `powerMatchControl` capability with visible Boolean state and the account has confirmed battery write access.
- The `Charge From Grid Schedule` switch only appears when Enphase exposes the writable force-schedule toggle.
- The `Discharge To Grid Schedule` switch can also appear when `dtgControl` supplies an enabled state and start/end window without a separate per-day schedule row.
- `Battery CFG Schedule Status` reports whether the charge-from-grid schedule is absent (`None`), waiting on Envoy sync (`Pending`), or active (`Active`).
- While `Battery CFG Schedule Status` is `Pending`, CFG schedule updates are blocked to avoid conflicting writes while Enphase is still syncing the previous change.
- The `Update CFG Schedule` action updates start time, end time, and/or limit in one request.
- CFG/DTG/RBD schedule-family switches expose the current start time, end time, limit, and pending/status metadata as switch attributes.

## Locate controls

| Step | Screenshot |
| --- | --- |
| 1. Open the **IQ Battery** device and review **Controls** for battery reserve, charge-from-grid, and schedule toggles. | <a href="images/iq-battery-controls.png" target="_blank" rel="noopener"><img src="images/iq-battery-controls.png" alt="IQ Battery controls" width="360"></a> |
| 2. Review **Sensors** for battery state, available energy, and backup-history state. | — |
| 3. Review **Diagnostic** for Battery Mode, Battery Available Power, Update Status, schedule inventory, and per-battery diagnostics. | — |

Use [IQ Gateway Device](IQ-Gateway) for system profile, storm, and grid-control entities.

## Controls

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Battery Reserve | `Number` | Confirmed cloud-configured battery reserve in percent. Uses dynamic site capability limits and is fixed at `100%` when `Full Backup` is active. | <code>number.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>reserve</code> | `reserve_source`<br>`pending`<br>`backend_pending`<br>`requested_reserve_percentage`<br>`control_update_status` |
| Charge Battery From Grid | `Switch` | Enables or disables grid charging when the active mode allows it. | <code>switch.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>charge_<wbr>battery_<wbr>from_<wbr>grid</code> | <code>write_pending</code><br><code>write_age_seconds</code> |
| PowerMatch | `Switch` | Enables or disables Enphase PowerMatch on supported sites. Availability is capability- and permission-gated; v4.2.1 sends the dedicated first-party PowerMatch payload and confirms the result from fresh battery settings. | <code>switch.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>power_<wbr>match</code> | <code>write_pending</code><br><code>write_age_seconds</code> |
| Charge From Grid Schedule | `Switch` | Turns the charge-from-grid schedule window on or off when Enphase exposes a writable force-schedule toggle. | <code>switch.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>charge_<wbr>from_<wbr>grid_<wbr>schedule</code> | <code>write_pending</code><br><code>start_time</code><br><code>end_time</code><br><code>schedule_status</code><br><code>schedule_limit</code> |
| Discharge To Grid Schedule | `Switch` | Enables or disables the discharge-to-grid schedule window when supported. | <code>switch.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>discharge_<wbr>to_<wbr>grid_<wbr>schedule</code> | <code>write_pending</code><br><code>start_time</code><br><code>end_time</code><br><code>schedule_status</code><br><code>schedule_limit</code> |
| Restrict Battery Discharge Schedule | `Switch` | Enables or disables the restrict-battery-discharge schedule window when supported. | <code>switch.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>restrict_<wbr>battery_<wbr>discharge_<wbr>schedule</code> | <code>write_pending</code><br><code>start_time</code><br><code>end_time</code><br><code>schedule_status</code><br><code>schedule_limit</code> |
| Battery Shutdown Level | `Number` | Very-low state-of-charge shutdown threshold reported by Enphase site settings. | <code>number.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>shutdown_<wbr>level</code> | - |
| Use Battery After Peak Hours | `Switch` | Savings sub-mode helper that prioritizes battery use after peak hours when the current profile supports it. | <code>switch.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>use_<wbr>battery_<wbr>after_<wbr>peak_<wbr>hours</code> | - |

## Battery scheduler editor controls

These entities appear when **Battery Scheduler** is enabled and the site exposes compatible Enphase battery schedule APIs.

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Battery Schedule | `Select` | Picks an existing battery schedule or switches the editor into `New schedule` mode. | <code>select.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>schedule</code> | - |
| Battery Schedule Type | `Select` | Chooses the schedule family for the shared editor: charge from grid (`cfg`), discharge to grid (`dtg`), or restrict battery discharge (`rbd`). | <code>select.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>schedule_<wbr>type</code> | - |
| Battery Schedule Start Time | `Time` | Start boundary for the selected or new schedule in local `HH:MM` time. | <code>time.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>schedule_<wbr>start_<wbr>time</code> | - |
| Battery Schedule End Time | `Time` | End boundary for the selected or new schedule in local `HH:MM` time. | <code>time.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>schedule_<wbr>end_<wbr>time</code> | - |
| Battery Schedule Limit | `Number` | Charge or discharge limit stored on the selected or new schedule. Uses integer percent values from `5..100`. | <code>number.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>schedule_<wbr>limit</code> | - |
| Battery Schedule Weekdays | `Switch` | Weekday flags for the shared editor. Turn a day on to include it in the schedule. | <code>switch.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>schedule_<wbr>monday</code> through <code>switch.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>schedule_<wbr>sunday</code> | - |
| Battery Schedule Refresh | `Button` | Reloads battery schedules and refreshes schedule summary sensors from Enphase. | <code>button.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>schedule_<wbr>refresh</code> | - |
| Battery Schedule Save | `Button` | Creates or updates the currently selected battery schedule. | <code>button.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>schedule_<wbr>save</code> | - |
| Battery Schedule Delete | `Button` | Removes the selected schedule and is unavailable in create mode. | <code>button.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>schedule_<wbr>delete</code> | - |

## Calendar entity

- `calendar.enphase_site_<site_id>_backup_history`: `Calendar`. Historical backup and outage intervals exposed as timezone-aware events from Enphase backup-history data.

### Backup history

Backup-history calendar events are exposed when Enphase returns backup or outage history for the site.

| Step | Screenshot |
| --- | --- |
| 1. Open the **IQ Battery** device and select the **Backup History** calendar entity. | <a href="images/battery-backup-history-calendar.png" target="_blank" rel="noopener"><img src="images/battery-backup-history-calendar.png" alt="Backup History calendar events" width="420"></a> |

Notes:

- Backup-history events are timezone-aware.
- Missing backup-history events usually means Enphase has not returned backup/outage history for the selected site.

## Sensors

The [Energy Dashboard guide](Energy-Dashboard#show-where-battery-energy-goes) maps the four **Battery Energy** sensors (From Grid, From Solar, To Home and To Grid) and the matching **Grid to Battery**, **Solar to Battery**, **Battery to Home** and **Battery to Grid Power** sensors. Energy is enabled by default. Enable power separately under **Features → Device Features**. Both depend on verified daily cloud reports.

A fresh [Live Power](Live-Power) or scheduled MQTT frame can supply **Battery Overall Charge**. When available, **Battery Mode** exposes the gateway operating mode in `gateway_battery_mode` until that reading expires. The configured System Profile can differ.

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Battery Overall Charge | `Sensor` | Aggregate site battery state of charge rounded down to a whole percentage (20.5% becomes 20%). | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>overall_<wbr>charge</code> | - |
| Battery Overall Status | `Sensor` | Worst normalized health or severity state across included batteries: `normal`, `warning`, `error`, or `unknown`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>overall_<wbr>status</code> | <code>worst_storage_key</code><br><code>worst_status</code><br><code>per_battery_status</code><br><code>battery_order</code> |
| Battery Available Energy | `Sensor` | Reported site battery available energy in `kWh`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>available_<wbr>energy</code> | <code>sampled_at_utc</code> |
| Battery Last Reported | `Timestamp sensor` | Most recent telemetry report time across battery members. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>last_<wbr>reported</code> | <code>latest_reported_device</code><br><code>without_last_report_count</code><br><code>total_batteries</code> |
| Charge Level | `Sensor` | Per-battery state of charge for an individual storage member. High-cardinality device metadata was removed in v4. | <code>sensor.<wbr>&lt;battery_<wbr>serial&gt;_<wbr>charge_<wbr>level</code> | <code>serial_number</code><br><code>status</code><br><code>sampled_at_utc</code> |

## Diagnostic sensors

Battery Mode and Battery Available Power are in **Diagnostic**. The battery-system **Update Status** tracks reserve, settings, and schedule requests; System Profile progress belongs to the IQ Gateway.

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Battery Mode | `Sensor` | Human-readable battery grid mode, usually `Import and Export`, `Import Only`, or `Export Only`, with backend-specific labels passed through when needed. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>mode</code> | <code>mode_raw</code><br><code>charge_from_grid_allowed</code><br><code>discharge_to_grid_allowed</code><br><code>shutdown_level</code> |
| Battery Available Power | `Sensor` | Reported site battery available power in `kW`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>available_<wbr>power</code> | <code>sampled_at_utc</code> |
| Update Status | `Diagnostic sensor` | Battery-system control progress: idle, pending, unconfirmed, or failed. See [Control Updates](Control-Updates). | Select the actual entity ID in Home Assistant. | `updates` |
| Battery CFG Schedule Status | `Sensor` | Charge-from-grid schedule sync state: `None`, `Pending`, or `Active`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>cfg_<wbr>schedule_<wbr>status</code> | - |
| Battery Schedule Summary | `Sensor` | Combined battery schedule inventory summary with schedule IDs and normalized schedule objects in attributes. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>schedule_<wbr>summary</code> | <code>schedule_count</code><br><code>schedule_ids</code><br><code>schedules</code> |
| Battery CFG Schedules | `Sensor` | Inventory summary for charge-from-grid schedules discovered from the Enphase battery schedule payload. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>cfg_<wbr>schedules</code> | <code>schedule_type</code><br><code>schedule_count</code><br><code>schedule_ids</code><br><code>schedules</code> |
| Battery DTG Schedules | `Sensor` | Inventory summary for discharge-to-grid schedules discovered from the Enphase battery schedule payload. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>dtg_<wbr>schedules</code> | <code>schedule_type</code><br><code>schedule_count</code><br><code>schedule_ids</code><br><code>schedules</code> |
| Battery RBD Schedules | `Sensor` | Inventory summary for restrict-battery-discharge schedules discovered from the Enphase battery schedule payload. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>rbd_<wbr>schedules</code> | <code>schedule_type</code><br><code>schedule_count</code><br><code>schedule_ids</code><br><code>schedules</code> |
| Status | `Sensor` | Per-battery runtime state derived from the raw `led_status` code: `Charging`, `Discharging`, `Idle`, `Error`, or `Unknown`. Raw value `7` maps to `Error`. | <code>sensor.<wbr>&lt;battery_<wbr>serial&gt;_<wbr>status</code> | <code>state</code> |
| Health | `Sensor` | Per-battery health or state-of-health value when reported. | <code>sensor.<wbr>&lt;battery_<wbr>serial&gt;_<wbr>health</code> | - |
| Cycle Count | `Sensor` | Reported cycle count for the battery member. | <code>sensor.<wbr>&lt;battery_<wbr>serial&gt;_<wbr>cycle_<wbr>count</code> | - |
| Last Reported | `Timestamp sensor` | Last telemetry report time for the battery member. | <code>sensor.<wbr>&lt;battery_<wbr>serial&gt;_<wbr>last_<wbr>reported</code> | - |

## Attributes

| Attribute(s) | Applies to | Description |
| --- | --- | --- |
| `write_pending`, `write_age_seconds` | Battery write controls | Indicates whether a battery settings write is still being reconciled by Enphase. |
| `start_time`, `end_time`, `schedule_status`, `schedule_pending`, `schedule_enabled`, `schedule_limit` | Schedule-family switches | Current CFG/DTG/RBD schedule window, sync state, and limit metadata. |
| `mode_raw`, `charge_from_grid_allowed`, `discharge_to_grid_allowed`, `shutdown_level` | Battery Mode | Raw backend mode and battery capability details. |
| `worst_storage_key`, `worst_status`, `per_battery_status`, `battery_order` | Battery Overall Status | Aggregate status context across included battery members. |
| `sampled_at_utc` | Battery Available Energy, Battery Available Power | Battery status sample time. |
| `latest_reported_device`, `without_last_report_count`, `total_batteries` | Battery Last Reported | Reporting summary for the battery fleet. |
| `schedule_count`, `schedule_ids`, `schedules` | Battery schedule inventory sensors | Schedule inventory returned by Enphase, normalized into attributes. |
| `state` | Per-battery Status | Raw numeric LED/runtime state behind the friendly status. |
| `serial_number`, `status`, `sampled_at_utc` | Per-battery Charge Level | Compact identity and operational sample status. Detailed device payloads remain in integration diagnostics, and these attributes are excluded from Recorder history. The charge sensor intentionally excludes raw `led_status`; use the Status sensor for that state. |

## Recovery and freshness

Battery settings and related sensors keep confirmed values while a write is pending. Use [Control Updates](Control-Updates) to inspect requested and confirmed values. Profile/reserve responses started before a newer accepted write cannot confirm that request or replace newer readback.

Battery Reserve reports `reserve_source: battery_config`. Its numeric value is cloud configuration readback, which does not independently verify the reserve enforced by the gateway.

| Attribute | Meaning |
| --- | --- |
| `pending` | Local profile/reserve intent, a submitting/pending/unconfirmed tracked update, or Enphase backend pending state remains outstanding. |
| `backend_pending` | Last observed Enphase profile-update-pending flag; may be unknown when Enphase has not supplied it. It can remain true after local readback matches, until a later cloud read replaces it. |
| `requested_reserve_percentage` | Outstanding locally requested reserve, when present. |
| `control_update_status` | Status of the reserve transaction or the profile transaction holding it; `idle` when neither exists. An idle local tracker can coexist with backend pending state. |

Setting the number to its confirmed displayed value is a no-op. Repeating a different pending target goes through the normal conflict guard; after timeout, retries retain normal write safeguards. A cloud/gateway reserve mismatch remains under investigation; matching cloud readback or an idle tracker does not prove physical application.

After ten minutes without System Profile confirmation, use **Settings -> System -> Repairs -> Energy Manager for Enphase battery profile update pending**. **Check again** refreshes status; **Cancel change** opens a separate confirmation tied to that specific request. Cancellation does not restore a profile already applied.

Instantaneous battery measurements expire after 30 minutes without a successful battery-family update, even when core site polling succeeds. Historical energy totals remain available. Recovery republishes availability even when recovered readings are unchanged.

## Notes

### Device placement

- Battery controls and per-battery entities attach to the **IQ Battery** device.
- `System Profile`, storm, and grid-control entities attach to the **IQ Gateway** device; see [IQ Gateway Device](IQ-Gateway).
- A generic type-inventory sensor is not created for IQ Battery. Use the dedicated battery sensors and per-member battery sensors on this page.

### Controls and access

- Reserve and shutdown ranges are dynamic and come from site capability payloads.
- Battery reserve, shutdown, PowerMatch, charge-from-grid, discharge-to-grid, restrict-discharge, and schedule editor controls require confirmed owner or installer battery write access.
- PowerMatch is not inferred from the separate read-only UI-flags endpoint. If Enphase does not expose an unlocked `powerMatchControl` block in battery settings, the switch is not created.
- `switch.enphase_site_<site_id>_charge_from_grid_schedule` is narrower than the shared editor: it only appears when Enphase exposes the force-schedule toggle itself.
- A DTG control-only site can expose `switch.enphase_site_<site_id>_discharge_to_grid_schedule` and its `start_time`/`end_time` attributes even when the schedule inventory contains no DTG row.

Enphase live **Savings Mode** is recognized as the Savings profile, keeping **Use Battery After Peak Hours** available when supported and allowing matching profile writes to confirm. AI Optimisation remains a separate profile.

### AI Optimisation

- **Minimum battery for EV charging** follows **Battery Reserve**. Authorised users can edit the reserve if Enphase exposes it, even when the discharge schedule is locked.
- Affected charging and discharging switches show their effective state with `read_only: true`. Home Assistant can still display a toggle. The integration rejects edits and schedule actions that would change those settings.
- **Charge Battery From Grid** and **Charge From Grid Schedule** have separate states. The schedule stays unavailable unless Enphase explicitly supports it and reports its state. Check the charging switch to see if grid charging is enabled.

### Scheduler behavior

- Battery schedule editor entities and schedule inventory sensors only appear when **Battery Scheduler** is enabled in integration options.
- The shared battery schedule editor uses one form with a `New schedule` option instead of separate create/edit entity sets.
- Older standalone CFG/DTG/RBD battery time and limit entities are no longer part of the active battery surface.
- Current start/end/limit values are exposed as attributes on the related schedule-family switches; edits go through the shared editor or `enphase_ev.update_cfg_schedule`.
- Deleting the last charge-from-grid schedule also sends the follow-up BatteryConfig disable write that Enphase expects, so the CFG family can leave `Pending` even when no replacement window remains.

### Per-battery state

- `sensor.<battery_serial>_charge_level` no longer exposes raw `led_status`.
- Use `sensor.<battery_serial>_status` for the mapped runtime state and its raw numeric code.
- Battery and microinverter member entities discovered during delayed cloud warmup are refreshed when their capabilities arrive; they no longer retain the initial unavailable snapshot.
- v4 also removes high-cardinality battery device metadata from Charge Level state attributes. Download integration diagnostics when the complete device payload is needed.

## Scheduler workflow

Battery scheduler support is optional and independent from EV charger schedule sync.

| Step | Screenshot |
| --- | --- |
| 1. Open integration options for **Energy Manager for Enphase** and choose **Features**. | <a href="images/options-v5-menu.png" target="_blank" rel="noopener"><img src="images/options-v5-menu.png" alt="Energy Manager for Enphase Options menu with Polling, Devices, Features, Notifications, Authentication, Advanced, and Migrate Envoy history." width="420"></a> |
| 2. Under **Device Features**, enable **Battery Scheduler** and save. | <a href="images/options-v5-features-device.png" target="_blank" rel="noopener"><img src="images/options-v5-features-device.png" alt="Device Features form showing example saved selections; defaults are described in the adjacent table." width="420"></a> |

When enabled on supported battery sites, the **IQ Battery** device gains the shared schedule editor and schedule inventory sensors listed above.

For automations, use `enphase_ev.force_refresh`, `add_schedule`, `update_schedule`, `delete_schedule`, and `validate_schedule`. Weekdays use Monday=`1` through Sunday=`7`.

### Scheduler troubleshooting

- If battery schedule entities do not appear, confirm **Battery Scheduler** is enabled, the site exposes compatible battery schedule APIs, and the account has confirmed owner/installer battery write access.
- `update_cfg_schedule` remains the simpler CFG-only helper when you want to update the existing charge-from-grid window without selecting a schedule ID.
- Battery schedule CRUD supports the Enphase battery schedule families `cfg`, `dtg`, and `rbd`.

<a href="images/iq-battery-sensors-v5.png" target="_blank" rel="noopener"><img src="images/iq-battery-sensors-v5.png" alt="Battery Sensors with member serials redacted and whole-percent Battery Overall Charge." width="420"></a>

<a href="images/iq-battery-diagnostics-v5.png" target="_blank" rel="noopener"><img src="images/iq-battery-diagnostics-v5.png" alt="Battery Diagnostic card with member serials redacted, Battery Mode, Battery Available Power and Update Status. Schedule diagnostics are not shown in this example." width="420"></a>

## Related pages

- [Battery Scheduler](Battery-Scheduler)
- [Charge From Grid Schedule](Charge-From-Grid-Schedule)
- [IQ Gateway Device](IQ-Gateway)
