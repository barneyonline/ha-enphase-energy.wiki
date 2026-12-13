<img src="images/banners/enphase-style/export-limit.png" alt="Export Limit banner" width="100%">

Use this page to configure installer-only IQ Gateway export limiting. This feature is disabled by default.

## Requirements

Enable **Configure / Options -> Features -> Advanced Features -> Enable Export Limit Controls**, then open **Advanced -> Export Limit**. The integration reads settings from a verified active gateway and checks the editable Enlighten form before submitting changes. Readings can remain available during an Activation outage. Writes require Enphase permission. Replaced gateways retained in cloud history are resolved against current inventory; multiple active gateways, dynamic limiting, incomplete settings, and mismatched installer forms cannot be edited through this feature.

Enphase installer access and Home Assistant administrator status are separate. All three Export Limit actions require both the applicable Enphase permission and an administrator when called with a user context. See [Installer Access](Installer-Access).

Export Limit controls use Enphase cloud settings and installer forms. They do not use LAN Gateway credentials. A Grid Profile's `pel_enabled` attribute is profile metadata; it does not prove that the site's Export Limit feature is enabled or confirmed.

<a href="images/options-v5-features-advanced.png" target="_blank" rel="noopener"><img src="images/options-v5-features-advanced.png" alt="Advanced Features with example saved selections. Export Limit and Installer Grid Profile are enabled here; all three feature defaults are off." width="420"></a>

## Configure an export limit

1. Open **Advanced -> Export Limit**. The menu shows **Current setting** and **Pending setting**, including **None** when no request is active.
2. Select **Enable Export Limit**. Enter a whole number from **0 to 100,000 W**. **0 W** requests zero export; a positive value requests that maximum export power.
3. Choose **Next** and review the current and requested settings and **Slew rate (W/sec)**.
4. Select **Confirm this change** and submit. If gateway settings change during the workflow, review the refreshed values and confirm again.
5. Observe the **Export Limit** sensor and gateway **Update Status**. A submitted request is confirmed only when fresh gateway settings match the requested configuration.

To remove limiting, choose **Disable Export Limit**, review the confirmation, and submit. Disabled means there is no configured export limit; it does not mean zero export.

The integration preserves the gateway's positive slew rate when the installer form supplies a zero default. The confirmation freezes the reviewed rate. An unrelated or changed form cannot silently substitute another setting.

<a href="images/export-limit-menu-v5.png" target="_blank" rel="noopener"><img src="images/export-limit-menu-v5.png" alt="Advanced > Export Limit menu with current/pending setting (None if idle), Enable Export Limit, Disable Export Limit, and Default Settings." width="420"></a>

<a href="images/export-limit-enable-v5.png" target="_blank" rel="noopener"><img src="images/export-limit-enable-v5.png" alt="Enable Export Limit watts form showing zero-export explanation, whole-number watts field, and Next button." width="420"></a>

<a href="images/export-limit-confirm-v5.png" target="_blank" rel="noopener"><img src="images/export-limit-confirm-v5.png" alt="Confirmation showing current/requested limit, current/requested positive slew rate, and Confirm this change checkbox. Leave the checkbox unchecked; no submission is needed for capture." width="420"></a>

## Default Settings and device control

**Default Settings** saves the limit and optional positive slew-rate override used when selecting **Enabled** in the device control. The initial default limit is **0 W**. Saving defaults does not write to the Gateway. **Restore slew rate from gateway** clears the saved override; it does not itself change gateway settings. Slew rates accept up to two decimal places.

Checking **Restore slew rate from gateway** hides the manual field and reads fresh gateway settings before clearing the saved override.

The IQ Gateway **Controls** section contains an **Export Limit** selector with translated choices **Enabled** and **Disabled**. Enabled submits the saved default limit, including zero export. The raw selector options for YAML are `enable_limit` and `disable_limit`. Use the actions below for an explicit watt value.

