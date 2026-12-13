<img src="images/banners/enphase-style/troubleshooting-and-support.png" alt="Troubleshooting and Support banner" width="100%">

Use this page to diagnose authentication, missing entities, degraded cloud services, repairs, and support requests.

## Contents

- [Troubleshooting](#troubleshooting)
  - [Authentication and session issues](#authentication-and-session-issues)
  - [Home Assistant compatibility](#home-assistant-compatibility)
  - [Missing entities or controls](#missing-entities-or-controls)
  - [Update frequency and rate limits](#update-frequency-and-rate-limits)
  - [Live Power and directional readings](#live-power-and-directional-readings)
  - [Measurements become unavailable while other sensors still update](#measurements-become-unavailable-while-other-sensors-still-update)
  - [Battery reserve differs from the gateway](#battery-reserve-differs-from-the-gateway)
  - [Charger current or solar mode looks wrong](#charger-current-or-solar-mode-looks-wrong)
  - [Charger-status outages](#charger-status-outages)
  - [Export Limit unavailable or unconfirmed](#export-limit-unavailable-or-unconfirmed)
  - [Battery profile pending](#battery-profile-pending)
  - [Cloud vs local endpoints](#cloud-vs-local-endpoints)
  - [Charging at 8A (safe mode)](#charging-at-8a-safe-mode)
  - [Charging paused after changing amps](#charging-paused-after-changing-amps)
  - [Automation targets stopped working](#automation-targets-stopped-working)
  - [Auth settings unavailable](#auth-settings-unavailable)
  - [Too many active Enphase sessions](#too-many-active-enphase-sessions)
  - [Degraded Enphase subservices](#degraded-enphase-subservices)
  - [Grid Profile Control is missing or delayed](#grid-profile-control-is-missing-or-delayed)
  - [VPP event entities are missing or unavailable](#vpp-event-entities-are-missing-or-unavailable)
  - [Grid mode change is blocked](#grid-mode-change-is-blocked)
- [Known limitations](#known-limitations)
- [System health and diagnostics](#system-health-and-diagnostics)
  - [System health](#system-health)
  - [Diagnostics](#diagnostics)
- [Support and issue reporting](#support-and-issue-reporting)
  - [Where to report issues](#where-to-report-issues)
  - [Before opening an issue](#before-opening-an-issue)
  - [Diagnostics and logs](#diagnostics-and-logs)
- [Privacy and rate limits](#privacy-and-rate-limits)
- [Related pages](#related-pages)

## Troubleshooting

### Authentication and session issues

If you see **401 Unauthorized**, open integration options and run **Start reauthentication**.

In v4, reauthentication and password removal are under **Options -> Authentication**. **Start reauthentication** refreshes credentials/tokens without removing the entry. **Forget stored password** removes only the optional saved password and disables automatic password-based refresh; it does not remove the integration. Authentication uses Enphase's current first-party session-token endpoint and retains rotated session cookies; the retired Entrez token mint is no longer used.

Reauthentication verifies access to the configured site before replacing credentials. If sign-in succeeds but the site is missing, check that the account still has access in Enlighten. Partial discovery preserves existing device selections and the configured polling interval.

If Repairs shows **Enphase Energy authentication temporarily blocked**, wait until the reported `blocked_until` time before retrying. Repeated retries can extend the lockout window. If stored credentials are enabled and you have already cleared the cause, you can run `enphase_ev.try_reauth_now` for one immediate retry.

If Enphase reports too many active sessions, disable the integration temporarily, sign out of unused Enphase app and Enlighten browser sessions, then retry after Enphase has cleared old sessions. See [Too many active Enphase sessions](Troubleshooting-and-Support#too-many-active-enphase-sessions).

### Home Assistant compatibility

The integration requires **Home Assistant 2026.12.0 or newer**.

### Missing entities or controls

If no entities appear after setup, verify the selected categories in setup/options and confirm the Enphase account/site exposes compatible hardware data for those categories.

The integration can run without EV chargers. Disable **EV Chargers** and leave the categories you want enabled.

For missing battery/grid controls, confirm battery/system-controller capabilities are present for the selected site. If battery schedule entities are missing, also confirm **Options -> Features -> Device Features -> Enable Battery Scheduler** is on and the account has confirmed owner/installer battery write access. Turning it off now removes the schedule summary plus CFG/DTG/RBD sensors from the registry. See [Battery Scheduler](Battery-Scheduler).

The **Grid Control Status** sensor and **Request Grid Toggle OTP** button were retired by PR #789 and are removed automatically during config-entry migration. Use **Configure -> Advanced -> Grid Mode** for the guided workflow. The read-only **Grid Mode** sensor remains available on supported sites.

Weather is default off and appears only after **Enable weather** is selected under Device Features and the site's authenticated endpoint returns a valid current reading. Turning the option off removes an existing Enphase site weather entity. **System Event History** is created on the Enphase Cloud device after the ordinary homeowner event endpoint first succeeds and does not require installer-only System Dashboard access. **VPP Events** and its next-event sensors require **Enable VPP events** plus confirmed enrollment and a valid event response. System Events and per-inverter Power telemetry require installer access. Grid Profile monitoring and control require **Enable Installer Grid Profile Controls** under Features -> Advanced Features (off by default). Once enabled, controls require installer access, while owner accounts may receive the read-only Grid Profile sensor from Enlighten Settings. See [Requesting Enphase Installer Access](Installer-Access) and [Grid Profile Control](Grid-Profile-Control).

For missing Heat Pump or IQ Energy Router entities, confirm the relevant category is enabled and that current inventory/HEMS data for the site exposes those devices. The integration checks HEMS support from the Enphase system-dashboard summary endpoint; if a site does not advertise HEMS support there, optional HEMS runtime entities are skipped until Enphase exposes them.

Legacy AC Battery devices are unsupported. For charger controls, use the **Charging** switch or charging actions. Check the owning device’s diagnostic **Update Status** for control progress and use [Control Updates](Control-Updates#recover-an-overdue-system-profile-change) for overdue profile changes.

For missing individual Lifetime Energy, enable **Features -> Device Features -> Enable Microinverter Lifetime Energy**. Both individual features now default off. For Power, use **Features -> Advanced Features -> Enable Microinverter Power**. Arrays and static capacity are independent of individual-entity switches and require their own complete source data.

For missing microinverter entities, reconfigure the integration or open **Options -> Devices** and enable **Microinverters**. Installer parameter entities are named **Power**, appear under Sensors, and are disabled by default, so enable each required entity from the device page.

For a missing **PowerMatch** switch, confirm the Battery category is enabled, the account has confirmed owner/installer battery write access, and the current battery settings expose `powerMatchControl` with `show: true`, a Boolean `enabled` value, and `locked` not true. Upgrade to v4.2.1 or later before testing writes.

If reconfigure shows `wrong_account`, the existing entry is still tied to the original site. Remove the entry and add a new one to switch sites/accounts.

### Update frequency and rate limits

The default scan interval is 60 seconds at setup. Fast and slow polling behavior can be adjusted in integration options.

If you see rate limiting, increase polling intervals and avoid frequent manual refresh loops.

The backoff guard uses a scheduler-facing retry delay of at least one second to avoid rapid callbacks caused by Home Assistant clock rounding. Longer waits and Enphase’s backoff deadline are preserved; the expiry timer still requests recovery. This does not introduce a one-second cloud polling interval. See [PR #915](https://github.com/barneyonline/ha-enphase-energy/pull/915) for the fix. Reducing polling intervals is not a remedy for rate limits.

### Live Power and directional readings

- If [Live Power](Live-Power#if-readings-stop) is unavailable, check the gateway and required meters. A card showing **Polling** can indicate an expired or rate-limited MQTT sample.
- For **Production Power**, allow two advancing cloud observations. Repeated overnight timestamps expire after 30 minutes.
- If [directional battery energy](Energy-Dashboard#check-missing-or-delayed-readings) is unavailable, check that the site supplies complete daily history. Power can show **Unknown** while the first verified interval is pending. A working Live Power card does not verify historical data.

### Measurements become unavailable while other sensors still update

Instantaneous site measurements expire after 30 minutes of core polling failure. Battery and heat-pump measurements expire after 30 minutes without their own family succeeding, even if the rest of the cloud service works. Timers publish expiry without waiting for another poll; historical energy totals remain available. Check family last-success times and endpoint backoff before reducing polling intervals.

**Consumption Power** uses production + signed grid + signed battery power in v5 and recalculates when inputs change. Before valid balance inputs are established it can fall back to consumption-energy bucket deltas. Check `method`, source timestamps, and `using_cached` rather than assuming a simultaneous meter sample. Production, grid, battery, consumption, and heat-pump power have a 30-minute source-freshness limit. A retained balance expires from its oldest contributing source; rejected deltas and restarts do not renew that deadline. Short restarts can restore accepted power with `using_cached: true`, once setup creates the entities. Without a fresh saved reading, wait for a valid live interval. See [Enphase Cloud](Enphase-Cloud#consumption-power).

If the balance looks wrong, inspect `power_balance_blocker` and `power_balance_source_freshness` in consumption diagnostics. `last_rejection` describes a historical consumption-bucket rejection and can remain present while the current power balance is healthy.

### Battery reserve differs from the gateway

Battery Reserve displays confirmed BatteryConfig cloud configuration. Check `reserve_source`, `pending`, `backend_pending`, `requested_reserve_percentage`, and `control_update_status`, together with the owning device’s Update Status. Enphase can still report backend pending after local configuration readback matches; an idle local tracker does not verify the gateway’s enforced value. The reported mismatch remains under investigation. Repeating a pending target reaches conflict guards rather than silently succeeding. See [IQ Battery](IQ-Battery#recovery-and-freshness).

### Charger current or solar mode looks wrong

Default Charge Level is the persistent configured default; Set Current is the session setpoint. A pending default-current write retains its last confirmed numeric value until numeric configuration readback arrives. The charger summary’s older value or `disabled` label cannot overwrite configuration readback. Check charger Update Status for requested current and progress.

Charge Mode preserves charger-specific Green/Smart choices while Manual or Scheduled is active. Use an option actually advertised by that charger; Smart and Green are distinct requests. See [IQ EV Charger](IQ-EV-Charger#runtime-behavior).

### Charger-status outages

Charger-status HTTP 5xx failures are isolated, including startup in degraded mode. Fresh battery/gateway reads can continue while charger telemetry and affected writes remain unavailable. Cached status is not reparsed as current and does not confirm a command. Explicit Stop remains permitted and needs fresh readback for confirmation.

Retries begin around one minute and grow to a locally chosen maximum of ten minutes with jitter; a longer provider Retry-After takes precedence. A shared HTTP 429 cooldown remains authoritative. HTTP 5xx does not cause reauthentication. Recovery waits for the fresh normalized charger state and required storage/follow-up work before restoring availability.

Check **Service Status**, **Cloud Backoff Ends**, endpoint diagnostics, and the optional **Charger status unavailable** Repair. When a shared cooldown is active it takes precedence over the charger-specific deadline. The latest 16 server-failure incidents survive recovery and restart, retaining validated timestamps/status, allowlisted backend codes, and UUID request IDs without credentials, raw URLs, responses, or telemetry. Disabling charger polling clears the active charger outage/Repair but retains history.

### Export Limit unavailable or unconfirmed

Enable **Features -> Advanced Features -> Enable Export Limit Controls** and confirm supported installer/single-gateway access. Reauthenticate for an expired session. If a form disagrees with current configuration, refresh and review; if the configuration changed, reconfirm the fresh settings. After ten minutes without matching readback, use the unconfirmed Repair, inspect requested/confirmed values, and refresh status. The integration does not automatically repeat the write. See [Export Limit](Export-Limit).

### Battery profile pending

After ten minutes without confirmation, open **Settings -> System -> Repairs -> Enphase Energy battery profile update pending**. Use **Check again** for fresh status or **Cancel change** followed by confirmation. The Repair is bound to one pending request; if that request changes, reopen the current Repair. Cancelling does not restore an already applied profile. See [Control Updates](Control-Updates#recover-an-overdue-system-profile-change).

**Battery profile appears stuck after Storm Guard opt-out** means Enphase still reports a pending Full Backup task while live battery status shows Self-Consumption. Profile and reserve controls can remain unavailable. Choose **Check again** to refresh both sources. Any stored profile change must be made in Enphase. The separate **Battery profile sources disagree** warning is suppressed during active Storm Alerts.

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

Automatic resume requires a confirmed **Manual Charging** mode. Check the charger’s Charge Mode sensor and schedule before using an explicit **Start Charging** command.

### Automation targets stopped working

The integration uses typed devices for Gateway, Battery, EV Chargers, Heat Pump, Microinverters, and Generator when available. System-controller and grid-control entities are documented under **IQ Gateway**.

- Since v4.2.4, credential-backed Enphase actions reject non-admin user contexts. Check the [action permission table](Using-the-Integration#action-permissions), including the context inherited by manually run scripts or dashboards.
- If an action rejects `entity_id` with an extra-keys validation error, upgrade to v4.3.0. It fixes entity targeting for charging, battery schedules, Grid Profile, refresh, authentication, and live-stream actions.
- `device_id` is a Home Assistant registry ID. A numeric Enphase identifier belongs in `site_id`. Single-site actions reject multi-site selections; Grid Mode requires `config_entry_id` instead of a target.
- An action can remain listed while the integration is unloaded or retrying setup. Its target entry must be loaded before the call can run.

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

- Retains useful cached data within its freshness policy; historical energy totals remain available
- Backs off affected service polling
- Reports degraded states in System Health
- Raises a Home Assistant Repair issue for the affected subservice when **Options -> Notifications -> Enable degraded service repairs** is on

The service-status monitor treats expected `4xx` responses from optional probe endpoints as probe-compatible responses. Those ancillary endpoint responses can still indicate degraded feature families, but they no longer mark the whole Enphase cloud service down when Home Assistant's primary cloud checks are healthy.

See [Service Status History](Service-Status-History) for the last 30 days of hourly synthetic checks and incident timelines.

Optional degraded-service Repairs now default off for entries without a saved preference. Enable or disable them under **Options -> Notifications -> Enable degraded service repairs**. Disabling clears and suppresses only the optional degraded-service Repairs (`scheduler_unavailable`, `session_history_unavailable`, `site_energy_unavailable`, `auth_settings_unavailable`, `hems_auth_degraded`, and `evse_status_unavailable`) for that entry. System Health, diagnostic attributes, backoff behavior, and critical Repairs such as reauthentication, cloud connectivity, DNS, rate limiting, and battery-profile pending issues remain active.

An optional Grid Profile failure does not mark the overall Enphase site service degraded. An expected owner-role denial that still yields a Settings profile label is recorded as read-only success. HEMS authentication context is also kept out of unrelated Repair issues, so battery or other Repairs do not present an irrelevant HEMS failure.

Grid Mode status failures reuse a fresh cached grid state without degrading Service Status; degradation begins when that cache expires. Optional inverter telemetry HTTP 429 responses use independent backoff and do not degrade overall cloud health. Failure causes and retry times remain in diagnostics.

**Enable System Event Repair Notifications**, on the same Notifications page, is also default off. When enabled, authoritative Enphase standing alarms create Repairs. A matching explicitly resolved event or confirmed recovery clears its Repair even if the standing-alarm endpoint briefly retains a stale copy. Disabling notifications suppresses Repair creation only: read-only System Dashboard event collection and the supported System Events diagnostic Problem sensor continue.

#### Repair issues you may see

- `scheduler_unavailable`: Triggered when scheduler endpoints are unavailable or refused. Charge mode selection and schedule sync or editing are temporarily disabled.
- `session_history_unavailable`: Triggered when the session history endpoint is unavailable. Last-session history enrichment falls back to cached or previous data.
- `site_energy_unavailable`: Triggered when the lifetime-energy endpoint is unavailable. Site energy flow sensors keep their last cached values until recovery.
- `auth_settings_unavailable`: Triggered when the charger auth-settings endpoint is unavailable. **Auth via App** and auth-related entities become temporarily unavailable.
- `hems_auth_degraded`: Triggered when HEMS endpoints need separate auth recovery or are repeatedly refused. Heat Pump and IQ Energy Router runtime data may be degraded until recovery.
- `cloud_unreachable`: Triggered by repeated network failures reaching the cloud. Global polling slows via backoff; instantaneous measurements expire according to their freshness policy, while historical totals are retained.
- `cloud_dns_resolution`: Triggered by repeated DNS resolution failures. Same impact as `cloud_unreachable`, with DNS-specific guidance in Repairs.
- `cloud_service_unavailable`: Triggered by repeated `5xx` cloud responses. Polling backs off and the integration retries automatically.
- `rate_limited`: Triggered by repeated `429` responses. Polling is slowed temporarily to reduce API pressure.
- `reauth_required`: Triggered when session or credentials are no longer valid. Reauthentication is required to restore full cloud access.
- `auth_blocked`: Triggered when Enphase temporarily blocks authentication after repeated rejected refresh attempts or login-wall responses. Wait until the repair card's `blocked_until` time before retrying reauthentication.
- `evse_status_unavailable`: Optional Charger status unavailable Repair for isolated charger-status server errors, with HTTP status and next retry. Other site endpoints continue independently.
- `export_limit_pending`: Export Limit has not been confirmed after ten minutes. Checks continue at the standard interval and the write is not repeated automatically.
- `battery_profile_pending`: Triggered when a battery profile write remains pending for more than ten minutes. Opens a fix flow with Check again and confirmed Cancel change for that request; standard checks continue.
- `system_event_<event>`: Optional installer-only Repair for an authoritative active standing alarm. Controlled by **Enable System Event Repair Notifications** and cleared when Enphase explicitly resolves the matching event.

Most availability-related issues clear automatically after successful recovery polling.
`reauth_required` and `auth_blocked` clear after successful recovery/reauthentication or via `enphase_ev.clear_reauth_issue`.
An ignored Repair stays ignored if the transient condition clears and later recurs. Battery profile writes are confirmed when either the configured cloud profile or the live hardware profile reaches the request, avoiding a false long-running pending issue when Enphase leaves the configured field stale.

v4.2.7 fixes stale battery-profile cancellation when Enphase returns `409 ALREADY_PROCESSED`. This outcome is treated as already processed while unrelated conflicts still raise an error. Upgrade if that specific cancellation failure repeats.

Example site-energy service repair issue and details:

![Site energy unavailable repair](images/site-energy-unavailable-repair.png)
![Site energy unavailable repair details](images/site-energy-unavailable-details.png)

### Grid Profile Control is missing or delayed

- An enabled control remains visible during session failures. **Session expired or rejected** means reauthenticate under Authentication; it is distinct from an installer access denial and takes precedence over mixed permission errors. Pending-profile polling stops during the session failure.

- First check **Options -> Features -> Advanced Features -> Enable Installer Grid Profile Controls**. It is off by default and disabled entries perform no profile discovery or refresh. Existing Current Grid Profile entities preserve prior use during migration.
- If the **Grid Profile** sensor exists but **Options -> Advanced -> Grid Profile Control** is absent, check its `support_state`. `read_only_available` is expected for owner accounts: the Settings label is readable, but browse/apply remains installer-only.
- If both are absent with the feature enabled, Enphase did not expose a readable Settings label and installer Activation access was not confirmed, or the Activation bootstrap is temporarily unavailable.
- **Installer access required** means Enphase denied the Activation route for this account. **Grid profile control is unavailable** instead means the runtime or Activation data could not currently be loaded.
- A denied discovery with no owner-readable label backs off from one hour to six hours, then daily. A readable owner label refreshes hourly. Repeated manual retries increase optional request pressure.
- If no profiles match, switch between commonly used and all profiles, clear any search, or choose another offered region.
- If a region/profile becomes invalid, restart the workflow and select from the current country-scoped catalog.
- Applying requires Gateway metadata in the Activation record. A missing Gateway or failed cloud apply must be corrected before retrying.
- If Enphase accepted the request but the Grid Profile sensor has not changed, wait up to five minutes, then refresh after the Activation/Gateway processing window.

See [Grid Profile Control](Grid-Profile-Control#troubleshooting) for the complete error guide.

### VPP event entities are missing or unavailable

- Confirm **Options -> Features -> Device Features -> Enable VPP Events** is on. The feature is off by default and sends no VPP requests while disabled.
- A confirmed unenrolled response intentionally removes the calendar and sensors. The integration monitors only the site's authoritative enrolled program and does not choose from an eligible-program list.
- A valid enrolled response with no events still confirms support; the next-event sensor values remain empty until Enphase supplies a current or future non-terminal event.
- After a transient event-service failure, existing entities can use cached data for up to one hour. Ambiguous enrollment keeps registered entities unavailable instead of guessing.
- When no usable token remains, the integration can renew from the existing entry session without password login. Renewal has a persisted minimum 15-minute cooldown and honors longer Retry-After delays. Invalid sessions or inconsistent account identity suspend renewal until explicit credential replacement.
- Grid Services HTTP 401 can retry once with a distinct existing unexpired same-account token, unless a Retry-After header is present. A valid-token rejection does not trigger renewal or automatic password login, so an account/program authorization failure can remain unresolved.
- Download diagnostics and inspect `coordinator.vpp_credential_selection` for the last request’s token-source/eligibility categories and `coordinator.vpp.session_renewal` for outcome, skip/suspension reason, and next allowed attempt. Also check enrollment, availability, aggregate counts, last-success, cached-data, and truncation flags. No token values or account IDs are included. If renewal is suspended for an invalid session, use **Options -> Authentication -> Start reauthentication**, then allow the retry deadline to pass.

### Grid mode change is blocked

Open **Configure -> Advanced -> Grid Mode**. The integration immediately refreshes the eligibility endpoint; if grid control is unavailable or blocked, the workflow stops before sending an OTP and displays localized reasons such as:

- `active_download`
- `sunlight_backup_system_check`
- `grid_outage_check`
- `disable_grid_control`
- `pending`

There is no longer a persistent readiness sensor or OTP button. After you select a mode different from the current one, the workflow requests one OTP. Enter exactly four digits, select the confirmation checkbox, and submit. Eligibility is checked again before OTP validation and relay submission.

For advanced actions, confirm the caller is an administrator and pass a loaded Enphase `config_entry_id`. Device/entity targets and `site_id` are rejected. If a new code is needed after an invalid or expired OTP, restart the workflow to request another one.

The accepted screen means Enphase accepted the cloud request; it does not mean the relay has already completed the transition.

`Grid Mode` prefers the live-stream `meters.gridRelay` state and falls back to gateway/battery outage context. If it is `unknown`, check the `source`, `raw_states`, `grid_mode_status_supported`, `grid_relay`, `grid_outage_context_supported`, and `is_grid_outage` attributes.

See [Grid Control OTP Workflow](Grid-Control-OTP#troubleshooting) for the complete workflow and validation guide.

## Known limitations

- Cloud connectivity is required; local endpoints still require installer scope.
- MFA may be required depending on Enlighten account settings.
- Category-based gating hides entities for unselected or unsupported hardware categories.
- Installer-only endpoints may remain unavailable to homeowner accounts without affecting owner-level features.

## System health and diagnostics

### System health

Settings -> System -> Repairs -> System Health includes cloud reachability, backoff/latency, tariff status, degraded services, firmware catalog health, and subsystem availability (auth settings, scheduler, session history, site energy, events, and installer telemetry where supported).

### Diagnostics

Downloaded JSON redacts sensitive credentials/headers, raw inverter and device identifiers, and identifier-keyed maps. Charger profile UUIDs, scheduler-mode serial keys, and cached schedule serials are also redacted while preserving distinct mode entries and schedule-list length.
Downloaded diagnostics also redact known site IDs when they appear inside nested payload values, keys, URLs, endpoint labels, cache state, or error text.
Cloud/system-health diagnostics include endpoint-level payload failure details such as the failing source/endpoint and whether stale cached data is currently being used.
The bounded, redacted `endpoint_failure_history` retains the source, failure reason, HTTP status when available, and retry timing after an optional endpoint recovers. This helps distinguish a recovered cloud failure from a current outage.

Refresh diagnostics include setup/warmup milestones; successful, failed, and cancelled refresh counts; per-stage timing; request queue/network/parsing totals; and operation-scoped cloud-call counts. Session-history diagnostics include cache-state counts for valid, stale-reused, and unavailable entries.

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
