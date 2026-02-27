# Battery and Grid Controls

This page covers battery/profile/grid controls.

## Scope and availability

These entities appear only when the site reports compatible battery/system-controller capabilities.

- Battery control entities attach to the **Battery** device.
- Storm/system-profile state sensors are attached to **IQ Gateway**.
- Grid-control entities attach to **System Controller** (fallback: **Gateway**).
- Controls stay hidden when Enphase reports the capability as unavailable.
- While a write is pending, `system_profile_status` shows `Updating...` and charger `storm_guard` shows `Updating`.
- `system_profile_status` attributes include `pending_requires_exact_settings` for pending-state diagnostics.

## Battery entities and controls

| Name | Type | Typical entity ID | Notes |
| --- | --- | --- | --- |
| System Profile | Select | `select.enphase_site_<site_id>_system_profile` | Select active battery profile (when profile options are exposed). |
| Battery Reserve | Number | `number.enphase_site_<site_id>_battery_reserve` | Editable reserve percentage (profile-dependent limits). |
| Cancel Pending Profile Change | Button | `button.enphase_site_<site_id>_cancel_pending_profile_change` | Cancels pending profile update request. |
| Storm Alert Opt Out | Button | `button.enphase_site_<site_id>_storm_alert_opt_out` | IQ Gateway action that opts out all currently active storm alerts. |
| Charge Battery From Grid | Switch | `switch.enphase_site_<site_id>_charge_battery_from_grid` | Enables/disables charge-from-grid behavior. |
| Charge From Grid Schedule | Switch | `switch.enphase_site_<site_id>_charge_from_grid_schedule` | Enables/disables charge-from-grid window. |
| Charge From Grid Start Time | Time | `time.enphase_site_<site_id>_charge_from_grid_start_time` | Start time for charge-from-grid schedule. |
| Charge From Grid End Time | Time | `time.enphase_site_<site_id>_charge_from_grid_end_time` | End time for charge-from-grid schedule. |
| Battery Shutdown Level | Number | `number.enphase_site_<site_id>_battery_shutdown_level` | Very-low SoC shutdown threshold. |
| Use Battery After Peak Hours | Switch | `switch.enphase_site_<site_id>_use_battery_after_peak_hours` | Cost-savings profile option (when available). |
| Battery Mode | Sensor | `sensor.enphase_site_<site_id>_battery_mode` | Current battery grid mode + related control attributes. |
| System Profile Status | Sensor | `sensor.enphase_site_<site_id>_system_profile_status` | Effective/selected/pending profile state; shows `Updating...` while pending and exposes pending debug attributes. |
| Battery Overall Charge | Sensor | `sensor.enphase_site_<site_id>_battery_overall_charge` | Aggregate battery SoC. |
| Battery Overall Status | Sensor | `sensor.enphase_site_<site_id>_battery_overall_status` | Aggregate battery status summary. |
| Battery Available Energy | Sensor | `sensor.enphase_site_<site_id>_battery_available_energy` | Site battery available energy (kWh). |
| Battery Available Power | Sensor | `sensor.enphase_site_<site_id>_battery_available_power` | Site battery available power (kW). |
| Battery Active Microinverters | Sensor | `sensor.enphase_site_<site_id>_battery_active_microinverters` | Active microinverter count from battery telemetry context. |
| Battery Last Reported | Sensor | `sensor.enphase_site_<site_id>_battery_last_reported` | Last battery telemetry report timestamp. |
| Per-battery telemetry | Sensors | `sensor.<battery_serial>_status` and related | Per-battery charge/status/health/cycle sensors. |
| Backup History | Calendar | `calendar.enphase_site_<site_id>_backup_history` | Historical backup/outage intervals. |

![Battery controls on Battery device](images/battery-controls-device-overview.png)
![Backup History calendar events](images/battery-backup-history-calendar.png)

## Grid control (OTP workflow)

Grid control uses a strict two-step flow:

1. Request OTP.
2. Run a script with `mode` + `otp`.

### Entities and services

| Name | Type | Typical entity/service ID | Notes |
| --- | --- | --- | --- |
| Grid Mode | Sensor | `sensor.enphase_site_<site_id>_grid_mode` | Reports `on_grid`, `off_grid`, or `unknown`; includes support/eligibility attributes. |
| Grid Control Status | Sensor | `sensor.enphase_site_<site_id>_grid_control_status` | Reports `ready`, `blocked`, or `pending` with guard flags. |
| Request Grid Toggle OTP | Button | `button.enphase_site_<site_id>_request_grid_toggle_otp` | Requests OTP delivery (email/SMS). |
| Request Grid Toggle OTP | Service | `enphase_ev.request_grid_toggle_otp` | Service alternative to button. |
| Set Grid Mode | Service | `enphase_ev.set_grid_mode` | Requires `mode` (`on_grid`/`off_grid`) and 4-digit OTP. |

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