<a href="images/export-limit-defaults-v5.png" target="_blank" rel="noopener"><img src="images/export-limit-defaults-v5.png" alt="Default Settings with default watts, slew rate and Restore slew rate from gateway; include description that saving defaults does not change the gateway." width="420"></a>

## Sensors and confirmation

| Entity | Meaning |
| --- | --- |
| Export Limit selector | Requested choice during a pending write, otherwise confirmed state. Attributes: `default_limit_watts`, `default_slew_rate`, `slew_rate_source`. |
| Export Limit sensor | Confirmed gateway setting: `disabled`, `zero_export`, `limited`, or `unsupported`. Attributes include `gateway_identity`, `confirmed_watts`, `requested_watts`, `requested_action`, `request_status`, `pending`, `pending_requested_at`, `slew_rate`, `requested_slew_rate`, and `last_successful_readback`. |
| Gateway Update Status | Diagnostic control progress. Export Limit appears under `updates.export_limit`. See [Control Updates](Control-Updates). |

The integration checks rapidly for up to **ten minutes**, then creates **Export Limit update unconfirmed** in **Settings -> System -> Repairs** and continues checks at the standard interval. A pending request blocks conflicting writes. Unknown write outcomes are not retried automatically. Refresh status and verify the gateway configuration before deciding on another request. Pending Export Limit requests survive restart and resume as unconfirmed.

For **set_export_limit** and **disable_export_limit**, pass the sensor’s `gateway_identity` as `expected_gateway` to bind a command to that gateway. A replacement detected before submission blocks the write. Review the new gateway before issuing another request. Enphase retry deadlines can delay confirmation. A delayed readback does not resubmit the command.

<a href="images/export-limit-status-v5.png" target="_blank" rel="noopener"><img src="images/export-limit-status-v5.png" alt="Export Limit detail in Disabled state with Pending false and no requested setting; the gateway slew rate is 6,980 W/sec." width="420"></a>

This example shows Disabled with no pending request. The timestamp is a readback time, and the displayed slew rate belongs to this gateway.

## Automation actions

| Action | Required input | Permission |
| --- | --- | --- |
| `enphase_ev.set_export_limit` | `limit_watts`: integer 0–100,000. Optional `slew_rate`: positive, up to two decimals. | Home Assistant administrator and supported installer access. |
| `enphase_ev.disable_export_limit` | No required value. Optional `slew_rate`. | Home Assistant administrator and supported installer access. |
| `enphase_ev.refresh_export_limit` | No required value. | Home Assistant administrator; feature, site, and Enphase access checks. |

Select an Enphase gateway/site entity or device belonging to one loaded site. `site_id` and `config_entry_id` are explicit alternatives. These actions do **not** accept a `confirm` field; confirmation belongs to the guided options workflow.

```yaml
action: enphase_ev.set_export_limit
target:
  device_id: <gateway_device_id>
data:
  limit_watts: 5000
```

Use `limit_watts: 0` for zero export. To remove the limit:

```yaml
action: enphase_ev.disable_export_limit
target:
  device_id: <gateway_device_id>
```

## Troubleshooting

- **Controls missing:** enable Export Limit Controls under Features -> Advanced Features and allow discovery to complete.
- **Unavailable / installer access required:** confirm installer permissions and supported current-gateway configuration. Account access diagnostics describe observed roles; they do not grant permission.
- **Session expired:** open Authentication -> Start Reauthentication and complete login. Session failure is distinct from installer permission denial.
- **Configuration changed:** review fresh values and confirm again. **Installer form disagrees** means the form does not match current gateway settings; refresh before retrying.
- **Unconfirmed:** inspect requested and confirmed values, run Refresh Export Limit, and review Repairs. Do not repeatedly submit the write.

## Related pages

- [IQ Gateway](IQ-Gateway)
- [Control Updates](Control-Updates)
- [Automation Examples](Automation-Examples#export-limit-actions)
- [Technical API Reference](Technical-API-Reference#installer-export-limit-runtime)
