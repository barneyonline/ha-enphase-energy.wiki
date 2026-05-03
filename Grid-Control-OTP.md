<img src="images/banners/grid-control-otp.svg" alt="Grid Control OTP Workflow banner" width="100%">

Use this page for the two-step OTP workflow required before guarded grid-mode changes.

Grid control uses a strict two-step flow: request an OTP, then run a script with `mode` + `otp`.

For full entity state definitions and guard meanings, see [IQ Gateway Device](IQ-Gateway).

## Contents

- [Setup](#setup)
- [Runtime flow](#runtime-flow)
- [Example cards](#example-cards)
- [Related pages](#related-pages)

## Setup

| Step | Screenshot |
| --- | --- |
| 1. Add the **Request Grid Toggle OTP** button entity to a dashboard. | <a href="images/request-grid-toggle-otp-button.png" target="_blank" rel="noopener"><img src="images/request-grid-toggle-otp-button.png" alt="Request Grid Toggle OTP button" width="420"></a> |
| 2. Import blueprint `blueprints/script/enphase_ev/grid_mode_otp.yaml`, create one script from that blueprint, then add a dashboard button that opens `more-info` for the script entity. | <a href="images/grid-mode-otp-script-dialog.png" target="_blank" rel="noopener"><img src="images/grid-mode-otp-script-dialog.png" alt="Grid mode OTP script run dialog" width="420"></a> |

## Runtime flow

| Step | Screenshot |
| --- | --- |
| 1. Check `Grid Control Status` before requesting an OTP. | <a href="images/grid-control-status-sensor.png" target="_blank" rel="noopener"><img src="images/grid-control-status-sensor.png" alt="Grid Control Status sensor attributes" width="420"></a> |
| 2. Tap **Request OTP**, then receive OTP by email/SMS. | <a href="images/request-grid-toggle-otp-button.png" target="_blank" rel="noopener"><img src="images/request-grid-toggle-otp-button.png" alt="Request Grid Toggle OTP button" width="420"></a> |
| 3. Tap the script button, choose `on_grid` or `off_grid`, enter OTP, then tap **Run**. | <a href="images/grid-mode-otp-script-dialog.png" target="_blank" rel="noopener"><img src="images/grid-mode-otp-script-dialog.png" alt="Grid mode OTP script run dialog" width="420"></a> |

Replace example entity IDs below with your actual Home Assistant entity IDs.

## Example cards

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

Example action call:

```yaml
service: enphase_ev.set_grid_mode
data:
  mode: off_grid
  otp: "1234"
```

Blocked toggles usually map to `blocked_reasons` attributes like `active_download`, `grid_outage_check`, or `sunlight_backup_system_check`.

## Related pages

- [IQ Gateway Device](IQ-Gateway)
- [IQ Battery Device](IQ-Battery)
