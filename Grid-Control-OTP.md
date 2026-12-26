<img src="images/banners/energy-manager/grid-control-otp.png" alt="Grid control with OTP" width="100%">

Use this page for safety-sensitive, OTP-confirmed Grid Mode changes.

The primary workflow is built into the integration's Configure flow. It refreshes eligibility before offering a mode, requests one OTP, revalidates eligibility before submission, and reports cloud acceptance while the read-only **Grid Mode** sensor observes the physical result.

For the sensor definition and Gateway context, see [IQ Gateway Device](IQ-Gateway).

## Contents

- [Requirements](#requirements)
- [Guided Configure workflow](#guided-configure-workflow)
- [Advanced actions](#advanced-actions)
- [Bundled blueprints](#bundled-blueprints)
  - [Script blueprint](#script-blueprint)
  - [Automation blueprint](#automation-blueprint)
- [Safety and result semantics](#safety-and-result-semantics)
- [Troubleshooting](#troubleshooting)
- [Related pages](#related-pages)

## Requirements

- The Enphase config entry must be loaded and the site must expose supported Gateway/battery grid control.
- Cloud authentication and the eligibility, OTP-validation, relay-command, and Grid Mode status endpoints must be available.
- Enphase must currently allow the requested operation. Active downloads, Sunlight Backup checks, grid-outage checks, disabled site control, or another pending change can block it.
- The OTP is delivered using the email and phone registered with Enphase.

There is no longer an **Enable Grid Mode controls** option. The retired **Grid Control Status** sensor and **Request Grid Toggle OTP** button are not required and are removed automatically when an older config entry is migrated. The read-only **Grid Mode** sensor remains available on supported sites.

## Guided Configure workflow

1. Open **Settings -> Devices & services -> Energy Manager for Enphase**.
2. Select **Configure -> Advanced -> Grid Mode**.
3. The integration force-refreshes Enphase grid-control eligibility. If the endpoint is unavailable or Enphase reports a blocking condition, the workflow stops without sending an OTP.
4. Review **Current Grid Mode**, select **On Grid** or **Off Grid**, and choose **Next**. Selecting the already active mode is rejected.
5. The integration rechecks eligibility and requests the OTP once.
6. On **Confirm Grid Mode Change**, verify the current and requested modes, enter the four-digit OTP, select the confirmation checkbox, and submit.
7. Eligibility is refreshed again before the OTP is validated and the relay command is sent.
8. The completion screen means Enphase accepted the request. The physical relay can still be changing; use the **Grid Mode** sensor to observe the resulting state.

| Step | Screenshot |
| --- | --- |
| Select the requested mode after the eligibility refresh. | <a href="images/grid-mode-select-v5.png" target="_blank" rel="noopener"><img src="images/grid-mode-select-v5.png" alt="Grid Mode current/requested mode form with translated Next button. Capture before advancing; advancing may send an OTP." width="420"></a> |
| Enter the OTP and explicitly confirm the safety-sensitive change. | <a href="images/grid-mode-workflow-otp-confirm.png" target="_blank" rel="noopener"><img src="images/grid-mode-workflow-otp-confirm.png" alt="Grid Mode confirmation showing current and requested modes, OTP field, and confirmation checkbox" width="420"></a> |

## Advanced actions

`enphase_ev.request_grid_toggle_otp` and `enphase_ev.set_grid_mode` remain available for deliberate scripts, automations, and the bundled blueprints. Both are admin-only actions and require the exact loaded Enphase config entry through `config_entry_id`.

Device targets, entity targets, and `site_id` routing are no longer accepted for these two actions.

Request an OTP:

```yaml
action: enphase_ev.request_grid_toggle_otp
data:
  config_entry_id: <config_entry_id>
```

Apply the mode after receiving the OTP:

```yaml
action: enphase_ev.set_grid_mode
data:
  config_entry_id: <config_entry_id>
  mode: off_grid
  otp: "1234"
```

Prefer the action editor or a config-entry selector when creating the call so Home Assistant supplies the opaque config entry ID. The request action refreshes eligibility before sending the OTP. The set action validates the mode and four-digit OTP format, refreshes eligibility again, validates the OTP with Enphase, resolves the site's Gateway, and submits the relay request.

## Bundled blueprints

PR #789 updates both bundled blueprints to use an Enphase config-entry selector instead of a device target or site ID.

### Script blueprint

`blueprints/script/enphase_ev/grid_mode_otp.yaml` creates a reusable two-operation script:

1. Select the Enphase config entry and requested mode when creating the script.
2. Run it with **Request OTP**.
3. After the code arrives, run it again with **Apply Grid Mode** and enter the OTP.

The runtime `operation` field is required. The OTP field is optional for the request operation and required when applying the mode.

### Automation blueprint

`blueprints/automation/enphase_ev/grid_mode_otp_helper.yaml` requests the OTP when its configured trigger runs, sends an actionable notification, validates the submitted four-digit code, and applies the configured mode. Select the Enphase config entry when creating the automation; the previous target and optional `site_id` inputs have been removed.

## Safety and result semantics

Gateway [Update Status](Control-Updates) reports request progress separately from the confirmed Grid Mode. Use the observed mode and fresh readback to assess completion.

- Opening the guided workflow does not enable persistent grid-control polling. Eligibility is fetched only while using the workflow or advanced actions.
- The integration checks eligibility before OTP delivery and again before the mode submission. Passing an earlier check does not bypass a newly active Enphase guard.
- A completion message means the cloud accepted the requested change, not that the physical relay has already finished moving.
- The integration starts a short fast-refresh window after submission. The **Grid Mode** sensor remains the source of truth for the observed result.
- Grid-change audit logging is best effort after the relay command is accepted; an audit-log failure does not reverse the accepted command.

## Troubleshooting

The workflow can stop with localized blocking reasons including:

- `disable_grid_control`: Enphase has disabled grid control for the site.
- `active_download`: a system download is active.
- `sunlight_backup_system_check`: a Sunlight Backup system check is active.
- `grid_outage_check`: the current grid-outage context blocks the change.
- `pending`: another Grid Mode change is already pending.
- `unknown`: Enphase returned an unrecognized blocking condition.

Other validation errors distinguish an unavailable control endpoint, selecting the current mode, missing confirmation, a missing or malformed OTP, an invalid or expired OTP, and missing Gateway metadata. Restart the workflow to request a new OTP; the guided flow does not expose a separate resend button.

If the accepted screen appears but **Grid Mode** does not change immediately, wait for the physical relay and cloud status to settle. If the sensor remains `unknown`, inspect its `source`, `raw_states`, `grid_mode_status_supported`, `grid_relay`, `grid_outage_context_supported`, and `is_grid_outage` attributes.

## Related pages

- [IQ Gateway Device](IQ-Gateway)
- [Using the Integration](Using-the-Integration#grid-mode-actions)
- [Automation Examples](Automation-Examples#grid-mode-actions)
- [Getting Started](Getting-Started#advanced)
- [IQ Battery Device](IQ-Battery)
