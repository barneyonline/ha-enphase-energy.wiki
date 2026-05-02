# Troubleshooting and Support

## Troubleshooting

- 401 Unauthorized: Open integration options and run **Start reauthentication**. If Repairs shows **Enphase Energy authentication temporarily blocked**, wait until the reported `blocked_until` time before retrying. If stored credentials are enabled and you have already cleared the cause, you can run `enphase_ev.try_reauth_now` for one immediate retry.
- Too many active sessions: Disable the integration temporarily, sign out of unused Enphase app and Enlighten browser sessions, then retry after Enphase has cleared old sessions.
- No entities after setup: Verify category toggles (Gateway/Battery/EV Chargers/Heat Pump/Microinverters) in setup/options and confirm hardware exists for selected categories.
- Rate limiting: Increase polling intervals (fast/slow) and avoid frequent manual refresh loops.
- `wrong_account` during reconfigure: Reconfigure stays tied to the original site. Remove and add a new entry to switch sites/accounts.
- Missing battery/grid controls: Confirm battery/system-controller capabilities are present for the selected site. If battery schedule entities are missing, also confirm **Battery Scheduler** is enabled and the account has confirmed owner/installer battery write access.
- Missing Heat Pump or IQ Energy Router entities: Confirm the relevant category is enabled and that current inventory/HEMS data for the site exposes those devices.
- Heat Pump / IQ Energy Router still missing on one site only: the integration now checks HEMS support earlier from the Enphase system-dashboard summary endpoint. If that site does not advertise HEMS support there, optional HEMS runtime entities are skipped until Enphase exposes them.
- Missing microinverter entities: Reconfigure/options and enable the `Microinverters` category.
- Automation/service targets stopped working: Re-select targets if they still point to legacy site-anchored devices (see [Device Model and Migration](Device-Model-and-Migration)).

### Charging at 8A (safe mode)

If charging is restricted to 8A, the charger is in Dynamic Load Balancing safe mode. This can happen while stabilizing, after load-limit changes, or if charger/gateway connectivity is degraded.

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

When scheduler/session-history/site-energy/auth-settings are degraded, the integration:

- Keeps cached sensor values
- Backs off affected service polling
- Reports degraded states in System Health
- Raises a Home Assistant Repair issue for the affected subservice

See [Service Status History](Service-Status-History) for the last 30 days of hourly synthetic checks and incident timelines.

#### Repair issues you may see

- `scheduler_unavailable`: Triggered when scheduler endpoints are unavailable or refused. Charge mode selection and schedule sync or editing are temporarily disabled.
- `session_history_unavailable`: Triggered when the session history endpoint is unavailable. Last-session history enrichment falls back to cached or previous data.
- `site_energy_unavailable`: Triggered when the lifetime-energy endpoint is unavailable. Site energy flow sensors keep their last cached values until recovery.
- `auth_settings_unavailable`: Triggered when the charger auth-settings endpoint is unavailable. **Auth via App** and auth-related entities become temporarily unavailable.
- `cloud_unreachable`: Triggered by repeated network failures reaching the cloud. Global polling slows via backoff and entities retain prior state until success.
- `cloud_dns_resolution`: Triggered by repeated DNS resolution failures. Same impact as `cloud_unreachable`, with DNS-specific guidance in Repairs.
- `cloud_service_unavailable`: Triggered by repeated `5xx` cloud responses. Polling backs off and the integration retries automatically.
- `rate_limited`: Triggered by repeated `429` responses. Polling is slowed temporarily to reduce API pressure.
- `reauth_required`: Triggered when session or credentials are no longer valid. Reauthentication is required to restore full cloud access.
- `auth_blocked`: Triggered when Enphase temporarily blocks authentication after repeated rejected refresh attempts or login-wall responses. Wait until the repair card's `blocked_until` time before retrying reauthentication.
- `battery_profile_pending`: Triggered when a battery profile write remains pending for more than 15 minutes. Warns that the battery profile update may be stalled in Enphase cloud.

Most availability-related issues clear automatically after successful recovery polling.  
`reauth_required` and `auth_blocked` clear after successful recovery/reauthentication or via `enphase_ev.clear_reauth_issue`.

![Session history unavailable repair](images/session-history-unavailable-repair.png)
![Repair flow success](images/repair-success.png)

### Grid mode change is blocked

If `Grid Control Status` reports `blocked`, check `blocked_reasons` attributes such as:

- `active_download`
- `sunlight_backup_system_check`
- `grid_outage_check`
- `disable_grid_control`

Use `Request Grid Toggle OTP` only when `Grid Control Status` is `ready`.

## Known limitations

- Cloud connectivity is required; local endpoints still require installer scope.
- MFA may be required depending on Enlighten account settings.
- Category-based gating hides entities for unselected or unsupported hardware categories.

## FAQ

### Why do I see a 401 Unauthorized error?

Start reauthentication from integration options. If the repair issue says authentication is temporarily blocked, wait until the reported unblock time instead of retrying immediately. If Enphase reports too many active sessions, see [Too many active Enphase sessions](Troubleshooting-and-Support#too-many-active-enphase-sessions).

### Why do I have no entities after setup?

Check your category selection and verify the account/site exposes compatible hardware data.

### How often does the integration update?

Default scan interval is 60 seconds at setup; fast/slow polling behavior is configurable in options.

### Can I use local endpoints instead of the cloud?

Not currently for owner accounts. See [Future local path](Technical-Research-Notes#future-local-path).

### Can I run without EV chargers?

Yes. Disable `EV Chargers` and keep other categories enabled.

### Why did charging pause after I changed amps?

The integration may pause/restart charging to apply the new limit immediately.

### Why did some automations stop working after updating?

The integration now uses type devices (Gateway/Battery/EV Chargers/Heat Pump/Microinverters/Generator as available), with system-controller and grid-control entities documented under **IQ Gateway**. Open the automation and re-select targets if it still points to legacy site-anchored devices. See [Device Model and Migration](Device-Model-and-Migration).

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
