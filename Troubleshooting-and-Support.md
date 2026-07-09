<img src="images/banners/troubleshooting-and-support.svg" alt="Troubleshooting and Support banner" width="100%">

Use this page to diagnose authentication, missing entities, degraded cloud services, repairs, and support requests.

## Contents

- [Authentication and session issues](Troubleshooting-and-Support#authentication-and-session-issues)
- [Missing entities or controls](Troubleshooting-and-Support#missing-entities-or-controls)
- [Update frequency and rate limits](Troubleshooting-and-Support#update-frequency-and-rate-limits)
- [Cloud vs local endpoints](Troubleshooting-and-Support#cloud-vs-local-endpoints)
- [Charging at 8A (safe mode)](Troubleshooting-and-Support#charging-at-8a-safe-mode)
- [Charging paused after changing amps](Troubleshooting-and-Support#charging-paused-after-changing-amps)
- [Automation targets stopped working](Troubleshooting-and-Support#automation-targets-stopped-working)
- [Auth settings unavailable](Troubleshooting-and-Support#auth-settings-unavailable)
- [Too many active Enphase sessions](Troubleshooting-and-Support#too-many-active-enphase-sessions)
- [Degraded Enphase subservices](Troubleshooting-and-Support#degraded-enphase-subservices)
- [Repair issues you may see](Troubleshooting-and-Support#repair-issues-you-may-see)
- [Grid mode change is blocked](Troubleshooting-and-Support#grid-mode-change-is-blocked)
- [Known limitations](Troubleshooting-and-Support#known-limitations)
- [System health and diagnostics](Troubleshooting-and-Support#system-health-and-diagnostics)
- [Support and issue reporting](Troubleshooting-and-Support#support-and-issue-reporting)
- [Privacy and rate limits](Troubleshooting-and-Support#privacy-and-rate-limits)

## Troubleshooting

### Authentication and session issues

If you see **401 Unauthorized**, open integration options and run **Start reauthentication**.

If Repairs shows **Enphase Energy authentication temporarily blocked**, wait until the reported `blocked_until` time before retrying. Repeated retries can extend the lockout window. If stored credentials are enabled and you have already cleared the cause, you can run `enphase_ev.try_reauth_now` for one immediate retry.

If Enphase reports too many active sessions, disable the integration temporarily, sign out of unused Enphase app and Enlighten browser sessions, then retry after Enphase has cleared old sessions. See [Too many active Enphase sessions](Troubleshooting-and-Support#too-many-active-enphase-sessions).

### Missing entities or controls

If no entities appear after setup, verify the selected categories in setup/options and confirm the Enphase account/site exposes compatible hardware data for those categories.

The integration can run without EV chargers. Disable **EV Chargers** and leave the categories you want enabled.

For missing battery/grid controls, confirm battery/system-controller capabilities are present for the selected site. If battery schedule entities are missing, also confirm **Battery Scheduler** is enabled and the account has confirmed owner/installer battery write access. See [Battery Scheduler](Battery-Scheduler) and [Grid Control OTP Workflow](Grid-Control-OTP).

For missing Heat Pump or IQ Energy Router entities, confirm the relevant category is enabled and that current inventory/HEMS data for the site exposes those devices. The integration checks HEMS support from the Enphase system-dashboard summary endpoint; if a site does not advertise HEMS support there, optional HEMS runtime entities are skipped until Enphase exposes them.

For missing microinverter entities, reconfigure the integration or open options and enable **Microinverters**.

If reconfigure shows `wrong_account`, the existing entry is still tied to the original site. Remove the entry and add a new one to switch sites/accounts.

### Update frequency and rate limits

The default scan interval is 60 seconds at setup. Fast and slow polling behavior can be adjusted in integration options.

If you see rate limiting, increase polling intervals and avoid frequent manual refresh loops.

### Cloud vs local endpoints

Owner accounts currently use Enphase cloud endpoints. Local endpoints are not currently available for owner-account operation. See [Future local path](Technical-Research-Notes#future-local-path).

### Charging at 8A (safe mode)

Do not treat 8A by itself as proof of Dynamic Load Balancing safe mode. The integration only reports safe-limit behavior when Enphase sends a non-zero `safeLimitState` / `safe_limit_state` for the charger.

When safe limit is active and the charger is charging, the `Set Amps` entity shows the charger's reported `min_amp` when available, otherwise the integration's 8A safe-limit fallback. This is based on the charger status payload; the integration does not force safe mode and does not save the limited value as the desired amps setpoint.

Current releases force an extra charger-summary refresh when Enphase's first summary payload omits current-limit details. If `Charging Amps` or `Set Amps` still stays on fallback bounds after a reload, download diagnostics and check whether the charger payload includes `min_amp`, `max_amp`, `max_current`, and `chargeLevelDetails`.

The `Set Amps` entity attributes include:

- `safe_limit_state`: Raw normalized value from Enphase.
- `safe_limit_active`: `true` when `safe_limit_state` is non-zero.
- `min_amp`, `max_amp`, and `max_current`: Charger limits reported by Enphase when available.

If `safe_limit_active` is `false`, an 8A value may simply be the charger minimum, the selected setpoint, or a fallback value. If `safe_limit_active` is `true`, the limit is coming from Enphase/charger-side protection or load-management behavior.

### Charging paused after changing amps

The integration may pause/restart charging to apply a new amps limit immediately.

### Automation targets stopped working

The integration uses typed devices for Gateway, Battery, EV Chargers, Heat Pump, Microinverters, and Generator when available. System-controller and grid-control entities are documented under **IQ Gateway**.

Open the automation and re-select targets if they no longer resolve to the expected devices/entities.

### Auth settings unavailable

If Enphase authentication-settings service is degraded, **Auth via App** can become temporarily unavailable and the **Charger Authentication** sensor may report unavailable.

Check System Health fields:

- Auth settings available
- Auth settings last error
- Auth settings failures
- Auth settings backoff active / backoff ends (UTC)

### Too many active Enphase sessions

Enphase may reject new logins with `Too many active sessions` when the account has too many active server-side sessions, or when repeated login attempts have left temporary sessions behind. The integration may be unable to reauthenticate even if an existing Enphase app or browser session still works.

To recover:

1. Disable the Home Assistant **Enphase Energy** integration temporarily.
2. Sign out of the Enphase app on phones or tablets you are not actively using.
3. Sign out of Enlighten in web browsers on PCs, laptops, or other devices.
4. Close old browser tabs that may still be connected to Enlighten.
5. If needed, change your Enphase password to invalidate old sessions.
6. Wait for Enphase's server-side sessions to expire.
7. Re-enable or reload the integration and try reauthentication again.

Enphase sessions usually include direct logins from the Enphase mobile app, Enlighten in a web browser, this integration, and other third-party tools using the same Enphase account. Devices that only view Home Assistant dashboards or sensors normally do not count as Enphase sessions, because they read data from Home Assistant rather than logging in to Enphase directly.

Disabling the integration helps because repeated automatic retries can keep pressure on the account while Enphase is already rejecting new logins. Recent integration versions detect this condition and show a clearer Home Assistant repair/config-flow message instead of a generic authentication failure.

After clearing other sessions or waiting for the account block to expire, use **Start reauthentication** from integration options. If password storage is enabled, `enphase_ev.try_reauth_now` can make one immediate stored-credential retry without waiting for the next automatic auth-refresh attempt.

### Degraded Enphase subservices

When scheduler/session-history/site-energy/auth-settings/HEMS auth are degraded, the integration:

- Keeps cached sensor values
- Backs off affected service polling
- Reports degraded states in System Health
- Raises a Home Assistant Repair issue for the affected subservice when **Enable degraded service repairs** is on

The service-status monitor treats expected `4xx` responses from optional probe endpoints as probe-compatible responses. Those ancillary endpoint responses can still indicate degraded feature families, but they no longer mark the whole Enphase cloud service down when Home Assistant's primary cloud checks are healthy.

See [Service Status History](Service-Status-History) for the last 30 days of hourly synthetic checks and incident timelines.

You can turn off optional degraded-service Repair notifications from integration options by disabling **Enable degraded service repairs**. This clears and suppresses only the optional degraded-service Repairs (`scheduler_unavailable`, `session_history_unavailable`, `site_energy_unavailable`, `auth_settings_unavailable`, and `hems_auth_degraded`) for that integration entry. System Health, diagnostic attributes, backoff behavior, and critical Repairs such as reauthentication, cloud connectivity, DNS, rate limiting, and battery-profile pending issues still remain active.

#### Repair issues you may see

- `scheduler_unavailable`: Triggered when scheduler endpoints are unavailable or refused. Charge mode selection and schedule sync or editing are temporarily disabled.
- `session_history_unavailable`: Triggered when the session history endpoint is unavailable. Last-session history enrichment falls back to cached or previous data.
- `site_energy_unavailable`: Triggered when the lifetime-energy endpoint is unavailable. Site energy flow sensors keep their last cached values until recovery.
- `auth_settings_unavailable`: Triggered when the charger auth-settings endpoint is unavailable. **Auth via App** and auth-related entities become temporarily unavailable.
- `hems_auth_degraded`: Triggered when HEMS endpoints need separate auth recovery or are repeatedly refused. Heat Pump and IQ Energy Router runtime data may be degraded until recovery.
- `cloud_unreachable`: Triggered by repeated network failures reaching the cloud. Global polling slows via backoff and entities retain prior state until success.
- `cloud_dns_resolution`: Triggered by repeated DNS resolution failures. Same impact as `cloud_unreachable`, with DNS-specific guidance in Repairs.
- `cloud_service_unavailable`: Triggered by repeated `5xx` cloud responses. Polling backs off and the integration retries automatically.
- `rate_limited`: Triggered by repeated `429` responses. Polling is slowed temporarily to reduce API pressure.
- `reauth_required`: Triggered when session or credentials are no longer valid. Reauthentication is required to restore full cloud access.
- `auth_blocked`: Triggered when Enphase temporarily blocks authentication after repeated rejected refresh attempts or login-wall responses. Wait until the repair card's `blocked_until` time before retrying reauthentication.
- `battery_profile_pending`: Triggered when a battery profile write remains pending for more than 15 minutes. Warns that the battery profile update may be stalled in Enphase cloud.

Most availability-related issues clear automatically after successful recovery polling.
`reauth_required` and `auth_blocked` clear after successful recovery/reauthentication or via `enphase_ev.clear_reauth_issue`.

Example site-energy service repair issue and details:

![Site energy unavailable repair](images/site-energy-unavailable-repair.png)
![Site energy unavailable repair details](images/site-energy-unavailable-details.png)

![Session history unavailable repair](images/session-history-unavailable-repair.png)
![Repair flow success](images/repair-success.png)

### Grid mode change is blocked

If `Grid Control Status` reports `blocked`, check `blocked_reasons` attributes such as:

- `active_download`
- `sunlight_backup_system_check`
- `grid_outage_check`
- `disable_grid_control`

Use `Request Grid Toggle OTP` only when `Grid Control Status` is `ready`.

`Grid Mode` now reads gateway/battery grid-outage context. If it is `unknown`, check `grid_outage_context_supported` and `is_grid_outage` attributes before assuming the EV charger status payload is involved.

## Known limitations

- Cloud connectivity is required; local endpoints still require installer scope.
- MFA may be required depending on Enlighten account settings.
- Category-based gating hides entities for unselected or unsupported hardware categories.

## System health and diagnostics

### System health

Settings -> System -> Repairs -> System Health includes cloud reachability, backoff/latency, and subsystem availability (auth settings, scheduler, session history, site energy).

### Diagnostics

Downloaded JSON redacts sensitive credentials/headers.
Downloaded diagnostics also redact known site IDs when they appear inside nested payload values, keys, URLs, endpoint labels, cache state, or error text.
Cloud/system-health diagnostics include endpoint-level payload failure details such as the failing source/endpoint and whether stale cached data is currently being used.
Refresh diagnostics include per-stage timing and cloud-call counts for steady and fast polling, and session-history diagnostics include cache-state counts for valid, stale-reused, and unavailable entries.

![Site diagnostic sensors](images/site-diagnostic-sensors.png)

## Support and issue reporting

### Where to report issues

- GitHub issues: <https://github.com/barneyonline/ha-enphase-energy/issues>
- GitHub discussions: <https://github.com/barneyonline/ha-enphase-energy/discussions>

### Before opening an issue

- Confirm Home Assistant/integration version and selected categories.
- Attach downloaded diagnostics.
- Include relevant Repair issue IDs such as `reauth_required`, `auth_blocked`, `scheduler_unavailable`, or `session_history_unavailable`.

### Diagnostics and logs

#### Diagnostics

Home Assistant -> Settings -> Devices and Services -> **Enphase Energy** -> Download Diagnostics.

#### Debug logging

Add to `configuration.yaml`, restart, then reproduce:

```yaml
logger:
  default: info
  logs:
    custom_components.enphase_ev: debug
```

## Privacy and rate limits

- Credentials are stored in config entries and redacted from diagnostics.
- Site IDs, serials, account identifiers, network identifiers, auth headers, cookies, tokens, and known Enphase endpoint paths are redacted from downloadable diagnostics and integration debug logs where practical.
- Polling is cloud-based and rate-limit aware.
- Enlighten session headers/tokens are refreshed automatically when password storage is enabled.

## Related pages

- [Getting Started](Getting-Started)
- [Service Status History](Service-Status-History)
- [Using the Integration](Using-the-Integration)
