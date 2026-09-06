<img src="images/banners/getting-started.svg" alt="Getting Started banner" width="100%">

Use this page for first install, authentication, device-category selection, options, reconfigure, and upgrade notes.

## Contents

- [Quick start](#quick-start)
- [Requirements and compatibility](#requirements-and-compatibility)
- [Installation](#installation)
- [Authentication](#authentication)
- [Device selection](#device-selection)
- [Options](#options)
- [Reconfigure](#reconfigure)
- [Removing the integration](#removing-the-integration)
- [Release notes and upgrading](#release-notes-and-upgrading)
- [Related pages](#related-pages)

## Quick start

1. Install via HACS: open Integrations, search for **Enphase Energy**, and download it.
2. Restart Home Assistant.
3. Add the integration and sign in with your Enlighten credentials.
4. Select your site, choose the device categories you want enabled, then finish setup.
5. Review [Options](Getting-Started#options) for polling, category toggles, scheduler editors, and credential helpers.

## Requirements and compatibility

- Minimum supported Home Assistant version: **2026.8.0** for v4.3.0 and later. Upgrade Home Assistant before installing v4.3.0.
- Requires an Enphase Enlighten account.
- Requires cloud connectivity to Enphase services.

## Installation

### Recommended: HACS

| Step | Screenshot |
| --- | --- |
| 1. In Home Assistant, open HACS -> Integrations and search for **Enphase Energy**. | <a href="images/hacs-search.png" target="_blank" rel="noopener"><img src="images/hacs-search.png" alt="HACS search results showing the integration" width="420"></a> |
| 2. Open the integration listing. | <a href="images/hacs-repo-page.png" target="_blank" rel="noopener"><img src="images/hacs-repo-page.png" alt="HACS integration page" width="420"></a> |
| 3. Click Download/Install. | <a href="images/hacs-download-dialog.png" target="_blank" rel="noopener"><img src="images/hacs-download-dialog.png" alt="HACS download dialog" width="420"></a> |
| 4. Restart Home Assistant when HACS prompts you. | <a href="images/hacs-restart-required-list.png" target="_blank" rel="noopener"><img src="images/hacs-restart-required-list.png" alt="HACS restart required repair card" width="420"></a> |
| 5. Confirm the restart, then go to Settings -> Devices and Services -> + Add Integration -> **Enphase Energy** and follow the prompts. | <a href="images/hacs-restart-required-modal.png" target="_blank" rel="noopener"><img src="images/hacs-restart-required-modal.png" alt="HACS restart required dialog" width="420"></a> |

### Alternative: Manual copy

1. Download the latest release asset (`enphase_ev.zip`) from GitHub Releases and extract it.
2. Copy the extracted `custom_components/enphase_ev/` folder into your Home Assistant `config/custom_components/` directory.
3. Restart Home Assistant.
4. Add the integration via Settings -> Devices and Services -> + Add Integration -> **Enphase Energy**.

## Authentication

### Sign in with Enlighten credentials

| Step | Screenshot |
| --- | --- |
| 1. In Home Assistant, go to Settings -> Devices and Services -> + Add Integration and pick **Enphase Energy**. | <a href="images/add-integration-select-brand.png" target="_blank" rel="noopener"><img src="images/add-integration-select-brand.png" alt="Add integration selection" width="420"></a> |
| 2. Enter the Enlighten email address and password you use at <https://enlighten.enphaseenergy.com/>. | <a href="images/add-integration-login.png" target="_blank" rel="noopener"><img src="images/add-integration-login.png" alt="Enlighten login screen" width="420"></a> |
| 3. Optional: Enable Remember password if you want Home Assistant to re-use it for future re-authentication. | <a href="images/add-integration-login.png" target="_blank" rel="noopener"><img src="images/add-integration-login.png" alt="Enlighten login screen showing Remember password" width="420"></a> |
| 4. If prompted, enter the one-time code from the Enphase MFA challenge (email or SMS); use resend if needed. | <a href="images/add-integration-mfa.png" target="_blank" rel="noopener"><img src="images/add-integration-mfa.png" alt="MFA code prompt" width="420"></a> |
| 5. Optional: Select your site if prompted. The integration automatically continues when it can determine the site from your account. | <a href="images/add-integration-select-site.png" target="_blank" rel="noopener"><img src="images/add-integration-select-site.png" alt="Select site" width="420"></a> |

## Device selection

The integration now uses **category-based** selection instead of per-charger checkboxes.

- **Gateway**: cloud, gateway, meter, and related diagnostics entities.
- **Battery**: battery telemetry and battery/grid control entities (when supported).
- **AC Battery**: beta AC Battery telemetry plus sleep-mode controls when the site reports `BatteryConfig.hasAcb=true`.
- **EV Chargers**: charger entities and charger controls.
- **Heat Pump**: heat-pump status, diagnostics, and usage sensors (when present in inventory).
- **Microinverters**: fleet diagnostics, per-inverter lifetime energy, and optional installer-only Power telemetry (disabled by default).

Notes:

- If you disable **EV Chargers**, the setup behaves like site-only mode.
- `Scan interval (s)` is chosen during this step and shared by enabled categories.

![Select device categories](images/add-integration-select-device-categories.png)

## Options

To open options, go to **Settings -> Devices & services -> Enphase Energy -> integration entry -> gear icon -> Options**. In v4 the options are split into **Polling**, **Devices**, **Notifications**, **Authentication**, **Advanced**, and **Migrate Envoy History**, so saving one page does not overwrite choices on another. Polling and other non-topology changes are applied to the running integration without an entity reload; device/topology changes reload while preserving the last published state. Available fields and device categories depend on the selected site, detected hardware, account permissions, and the APIs Enphase exposes for that account/site.

| Step | Screenshot |
| --- | --- |
| 1. Open the **Enphase Energy** integration entry and click the site gear icon. | <a href="images/integration-entry.png" target="_blank" rel="noopener"><img src="images/integration-entry.png" alt="Enphase Energy integration entry with site gear icon" width="360"></a> |
| 2. Choose **Polling**, **Devices**, **Notifications**, **Authentication**, **Advanced**, or **Migrate Envoy History**. | <a href="images/options-v4-menu.png" target="_blank" rel="noopener"><img src="images/options-v4-menu.png" alt="Enphase Energy v4 options menu" width="360"></a> |

### Polling

| Field | Default | Allowed values | Effect |
| --- | ---: | --- | --- |
| **Fast poll interval (s)** | 30 seconds | 30–3,600 seconds | Used while a charger is charging or fast/streaming updates are active. |
| **Slow poll interval (s)** | 60 seconds | 60–3,600 seconds | Used while idle. It cannot be lower than the fast interval. |
| **Prefer fast polling while cloud stream active** | On | On/off | Keeps the fast interval while an Enphase cloud stream is active. |
| **API timeout (s)** | 15 seconds | 5–120 seconds | Maximum time allowed for an individual API request. |
| **Session history interval (min)** | 10 minutes | 1–1,440 minutes | Delay between IQ EV Charger session-history requests. |

Shorter intervals increase Enphase cloud request volume and may contribute to rate limiting. If the integration reports `429` responses, retain or increase the defaults and allow its backoff window to complete.

![Polling options](images/options-v4-polling.png)

### Devices

Device categories control whether category-specific entities are created. Available choices depend on site inventory.

| Category | Effect |
| --- | --- |
| **Gateway** | Enables IQ Gateway, meter, system-controller, grid, tariff, and related diagnostic entities when supported. |
| **Battery** | Enables IQ Battery telemetry, schedules, and battery/grid controls when supported. |
| **AC Battery** | Enables legacy AC Battery telemetry and sleep controls. Shown only when supported or previously selected. |
| **EV Chargers** | Enables IQ EV Charger entities, controls, sessions, schedules, and device triggers. |
| **Heat Pump** | Enables heat-pump entities when compatible HEMS inventory is present. |
| **Microinverters** | Enables the shared IQ Microinverters device, connectivity/inventory data, and category entities. Per-inverter sensors are controlled separately below. |

#### Device Features

| Feature | Default | Effect |
| --- | ---: | --- |
| **Enable EV Charger Scheduler** | On | Exposes the on-device IQ EV Charger schedule editor on supported chargers. |
| **Enable Battery Scheduler** | On | Exposes IQ Battery schedule editors, schedule inventory sensors, and related actions on supported sites. Turning it off removes the CFG, DTG, RBD, and summary sensors from the entity registry. |
| **Enable Pricing Edits** | On | Exposes editable import/export tariff-rate number entities when Enphase returns writable tariff locators. Read-only tariff sensors and `enphase_ev.update_tariff` are independent. |
| **Enable installer Grid Profile controls** | Off | Enables Grid Profile discovery/monitoring and installer catalog/actions. Disabled entries make no Grid Profile requests. Installer access is still required for catalogs and writes; owner accounts may receive a read-only label when enabled. Upgrades preserve the option for entries with an existing Current Grid Profile entity. |
| **Enable weather** | Off | Fetches authenticated current site weather and creates a weather entity only when the endpoint is available and returns a valid temperature. Turning the option off removes a weather entity previously created by the integration. |
| **Enable VPP events** | Off | For enrolled sites, fetches read-only VPP/ELRP events and creates a **VPP Events** calendar plus five next-event sensors on the Enphase Cloud device. No VPP service requests are made while disabled. |
| **Enable Microinverter Lifetime Energy** | On | Creates all supported per-microinverter lifetime-production sensors. |
| **Enable Microinverter Power** | Off | Creates per-microinverter parameter telemetry only when installer-level telemetry is available. |
| **EV Charger nominal voltage (V)** | Site/locale-derived | Fallback for estimated charger power only when live voltage is unavailable. It does not replace live readings and should match the site's actual supply. |

![Device Features options including installer Grid Profile controls, VPP events, and microinverter features](images/options-v4-devices.png)

The screenshot shows example selections; the table above lists the defaults.

### Notifications

- **Enable degraded service repairs** is off by default. When enabled, it creates Repairs for optional degraded services such as scheduler, session history, site energy, charger authentication settings, and HEMS authentication. Turning it off clears and suppresses those optional Repairs only.
- **Enable System Event Repair Notifications** is off by default. When enabled, authoritative active Enphase standing alarms create Repairs; they clear when the standing alarm clears or recovery is confirmed.

Both switches affect Repair creation only. System Health, diagnostic attributes, endpoint backoff/recovery, read-only System Dashboard event collection, and the supported Active System Events diagnostic Problem sensor continue to operate. Critical authentication, cloud-connectivity, DNS, and rate-limit Repairs are not disabled.

![Notification options](images/options-v4-notifications.png)

### Authentication

- **Start reauthentication** opens the login flow without removing the integration entry and refreshes its credentials/tokens.
- **Forget stored password** removes the saved password and disables automatic password-based credential refresh. It does not remove the integration entry.

Remembering the password is optional. Do not repeatedly start reauthentication while Enphase reports an authentication block; wait until the Repair's `blocked_until` time because repeated attempts can extend the lockout.

![Authentication options](images/options-v4-authentication.png)

### Advanced

Installer-only Enphase features require additional account permissions. If you own or are authorised to service the site, see [Requesting Enphase installer access](Installer-Access) for the current training, certification, and Enphase Support request process. Enphase makes the final access decision, and requirements vary by region and product.

- **Grid Mode** starts a guided control workflow. It refreshes eligibility, shows the current mode, requests one OTP after a different mode is selected, requires the OTP and explicit confirmation, revalidates eligibility, and reports when Enphase accepts the request. The read-only Grid Mode sensor remains available independently and observes the physical result.
- **Grid Profile Control** requires **Options -> Devices -> Device Features -> Enable installer Grid Profile controls** first (off by default), confirmed installer-level Activation access, and at least one country-scoped region. It stages country/region-valid profiles and requires a separate apply confirmation. Owner accounts may still receive the read-only **Grid Profile** sensor even though this control workflow is absent.

See [Grid Control OTP Workflow](Grid-Control-OTP), [Grid Profile Control](Grid-Profile-Control), [IQ Gateway Device](IQ-Gateway), and [Requesting Enphase Installer Access](Installer-Access).

![Advanced options](images/options-v4-advanced.png)

## Reconfigure

- Reconfigure updates same-site setup selections without removing the integration.
- Go to Settings -> Devices and Services -> Integrations -> **Enphase Energy** -> Reconfigure.

| Step | Screenshot |
| --- | --- |
| 1. Open **Reconfigure** to update device categories and scan interval for the current site. | <a href="images/reconfigure-options.png" target="_blank" rel="noopener"><img src="images/reconfigure-options.png" alt="Reconfigure options" width="420"></a> |

- Reconfigure remains bound to the original site; to move to another site/account, remove and add a new integration entry.
- **Gateway**, **Battery**, **AC Battery**, **EV Chargers**, **Heat Pump**, **Microinverters**: Enable or disable device categories for the current site. Available categories depend on what the site reports.
- **Scan interval (s)**: Set the shared cloud polling interval for the enabled categories.

## Removing the integration

- Go to Settings -> Devices and Services -> Integrations.
- Locate **Enphase Energy** and choose Delete to remove the integration and its devices/entities.
- If installed via HACS, you can also remove the repository entry from HACS after removal.

## Release notes and upgrading

### Release notes

- GitHub Releases: <https://github.com/barneyonline/ha-enphase-energy/releases>
- Changelog: <https://github.com/barneyonline/ha-enphase-energy/blob/main/CHANGELOG.md>

### Upgrading

1. Update the integration in HACS.
2. Restart Home Assistant.
3. Confirm automation targets and category selections after the restart.
4. If upgrading from `v2.3.4` or earlier, replace any old split grid-power usage with `Current Grid Power`.
5. If upgrading to `v2.4.0` or later, use `Current Production Power` instead of `Current Power Consumption` in older cloud live-power docs/cards.
6. If upgrading to `v2.4.0` or later, review heat-pump cards and automations: runtime activity now lives on `Heat Pump Runtime Status`, and the legacy `Heat Pump SG-Ready Gateway` entity was removed.
7. If upgrading to `v2.5.0` or later, review battery cards and automations: per-battery `Status` now reports runtime state, and the legacy battery inventory / battery active-microinverters sensors were removed.
8. If upgrading to `v3.0.0`, confirm Home Assistant is already on `2026.3.0` or newer. v4.0–v4.2 require Home Assistant `2026.6.0` or newer; v4.3.0 raises the minimum to `2026.8.0`.
9. If upgrading to `v2.7.5` or later, enable the new **AC Battery** category when it appears for supported sites and review the new AC Battery device/entities.
10. If upgrading to `v2.8.0` or later, review integration options and enable **EV Charger Scheduler** and **Battery Scheduler** separately as needed; charger schedule editing now uses an on-device editor instead of Home Assistant schedule helpers, and battery schedule editing uses a shared editor on the battery device instead of separate create/edit entity sets.
11. If upgrading to `v3.0.0` or later, review tariff entities on the IQ Gateway device and any automations that call OCPP trigger messages; advanced trigger messages now require explicit confirmation.
12. If upgrading to `v4.0.0b1` or later, review the following breaking and opt-in changes:
    - Optional degraded-service Repairs and System Event Repairs default off; enable them under **Options -> Notifications** if wanted.
    - Manual grid-mode controls initially became opt-in under **Options -> Advanced -> Grid Mode**. This b1 behavior is superseded by the guided workflow introduced in PR #789, described below.
    - Battery CFG, DTG, RBD, and summary schedule sensors now exist only while **Enable Battery Scheduler** is on.
    - IQ EV Charger Power and Last Reported no longer publish internal calculation or stable device metadata attributes. IQ Battery charge and microinverter lifetime-energy entities no longer publish high-cardinality device metadata; use integration diagnostics for full payloads.
    - Editable tariff numbers are controlled by **Enable Pricing Edits**. The option defaults on and does not affect read-only tariff sensors or `enphase_ev.update_tariff`.
    - Per-inverter Telemetry entities are now named **Power**, remain disabled by default, and appear in Sensors rather than Diagnostic without changing entity registry identities.
13. If upgrading to `v4.0.0b2` or later, note the following non-breaking additions and reliability changes:
    - The Enphase Cloud device can expose a new **System Event History** calendar from the homeowner event feed. It is created after that endpoint first succeeds and does not require installer-only System Dashboard access.
    - Isolated empty IQ EV Charger status responses now preserve charger entities and their last good state while the integration awaits repeated absence and inventory confirmation.
    - Turning **Enable weather** off now removes an existing Enphase site weather entity.
    - Active System Events excludes rows explicitly classified as informational without changing its standing-alarm and high-impact Problem threshold.
14. If upgrading to PR `#789` or a later release containing it, review the intentionally breaking Grid Mode changes:
    - **Configure -> Advanced -> Grid Mode** now runs a guided, OTP-confirmed workflow; there is no persistent enable option.
    - Config-entry migration removes the retired **Grid Control Status** sensor, **Request Grid Toggle OTP** button, and saved `grid_toggle_enabled` option. The read-only **Grid Mode** sensor remains.
    - `enphase_ev.request_grid_toggle_otp` and `enphase_ev.set_grid_mode` are admin-only and require `config_entry_id`. Update scripts, automations, and dashboards that use a device/entity target or `site_id`.
    - Re-import or update the bundled Grid Mode blueprints. They now select an Enphase config entry; the script blueprint uses separate **Request OTP** and **Apply Grid Mode** operations.
    - The Grid Mode sensor no longer exposes `grid_control_supported` or `grid_toggle_allowed`; eligibility is refreshed and displayed only while the workflow or advanced actions run.
15. If upgrading from `v4.0.0` to `v4.2.1`, note the following additions and fixes:
    - `v4.0.1` and `v4.0.2` improve Options state preservation and Activation authentication. Disabling the Heat Pump category also stops recurring HEMS inventory/runtime polling.
    - `v4.1.0` adds the capability-gated **PowerMatch** switch on supported IQ Battery sites. Use `v4.2.1` or later: it sends the first-party PowerMatch write payload required by Enphase.
    - `v4.1.1` fixes battery and per-microinverter entities that could remain unavailable after delayed cloud warmup.
    - `v4.2.0` adds default-off VPP/ELRP event monitoring, owner-readable Grid Profile state, control-only DTG windows, complete grid-export totals, and battery LED status `7` as **Error**.
    - **Site Grid Export** now includes solar-to-grid, battery-to-grid, and generator-to-grid energy. The integration preserves existing Energy Dashboard statistics continuity when it first adopts the expanded total.
16. If upgrading from `v4.2.1` through `v4.3.0`, review these changes:
    - **v4.2.2:** adds **Current Power Consumption**, a default-enabled, non-negative average from consecutive consumption-energy buckets. This is a new consumption sensor; keep **Current Production Power** for solar generation.
    - **v4.2.3:** adds the default-off **Enable installer Grid Profile controls** Device Features option. Existing Current Grid Profile entities preserve prior use during migration. Otherwise enable the option before expecting profile monitoring or controls. Installer telemetry now polls no more than every 15 minutes, and optional rate limits have independent backoff. Zero-only consumption payloads no longer reset established lifetime totals.
    - **v4.2.4:** restricts credential-backed charging, reauthentication, live-stream, schedule-write, tariff-update, and Grid Profile apply actions to Home Assistant administrators. Review dashboards and scripts invoked by non-admin users against the [action permissions](Using-the-Integration#action-permissions). Exported diagnostics also redact inverter/device identifiers and identifier-keyed maps.
    - **v4.2.5–v4.2.7:** correct non-English terminology, fix Home Assistant 2026.9 device cleanup, and fix stale battery-profile cancellation when Enphase reports the request was already processed.
    - **v4.3.0:** requires **Home Assistant 2026.8.0 or newer**. Entity, device, area, floor, and label action targets resolve correctly; live-stream targets select the owning site. Grid Mode actions still require `config_entry_id`.
    - **v4.3.0:** improves automatic reauthentication, setup/reload cleanup, preservation of current charger state and user options, incomplete-inventory handling, and sensor statistics. Instantaneous site data expires after a 15-minute core outage; battery and heat-pump measurements expire after 30 minutes without a successful family update. Historical energy totals remain available. Current-power and VPP data retain their own freshness rules.
17. Review the [release changelog](https://github.com/barneyonline/ha-enphase-energy/blob/v4.3.0/CHANGELOG.md) for the complete changes.

If you need to roll back:

| Step | Screenshot |
| --- | --- |
| 1. Open the integration in HACS and select Redownload. | <a href="images/hacs-rollback-version-dropdown.png" target="_blank" rel="noopener"><img src="images/hacs-rollback-version-dropdown.png" alt="HACS Redownload dialog showing the Need a different version dropdown" width="420"></a> |
| 2. Expand the Need a different version? section, choose a previous release from the dropdown, then restart Home Assistant. | <a href="images/hacs-rollback-version-dropdown.png" target="_blank" rel="noopener"><img src="images/hacs-rollback-version-dropdown.png" alt="HACS version dropdown" width="420"></a> |

## Related pages

- [Using the Integration](Using-the-Integration)
- [Grid Profile Control](Grid-Profile-Control)
- [Grid Control OTP Workflow](Grid-Control-OTP)
- [IQ Gateway pricing edits](IQ-Gateway#tariff-entities)
- [IQ Microinverters Device](IQ-Microinverters#feature-controls)
- [IQ EV Charger device triggers](Automation-Examples#iq-ev-charger-device-triggers)
- [Enphase Cloud weather](Enphase-Cloud#weather)
- [Envoy History Migration](Envoy-History-Migration)
- [Requesting Enphase Installer Access](Installer-Access)
- [Troubleshooting and Support](Troubleshooting-and-Support)
