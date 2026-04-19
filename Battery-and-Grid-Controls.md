# Battery and Grid Controls

This page covers battery/profile/grid controls.

## Scope and availability

These entities appear only when the site reports compatible battery/system-controller capabilities.

- Battery control entities attach to the **Battery** device.
- Storm/system-profile state sensors are attached to **IQ Gateway**.
- Grid-control entities attach to **System Controller** (fallback: **Gateway**).
- Integration options expose **Enable Battery Scheduler** separately from **Enable EV Charger Scheduler**.
- Write controls stay hidden when Enphase reports the capability as unavailable or the account does not have confirmed owner/installer write access.
- Battery reserve and charge-from-grid availability prefer Enphase `cfgControl` visibility flags when those are present, which improves support on some EMEA sites.
- The `Charge From Grid Schedule` switch only appears when Enphase exposes the writable force-schedule toggle.
- `Battery CFG Schedule Status` reports whether the charge-from-grid schedule is absent (`None`), waiting on Envoy sync (`Pending`), or active (`Active`).
- While `Battery CFG Schedule Status` is `Pending`, CFG schedule updates are blocked to avoid conflicting writes while Enphase is still syncing the previous change.
- The `Update CFG Schedule` service updates start time, end time, and/or limit in one atomic request, avoiding multiple pending-sync cycles.
- While a write is pending, `system_profile_status` shows `Updating...` and charger `storm_guard` shows `Updating`.
- `system_profile_status` attributes include `pending_requires_exact_settings` for pending-state diagnostics.
- CFG/DTG/RBD schedule-family switches expose the current start time, end time, limit, and pending/status metadata as switch attributes. The older standalone battery schedule time/limit entities are no longer part of the active surface.

## Entity map by device

Detailed state/option definitions now live on device pages:

- **IQ Battery**: [IQ Battery Device](IQ-Battery)
  - Reserve, charge-from-grid controls/schedule, CFG/DTG/RBD schedule switches with detailed attributes, battery schedule editor entities, battery schedule summary sensors, shutdown level, battery mode/status/telemetry, backup-history calendar.
- **IQ Gateway**: [IQ Gateway Device](IQ-Gateway)
  - System Profile select, Cancel Pending Profile Change, Storm Alert Opt Out, System Profile Status.
- **IQ System Controller**: [IQ System Controller Device](IQ-System-Controller)
  - Grid Mode, Grid Control Status, Request Grid Toggle OTP button/service, `enphase_ev.set_grid_mode`.

Use this page for workflow/setup examples and use the device pages for exact entity meanings.

![Battery controls on Battery device](images/battery-controls-device-overview.png)
![Backup History calendar events](images/battery-backup-history-calendar.png)

## Battery scheduler support

Battery schedule editing is optional and independent from EV charger schedule sync.

Enable it from integration options:

1. Open integration options for **Enphase Energy**.
2. Enable **Battery Scheduler**.
3. Save and wait for the next refresh.

When enabled on supported battery sites, the **IQ Battery** device exposes:

- `Battery Schedule Summary` plus `Battery CFG Schedules`, `Battery DTG Schedules`, and `Battery RBD Schedules` diagnostic sensors with schedule IDs and full schedule objects in attributes.
- A shared editor surface using `Battery Schedule`, `Battery Schedule Type`, `Battery Schedule Start Time`, `Battery Schedule End Time`, `Battery Schedule Limit`, weekday switches, and `Battery Schedule Save` / `Battery Schedule Delete`.
- `Battery Schedule Refresh` for an immediate battery schedule refresh.

The shared editor uses a single form with a `New schedule` option instead of separate create/edit entity sets.

![Battery schedule editor](images/battery-schedule-editor.png)
![Battery schedule summary sensors](images/battery-schedule-summary-sensors.png)

For service-based automations:

