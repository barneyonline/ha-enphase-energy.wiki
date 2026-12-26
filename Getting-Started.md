<img src="images/banners/energy-manager/getting-started.png" alt="Getting started" width="100%">

> **Energy Manager for Enphase** is an independent community integration. Enphase Energy, Inc. does not sponsor, endorse or support it. Enphase and its product names are trademarks of their respective owners.
>
> Screenshots show the development build. Older releases appear as **Enphase Energy**. Your configuration and entity IDs stay the same after the rename.

Use this page for first install, authentication, device-category selection, options, and reconfiguration.

## Contents

- [Quick start](#quick-start)
- [Requirements and compatibility](#requirements-and-compatibility)
- [Installation](#installation)
  - [Home Assistant Marketplace](#home-assistant-marketplace)
  - [Alternative: Manual copy](#alternative-manual-copy)
- [Authentication](#authentication)
  - [Sign in with Enlighten credentials](#sign-in-with-enlighten-credentials)
- [Device selection](#device-selection)
- [Options](#options)
  - [Polling](#polling)
  - [Devices](#devices)
  - [Features](#features)
  - [Notifications](#notifications)
  - [Authentication](#authentication-1)
  - [Advanced](#advanced)
- [Reconfigure](#reconfigure)
- [Removing the integration](#removing-the-integration)
- [Release notes](#release-notes)
- [Related pages](#related-pages)

## Quick start

<img src="images/integration-overview.png" alt="Energy Manager for Enphase integration overview in Home Assistant" width="850">

1. Open [Energy Manager for Enphase in Home Assistant Marketplace](https://my.home-assistant.io/redirect/marketplace_repository/?owner=barneyonline&repository=ha-energy-manager-for-enphase&category=integration).
2. Choose **Install** to open setup.
3. Sign in with your Enlighten credentials and complete MFA if prompted.
4. Select your site, choose the device categories you want enabled, then finish setup.
5. Review [Options](Getting-Started#options) for polling, category toggles, scheduler editors, and credential helpers.

## Requirements and compatibility

- Upgrade to **Home Assistant 2026.12.0 or newer** before installing version 5.8.0 or later. Python 3.14 or newer is required.
- Requires an Enphase Enlighten account.
- Requires cloud connectivity to Enphase services.

## Installation

### Home Assistant Marketplace

Open **Settings → Marketplace** and search for **Energy Manager for Enphase** under **Solar & batteries** or **EV charging**. Choose **Install** for a new installation. If already installed, **Open integration** takes you to the existing setup.

If you cannot find the new name, search for **Enphase Energy** or use the Marketplace link above.

### Alternative: Manual copy

1. Download the versioned integration ZIP (`enphase_ev-v<version>.zip`) from GitHub Releases and extract it.
2. Copy the extracted `custom_components/enphase_ev/` folder into your Home Assistant `config/custom_components/` directory.
3. Restart Home Assistant.
4. Add the integration via Settings -> Devices and Services -> + Add Integration -> **Energy Manager for Enphase**.

## Authentication

### Sign in with Enlighten credentials

| Step | Screenshot |
| --- | --- |
| 1. In Home Assistant, go to Settings -> Devices and Services -> + Add Integration and pick **Energy Manager for Enphase**. | <a href="images/add-integration-select-brand-v5.png" target="_blank" rel="noopener"><img src="images/add-integration-select-brand-v5.png" alt="Add Integration search with Energy Manager for Enphase visible, distinguished from Enphase Envoy if both appear." width="420"></a> |
| 2. Enter the Enlighten email address and password you use at <https://enlighten.enphaseenergy.com/>. | <a href="images/add-integration-login-v5.png" target="_blank" rel="noopener"><img src="images/add-integration-login-v5.png" alt="Energy Manager for Enphase Enlighten login form with email/password fields and Store password for automatic reauthentication; fields empty or redacted. This image is also used for Reconfigure login." width="420"></a> |
| 3. Optional: Enable **Store password for automatic reauthentication** if you want Home Assistant to re-use it for future re-authentication. | <a href="images/add-integration-login-v5.png" target="_blank" rel="noopener"><img src="images/add-integration-login-v5.png" alt="Energy Manager for Enphase Enlighten login form with email/password fields and Store password for automatic reauthentication; fields empty or redacted. This image is also used for Reconfigure login." width="420"></a> |
| 4. If prompted, enter the one-time code from the Enphase MFA challenge (email or SMS); use resend if needed. | <a href="images/add-integration-mfa.png" target="_blank" rel="noopener"><img src="images/add-integration-mfa.png" alt="MFA code prompt" width="420"></a> |
| 5. Optional: Select your site if prompted. The integration automatically continues when it can determine the site from your account. | <a href="images/add-integration-select-site.png" target="_blank" rel="noopener"><img src="images/add-integration-select-site.png" alt="Select site" width="420"></a> |

## Device selection

The integration now uses **category-based** selection instead of per-charger checkboxes.

- **Gateway**: cloud, gateway, meter, and related diagnostics entities.
- **Battery**: battery telemetry and battery/grid control entities (when supported).
- **EV Chargers**: charger entities and charger controls.
- **Heat Pump**: heat-pump status, diagnostics, and usage sensors (when present in inventory).
- **Microinverters**: fleet diagnostics, per-inverter lifetime energy, and optional installer-only Power telemetry (disabled by default).

Notes:

- If you disable **EV Chargers**, the setup behaves like site-only mode.
- `Scan interval (s)` is chosen during this step and shared by enabled categories.

## Options

To open options, go to **Settings -> Devices & services -> Energy Manager for Enphase -> integration entry -> gear icon -> Options**. In v5 the options are split into **Polling**, **Devices**, **Features**, **Notifications**, **Authentication**, **Advanced**, and **Migrate Envoy History**, so saving one page does not overwrite choices on another. Polling and other non-topology changes are applied to the running integration without an entity reload; device/topology changes reload while preserving the last published state. Available fields and device categories depend on the selected site, detected hardware, account permissions, and the APIs Enphase exposes for that account/site.

| Step | Screenshot |
| --- | --- |
| 1. Open the **Energy Manager for Enphase** integration entry and click the site gear icon. | — |
| 2. Choose **Polling**, **Devices**, **Features**, **Notifications**, **Authentication**, **Advanced**, or **Migrate Envoy History**. | <a href="images/options-v5-menu.png" target="_blank" rel="noopener"><img src="images/options-v5-menu.png" alt="Energy Manager for Enphase Options menu with Polling, Devices, Features, Notifications, Authentication, Advanced, and Migrate Envoy history." width="420"></a> |

### Polling

| Field | Default | Allowed values | Effect |
| --- | ---: | --- | --- |
| **Fast poll interval (s)** | 30 seconds | 30–3,600 seconds | Used while a charger is charging or fast/streaming updates are active. |
| **Slow poll interval (s)** | 60 seconds | 60–3,600 seconds | Used while idle. It cannot be lower than the fast interval. |
| **Prefer fast polling while cloud stream active** | On | On/off | Keeps the fast interval while an Enphase cloud stream is active. |
| **API timeout (s)** | 15 seconds | 5–120 seconds | Maximum time allowed for an individual API request. |
| **Session history interval (min)** | 10 minutes | 1–1,440 minutes | Delay between IQ EV Charger session-history requests. |
| **Enable MQTT Readings** | Off | On/off | Sample instantaneous power and charge at the active interval between [Live Power](Live-Power) sessions. |
| **Use 15-minute Power Average** | Off | On/off | Smooth cloud power estimates, including directional battery watts. Changing this setting reloads the integration and starts a new calculation history. |

Shorter intervals increase Enphase cloud request volume and may contribute to rate limiting. If the integration reports `429` responses, retain or increase the defaults and allow its backoff window to complete.

<img src="images/options-polling.png" width="480" alt="Polling intervals, 15-minute power averaging and MQTT settings">

The screenshot shows saved example values, not the defaults in the table.

### Devices

Device categories control whether category-specific entities are created. Available choices depend on site inventory.

| Category | Effect |
| --- | --- |
| **Gateway** | Enables IQ Gateway, meter, system-controller, grid, tariff, and related diagnostic entities when supported. |
| **Battery** | Enables IQ Battery telemetry, schedules, and battery/grid controls when supported. |
| **EV Chargers** | Enables IQ EV Charger entities, controls, sessions, schedules, and device triggers. |
| **Heat Pump** | Enables heat-pump entities when compatible HEMS inventory is present. |
| **Microinverters** | Enables the shared IQ Microinverters device, connectivity/inventory data, and category entities. Per-inverter sensors are controlled separately below. |

<a href="images/options-v5-devices.png" target="_blank" rel="noopener"><img src="images/options-v5-devices.png" alt="Options > Devices showing only device categories and current descriptions, without the old Device Features section or AC Battery." width="420"></a>

### Features

Features are separate from device-category selection in v5. Open **Options -> Features**. The **Device Features** section contains scheduler, pricing, individual lifetime-energy, weather, VPP, and voltage settings; **Advanced Features** contains installer Grid Profile, Microinverter Power, and Export Limit controls.

#### Device Features

| Feature | Default | Effect |
| --- | ---: | --- |
| **Enable EV Charger Scheduler** | On | Exposes the on-device IQ EV Charger schedule editor on supported chargers. |
| **Enable Battery Scheduler** | On | Exposes IQ Battery schedule editors, schedule inventory sensors, and related actions on supported sites. Turning it off removes the CFG, DTG, RBD, and summary sensors from the entity registry. |
| **Enable Directional Battery Energy** | On | Adds four IQ Battery lifetime kWh sensors for the [Energy Dashboard](Energy-Dashboard). |
| **Enable Directional Battery Power** | Off | Adds watt estimates for the same four directions. |
| **Enable Pricing Edits** | On | Exposes editable import/export tariff-rate number entities when Enphase returns writable tariff locators. Read-only tariff sensors and `enphase_ev.update_tariff` are independent. |
| **Enable weather** | Off | Fetches authenticated current site weather and creates a weather entity only when the endpoint is available and returns a valid temperature. Turning the option off removes a weather entity previously created by the integration. |
| **Enable VPP events** | Off | For enrolled sites, fetches read-only VPP/ELRP events and creates a **VPP Events** calendar plus five next-event sensors on the Enphase Cloud device. No VPP service requests are made while disabled. |
| **Enable Microinverter Lifetime Energy** | Off | Creates all supported per-microinverter lifetime-production sensors. |
| **EV Charger nominal voltage (V)** | Site/locale-derived | Fallback for estimated charger power only when live voltage is unavailable. It does not replace live readings and should match the site's actual supply. |

<img src="images/device-features-v58.jpg" width="480" alt="Device Features with both directional battery options enabled">

The screenshot shows example saved selections. Use the table above for defaults.

Existing saved feature choices are preserved on upgrade. Disabling an individual microinverter feature removes that family of individual entities; array and capacity sensors have independent discovery. The table lists defaults for new/unsaved choices.

#### Advanced Features

| Feature | Default | Effect |
| --- | ---: | --- |
| **Enable Installer Grid Profile Controls** | Off | Enables Grid Profile discovery/monitoring and installer catalog/actions. Disabled entries make no Grid Profile requests. Installer access is still required for catalogs and writes; owner accounts may receive a read-only label when enabled. Upgrades preserve the option for entries with an existing Current Grid Profile entity. |
| **Enable Microinverter Power** | Off | Creates per-microinverter parameter telemetry only when installer-level telemetry is available. |
| **Enable Export Limit Controls** | Off | Enables installer-only Export Limit monitoring, an IQ Gateway selector, guided configuration, and actions. Requires supported gateway settings. See [Export Limit](Export-Limit). |

<a href="images/options-v5-features-advanced.png" target="_blank" rel="noopener"><img src="images/options-v5-features-advanced.png" alt="Advanced Features with example saved selections. Export Limit and Installer Grid Profile are enabled here; all three feature defaults are off." width="420"></a>

These two installer features are enabled in the example screenshot. All three default off.

### Notifications

- **Enable degraded service repairs** is off by default. When enabled, it creates Repairs for optional degraded services such as scheduler, session history, site energy, charger authentication settings, and HEMS authentication. Turning it off clears and suppresses those optional Repairs only.
- **Enable System Event Repair Notifications** is off by default. When enabled, authoritative active Enphase standing alarms create Repairs; they clear when the standing alarm clears or recovery is confirmed.

- **Enable Descriptive Activity Entries** is off by default. It adds localized descriptions alongside normal Activity entries when reported conditions change. See [Activity](Activity).

The two Repair switches affect Repair creation only. System Health, diagnostic attributes, endpoint backoff/recovery, read-only System Dashboard event collection, and the supported System Events diagnostic Problem sensor continue to operate. Critical authentication, cloud-connectivity, DNS, and rate-limit Repairs are not disabled.

<a href="images/options-v5-notifications.png" target="_blank" rel="noopener"><img src="images/options-v5-notifications.png" alt="Notifications form showing all three switches, including Enable Descriptive Activity Entries and independent Repair settings." width="420"></a>

### Authentication

- **Start reauthentication** opens the login flow without removing the integration entry and refreshes its credentials/tokens.
- **Forget stored password** removes the saved password and disables automatic password-based credential refresh. It does not remove the integration entry.

Remembering the password is optional. Do not repeatedly start reauthentication while Enphase reports an authentication block; wait until the Repair's `blocked_until` time because repeated attempts can extend the lockout.

<a href="images/options-v5-authentication.png" target="_blank" rel="noopener"><img src="images/options-v5-authentication.png" alt="Authentication form showing Start Reauthentication and Forget Stored Password with current descriptions." width="420"></a>

### Advanced

Installer-only Enphase features require additional account permissions. If you own or are authorised to service the site, see [Requesting Enphase installer access](Installer-Access) for the current training, certification, and Enphase Support request process. Enphase makes the final access decision, and requirements vary by region and product.

- **Grid Mode** starts a guided control workflow. It refreshes eligibility, shows the current mode, requests one OTP after a different mode is selected, requires the OTP and explicit confirmation, revalidates eligibility, and reports when Enphase accepts the request. The read-only Grid Mode sensor remains available independently and observes the physical result.
- **Grid Profile Control** requires **Features → Advanced Features → Enable Installer Grid Profile Controls** (off by default). Enphase checks access to the country-specific catalog and confirmed changes. A verified Settings label can remain readable during an Activation outage. See [Grid Profile Control](Grid-Profile-Control).

- **Export Limit** requires **Features -> Advanced Features -> Enable Export Limit Controls**, installer access, and a supported single current gateway. It stages and confirms zero/nonzero limits or disabling, and saves selector defaults separately. See [Export Limit](Export-Limit).

See [Grid Control OTP Workflow](Grid-Control-OTP), [Grid Profile Control](Grid-Profile-Control), [IQ Gateway Device](IQ-Gateway), and [Requesting Enphase Installer Access](Installer-Access).

## Reconfigure

- Reconfigure updates same-site setup selections without removing the integration.
- Go to Settings -> Devices and Services -> Integrations -> **Energy Manager for Enphase** -> Reconfigure.

| Step | Screenshot |
| --- | --- |
| 1. Open **Reconfigure** and complete the Enlighten login step for the existing site. | <a href="images/add-integration-login-v5.png" target="_blank" rel="noopener"><img src="images/add-integration-login-v5.png" alt="Energy Manager for Enphase Enlighten login form with email/password fields and Store password for automatic reauthentication; fields empty or redacted. This image is also used for Reconfigure login." width="420"></a> |
| 2. Review device categories and scan interval for the current site, then submit. | — |

- Reconfigure remains bound to the original site; to move to another site/account, remove and add a new integration entry.
- **Gateway**, **Battery**, **EV Chargers**, **Heat Pump**, **Microinverters**: Enable or disable device categories for the current site. Available categories depend on what the site reports.
- **Scan interval (s)**: Set the shared cloud polling interval for the enabled categories.

## Removing the integration

- Go to Settings -> Devices and Services -> Integrations.
- Locate **Energy Manager for Enphase** and choose Delete to remove the integration and its devices/entities.
- For a Marketplace installation, manage the installed integration from **Settings → Marketplace**.

## Release notes

- GitHub Releases: <https://github.com/barneyonline/ha-energy-manager-for-enphase/releases>
- Changelog: <https://github.com/barneyonline/ha-energy-manager-for-enphase/blob/main/CHANGELOG.md>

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
