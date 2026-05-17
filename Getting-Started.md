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

- Minimum supported Home Assistant version: 2026.3.0.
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
- **Microinverters**: microinverter diagnostics and per-inverter lifetime energy sensors.

Notes:

- If you disable **EV Chargers**, the setup behaves like site-only mode.
- `Scan interval (s)` is chosen during this step and shared by enabled categories.

![Select device categories](images/add-integration-select-device-categories.png)

## Options

To open options, go to Settings -> Devices and Services -> **Enphase Energy**, open the integration entry, click the gear icon for the site, then select **Settings**.

| Step | Screenshot |
| --- | --- |
| 1. Open the **Enphase Energy** integration entry and click the site gear icon. | <a href="images/integration-entry.png" target="_blank" rel="noopener"><img src="images/integration-entry.png" alt="Enphase Energy integration entry with site gear icon" width="360"></a> |
| 2. Select **Settings** from the options dialog. | <a href="images/envoy-migration-options.png" target="_blank" rel="noopener"><img src="images/envoy-migration-options.png" alt="Enphase Energy options dialog with Settings" width="360"></a> |

- **Gateway**, **Battery**, **AC Battery**, **EV Chargers**, **Heat Pump**, **Microinverters**: Enable or disable device categories after setup.
- **Fast poll interval (s)** and **Slow poll interval (s)**: Configure fast (charging/streaming) and slow (idle) polling intervals.
- **Prefer fast polling while cloud stream active**: Prefer fast polling while cloud stream is active.
- **API timeout (s)**: Request timeout in seconds.
- **Nominal voltage (V)**: Fallback for EV charger power estimation.
- **Session history interval (min)**: Minutes between cloud session-history fetches.
- **Enable EV Charger Scheduler**: Expose the on-device charger schedule editor (`Schedule`, weekday switches, start/end time, refresh/save/delete) on supported chargers (see [Scheduler support](Using-the-Integration#scheduler-support)).
- **Enable Battery Scheduler**: Expose battery schedule editor entities, battery schedule summary sensors, and battery schedule services on supported battery sites (see [Battery Scheduler](Battery-Scheduler)).
- **Enable degraded service repairs**: Raise Home Assistant Repairs issues when optional Enphase services such as scheduler, session history, site energy, charger auth settings, or HEMS auth are degraded. Turn this off if you prefer to monitor those states through System Health and diagnostics instead of Repair notifications.
- **Start reauthentication** and **Forget stored password**: Refresh credentials or remove the stored password.

| View | Screenshot |
| --- | --- |
| Polling, timeout, and voltage settings | <a href="images/options-top.png" target="_blank" rel="noopener"><img src="images/options-top.png" alt="Options dialog showing polling and voltage settings" width="360"></a> |
| Category toggles and scheduler options | <a href="images/options-bottom.png" target="_blank" rel="noopener"><img src="images/options-bottom.png" alt="Options dialog showing category toggles and scheduler options" width="360"></a> |
| Scheduler support enabled | <a href="images/options-scheduler-enabled.png" target="_blank" rel="noopener"><img src="images/options-scheduler-enabled.png" alt="Scheduler support enabled" width="360"></a> |
| Options saved successfully | <a href="images/options-saved-success.png" target="_blank" rel="noopener"><img src="images/options-saved-success.png" alt="Options saved successfully" width="360"></a> |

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
8. If upgrading to `v3.0.0` or later, confirm Home Assistant is already on `2026.3.0` or newer.
9. If upgrading to `v2.7.5` or later, enable the new **AC Battery** category when it appears for supported sites and review the new AC Battery device/entities.
10. If upgrading to `v2.8.0` or later, review integration options and enable **EV Charger Scheduler** and **Battery Scheduler** separately as needed; charger schedule editing now uses an on-device editor instead of Home Assistant schedule helpers, and battery schedule editing uses a shared editor on the battery device instead of separate create/edit entity sets.
11. If upgrading to `v3.0.0` or later, review tariff entities on the IQ Gateway device and any automations that call OCPP trigger messages; advanced trigger messages now require explicit confirmation.
12. Review release notes for additional breaking changes.

If you need to roll back:

| Step | Screenshot |
| --- | --- |
| 1. Open the integration in HACS and select Redownload. | <a href="images/hacs-rollback-version-dropdown.png" target="_blank" rel="noopener"><img src="images/hacs-rollback-version-dropdown.png" alt="HACS Redownload dialog showing the Need a different version dropdown" width="420"></a> |
| 2. Expand the Need a different version? section, choose a previous release from the dropdown, then restart Home Assistant. | <a href="images/hacs-rollback-version-dropdown.png" target="_blank" rel="noopener"><img src="images/hacs-rollback-version-dropdown.png" alt="HACS version dropdown" width="420"></a> |

## Related pages

- [Using the Integration](Using-the-Integration)
- [Troubleshooting and Support](Troubleshooting-and-Support)