| Action | Description | Fields |
| --- | --- | --- |
| `enphase_ev.force_refresh` | Refresh battery schedule data from the Enphase cloud immediately. | `site_id` or `config_entry_id` optional. |
| `enphase_ev.add_schedule` | Create a battery schedule for `cfg`, `dtg`, or `rbd`. | `schedule_type`, `start_time`, `end_time`, `limit`, `days` required. |
| `enphase_ev.update_schedule` | Update a battery schedule by schedule ID. | `schedule_id`, `schedule_type`, `start_time`, `end_time`, `limit`, `days`, `confirm` required. |
| `enphase_ev.delete_schedule` | Delete one or more battery schedules. | `confirm` required plus `schedule_id` or `schedule_ids`. |
| `enphase_ev.validate_schedule` | Check whether schedule editing is available for a battery schedule family. | `schedule_type` required. |

Notes:

- `schedule_type` values are `cfg`, `dtg`, and `rbd`.
- `days` uses weekday numbers with Monday=`1` through Sunday=`7`.
- These services require the same confirmed owner/installer battery write access as other battery write helpers.
- `Battery Schedule Refresh` and `enphase_ev.force_refresh` refresh battery schedule data only; they do not modify schedules.

## Charge-from-grid schedule updates

Use `enphase_ev.update_cfg_schedule` when you want to change the charge-from-grid window and charge limit together in one write.

Example service call:

```yaml
service: enphase_ev.update_cfg_schedule
target:
  device_id: <your_battery_device_id>
data:
  start_time: "02:00:00"
  end_time: "08:00:00"
  limit: 90
```

Notes:

- You can provide any combination of `start_time`, `end_time`, and `limit`; omitted values are preserved from the current schedule.
- This service is preferred over separate start/end/limit updates when you want one atomic cloud update.
- This is the simplest path for an existing CFG schedule when you do not need the full battery schedule editor or schedule ID based CRUD services.
- Use the shared battery schedule editor when you want to create a new CFG/DTG/RBD slot or edit a non-CFG battery schedule by schedule ID.
- If the current CFG schedule is still `Pending`, wait for it to return to `Active` before sending another schedule update.

## Grid control (OTP workflow)

Grid control uses a strict two-step flow:

1. Request OTP.
2. Run a script with `mode` + `otp`.

### Entities and services

For full entity state definitions and guard meanings, see [IQ System Controller Device](IQ-System-Controller).

### Setup

1. Add the **Request Grid Toggle OTP** button entity to a dashboard.
2. Import blueprint `blueprints/script/enphase_ev/grid_mode_otp.yaml`.
3. Create one script from that blueprint.
4. Add a dashboard button that opens `more-info` for the script entity.

### Runtime flow

1. Tap **Request OTP**.
2. Receive OTP by email/SMS.
3. Tap the script button, choose `on_grid` or `off_grid`, enter OTP, then tap **Run**.

Replace example entity IDs below with your actual Home Assistant entity IDs.

### Example cards

Request OTP button:

```yaml
type: button
entity: button.<your_request_otp_entity>
name: Request OTP
tap_action:
  action: perform-action
  perform_action: button.press
  target:
    entity_id: button.<your_request_otp_entity>
```

Grid mode script launcher:

```yaml
type: button
entity: script.<your_grid_mode_script>
name: Grid Control
tap_action:
  action: more-info
```

Example service call:

```yaml
service: enphase_ev.set_grid_mode
data:
  mode: off_grid
  otp: "1234"
```

Blocked toggles usually map to `blocked_reasons` attributes like `active_download`, `grid_outage_check`, or `sunlight_backup_system_check`.

![Grid Control Status sensor attributes](images/grid-control-status-sensor.png)
![Request Grid Toggle OTP button](images/request-grid-toggle-otp-button.png)
![Grid mode OTP script run dialog](images/grid-mode-otp-script-dialog.png)

## Related pages

- [Using the Integration](Using-the-Integration)
- [Troubleshooting and Support](Troubleshooting-and-Support)
- [Technical Reference](Technical-Reference)
