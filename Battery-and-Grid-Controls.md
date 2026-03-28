# Battery and Grid Controls

This page covers battery/profile/grid controls.

## Scope and availability

These entities appear only when the site reports compatible battery/system-controller capabilities.

- Battery control entities attach to the **Battery** device.
- Storm/system-profile state sensors are attached to **IQ Gateway**.
- Grid-control entities attach to **System Controller** (fallback: **Gateway**).
- Write controls stay hidden when Enphase reports the capability as unavailable or the account does not have confirmed owner/installer write access.
- Battery reserve and charge-from-grid availability prefer Enphase `cfgControl` visibility flags when those are present, which improves support on some EMEA sites.
- The `Charge From Grid Schedule` switch only appears when Enphase exposes the writable force-schedule toggle. Time and limit helpers can still remain editable for an existing schedule on sites where Enphase omits some of that toggle metadata.
- `Battery CFG Schedule Status` reports whether the charge-from-grid schedule is absent (`None`), waiting on Envoy sync (`Pending`), or active (`Active`).
- While `Battery CFG Schedule Status` is `Pending`, direct CFG schedule time/limit writes are blocked to avoid conflicting updates while Enphase is still syncing the previous change.
- The `Update CFG Schedule` service updates start time, end time, and/or limit in one atomic request, avoiding multiple pending-sync cycles.
- While a write is pending, `system_profile_status` shows `Updating...` and charger `storm_guard` shows `Updating`.
- `system_profile_status` attributes include `pending_requires_exact_settings` for pending-state diagnostics.

## Entity map by device

Detailed state/option definitions now live on device pages:

- **IQ Battery**: [IQ Battery Device](IQ-Battery)
  - Reserve, charge-from-grid controls/schedule, CFG schedule status, shutdown level, battery mode/status/telemetry, backup-history calendar.
- **IQ Gateway**: [IQ Gateway Device](IQ-Gateway)
  - System Profile select, Cancel Pending Profile Change, Storm Alert Opt Out, System Profile Status.
- **IQ System Controller**: [IQ System Controller Device](IQ-System-Controller)
  - Grid Mode, Grid Control Status, Request Grid Toggle OTP button/service, `enphase_ev.set_grid_mode`.

Use this page for workflow/setup examples and use the device pages for exact entity meanings.

![Battery controls on Battery device](images/battery-controls-device-overview.png)
![Backup History calendar events](images/battery-backup-history-calendar.png)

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
- This service is preferred over changing the time and limit entities separately when you want one atomic cloud update.
- The service is also the path used by the individual time/limit helpers on sites where Enphase exposes an existing CFG schedule but does not expose a separate writable force-schedule toggle.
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
