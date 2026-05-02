# Getting Started

## Quick start

1. Install via HACS: open Integrations, search for **Enphase Energy**, and download it.
2. Restart Home Assistant.
3. Add the integration and sign in with your Enlighten credentials.
4. Select your site, choose device categories (Gateway, Battery, AC Battery when supported, EV Chargers, Heat Pump, Microinverters), then finish setup.
5. Review [Options](Getting-Started#options) for polling, category toggles, scheduler editor options, and diagnostics behavior.

## Requirements and compatibility

### Home Assistant

- Minimum supported Home Assistant version: 2026.3.0.
- Integration type: cloud polling.

### Account and connectivity

- Requires an Enphase Enlighten account.
- Cloud connectivity is required; local-only endpoints are not available to owner accounts.

### Supported device categories

- Gateway diagnostics, meter entities, and IQ Energy Router diagnostics when exposed by inventory/HEMS data.
- Battery entities and controls when battery hardware/capabilities exist.
- AC Battery sensors and sleep-mode controls when the site reports AC Battery support.
- EV charger entities and controls.
- Heat-pump runtime, connectivity, SG-Ready, power, and usage sensors when dedicated HEMS inventory/runtime data exposes heat-pump members.
- Microinverter entities when enabled.

### Known limitations

- Local EV endpoints currently require installer role access. See [Future local path](Technical-Research-Notes#future-local-path).

## Installation

### Recommended: HACS

1. In Home Assistant, open HACS -> Integrations.
2. Search for **Enphase Energy**.
3. Open the integration listing and click Download/Install.
4. Restart Home Assistant.
5. Go to Settings -> Devices and Services -> + Add Integration -> **Enphase Energy** and follow the prompts.

![HACS search results showing the integration](images/hacs-search.png)
![HACS integration page](images/hacs-repo-page.png)
![HACS download dialog](images/hacs-download-dialog.png)
![HACS restart required repair card](images/hacs-restart-required-list.png)
![HACS restart required dialog](images/hacs-restart-required-modal.png)

### Alternative: Manual copy

1. Download the latest release asset (`enphase_ev.zip`) from GitHub Releases and extract it.
2. Copy the extracted `custom_components/enphase_ev/` folder into your Home Assistant `config/custom_components/` directory.
3. Restart Home Assistant.
4. Add the integration via Settings -> Devices and Services -> + Add Integration -> **Enphase Energy**.

## Authentication

### Preferred: Sign in with Enlighten credentials

1. In Home Assistant, go to Settings -> Devices and Services -> + Add Integration and pick **Enphase Energy**.
2. Enter the Enlighten email address and password you use at <https://enlighten.enphaseenergy.com/>.
3. Optional: Enable Remember password if you want Home Assistant to re-use it for future re-authentication.
4. If prompted, enter the one-time code from the Enphase MFA challenge (email or SMS); use resend if needed.
5. Select your site and continue to device-category selection.

![Add integration selection](images/add-integration-select-brand.png)
![Enlighten login screen](images/add-integration-login.png)
![MFA code prompt](images/add-integration-mfa.png)
![Select site](images/add-integration-select-site.png)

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
- **AC Battery** only appears as a selectable category when the site reports support.
- `Scan interval (s)` is chosen during this step and shared by enabled categories.
- For the full device-model and migration behavior, see [Device Model and Migration](Device-Model-and-Migration).

![Select device categories](images/add-integration-select-device-categories.png)

## Options

- Device category toggles: Enable or disable Gateway/Battery/AC Battery/EV Chargers/Heat Pump/Microinverters after setup.
- Fast/slow polling: Configure fast (charging/streaming) and slow (idle) intervals.
- Session history interval: Minutes between cloud session-history fetches.
- API timeout: Request timeout in seconds.
- Nominal voltage: Fallback for EV charger power estimation.
- Fast while streaming: Prefer fast polling while cloud stream is active.
- EV charger scheduler: Toggle **Enable EV Charger Scheduler** to expose the on-device charger schedule editor (`Schedule`, weekday switches, start/end time, refresh/save/delete) on supported chargers (see [EV charger usage](Using-the-Integration#ev-charger-usage)).
- Battery scheduler: Toggle **Enable Battery Scheduler** to expose battery schedule editor entities, battery schedule summary sensors, and battery schedule services on supported battery sites (see [Battery and Grid Controls](Battery-and-Grid-Controls)).
- Reauthentication helpers: Start reauthentication and forget stored password.

![Options dialog (polling and voltage)](images/options-top.png)
![Options dialog (category toggles and scheduler)](images/options-bottom.png)
![Scheduler support enabled](images/options-scheduler-enabled.png)
![Options saved successfully](images/options-saved-success.png)

## Reconfigure

- Reconfigure updates category selection and credentials without removing the integration.
- Go to Settings -> Devices and Services -> Integrations -> **Enphase Energy** -> Reconfigure, then sign in again.
- Reconfigure remains bound to the original site; to move to another site/account, remove and add a new integration entry.
- Entry titles are normalized to `Site: <site_id>`.
- For full migration impact details, see [Device Model and Migration](Device-Model-and-Migration).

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
3. Follow the [Device Model and Migration](Device-Model-and-Migration#upgrade-checklist) checklist to confirm automation targets and category selections.
4. If upgrading from `v2.3.4` or earlier, replace any old split grid-power usage with `Current Grid Power`.
5. If upgrading from older cloud live-power docs/cards, use `Current Production Power` instead of `Current Power Consumption`.
6. If upgrading to `v2.4.0` or later, review heat-pump cards and automations: runtime activity now lives on `Heat Pump Runtime Status`, and the legacy `Heat Pump SG-Ready Gateway` entity was removed.
7. If upgrading to `v2.5.0` or later, review battery cards and automations: per-battery `Status` now reports runtime state, and the legacy battery inventory / battery active-microinverters sensors were removed.
8. If upgrading to `v3.0.0` or later, confirm Home Assistant is already on `2026.3.0` or newer.
9. If upgrading to `v2.7.5` or later, enable the new **AC Battery** category when it appears for supported sites and review the new AC Battery device/entities.
10. If upgrading to `v2.8.0` or later, review integration options and enable **EV Charger Scheduler** and **Battery Scheduler** separately as needed; charger schedule editing now uses an on-device editor instead of Home Assistant schedule helpers, and battery schedule editing uses a shared editor on the battery device instead of separate create/edit entity sets.
11. If upgrading to `v3.0.0` or later, review tariff entities on the IQ Gateway device and any automations that call OCPP trigger messages; advanced trigger messages now require explicit confirmation.
12. Review release notes for additional breaking changes.

If you need to roll back, open the integration in HACS and select Redownload. Expand the Need a different version? section and choose a previous release from the dropdown, then restart Home Assistant.

![HACS Redownload dialog showing the Need a different version dropdown](images/hacs-rollback-version-dropdown.png)
