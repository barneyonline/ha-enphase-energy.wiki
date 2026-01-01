# Getting Started

## Quick start

1. Install via HACS: open Integrations, search for Enphase EV Charger 2 (Cloud), and download it.
2. Restart Home Assistant.
3. Add the integration and sign in with your Enlighten credentials.
4. Select your site and chargers, then finish setup.
5. Review [Options](Getting-Started#options) for polling, scheduler, and site-only settings.

## Requirements and compatibility

### Home Assistant

- Minimum supported Home Assistant version: 2024.5.3.
- Integration type: cloud polling.

### Account and connectivity

- Requires an Enphase Enlighten account with access to an IQ EV Charger 2.
- Cloud connectivity is required; local-only endpoints are not available to owner accounts.

### Supported devices

- Supported: Enphase IQ EV Charger 2 variants (single-connector), as exposed via Enlighten cloud.
- Unsupported or not tested: Earlier charger generations or models not exposed by the Enlighten EV endpoints.
- Unsupported or not tested: Multi-connector or region-specific variants not returning compatible status/summary payloads.

### Known limitations

- Local EV endpoints currently require installer role access. See [Future Local Path](Technical-Reference#future-local-path).

## Installation

### Recommended: HACS

1. In Home Assistant, open HACS -> Integrations.
2. Search for Enphase EV Charger 2 (Cloud).
3. Open the integration listing and click Download/Install.
4. Restart Home Assistant.
5. Go to Settings -> Devices and Services -> + Add Integration -> Enphase EV Charger 2 (Cloud) and follow the prompts.

![HACS search results showing the integration](images/hacs-search.png)
![HACS integration page](images/hacs-repo-page.png)
![HACS download dialog](images/hacs-download-dialog.png)
![HACS restart required repair card](images/hacs-restart-required-list.png)
![HACS restart required dialog](images/hacs-restart-required-modal.png)

### Alternative: Manual copy

1. Download the latest release asset (enphase_ev.zip) from GitHub Releases and extract it.
2. Copy the extracted custom_components/enphase_ev/ folder into your Home Assistant config/custom_components/ directory.
3. Restart Home Assistant.
4. Add the integration via Settings -> Devices and Services -> + Add Integration -> Enphase EV Charger 2 (Cloud).

## Authentication

### Preferred: Sign in with Enlighten credentials

1. In Home Assistant, go to Settings -> Devices and Services -> + Add Integration and pick Enphase EV Charger 2 (Cloud).
2. Enter the Enlighten email address and password that you use at https://enlighten.enphaseenergy.com/.
3. Optional: Enable Remember password if you want Home Assistant to re-use it for future re-authentications.
4. If prompted, enter the one-time code from the Enphase MFA challenge (email or SMS); use the resend option if you need a new code.
5. After login, select your site and tick the chargers you want to add, then finish the flow.

![Add integration selection](images/add-integration-select-brand.png)
![Enlighten login screen](images/add-integration-login.png)
![MFA code prompt](images/add-integration-mfa.png)
![Select site](images/add-integration-select-site.png)
![Select chargers](images/add-integration-select-chargers.png)
![Devices created](images/add-integration-devices-created.png)

## Options

- Polling intervals: Scan interval defaults to 60s; configure fast (charging/streaming) and slow (idle) intervals. The integration auto-switches and also uses a short fast window plus a brief live-stream burst after Start/Stop to reflect changes faster.
- Session history interval: Default 10 minutes between cloud session history fetches for Last Session attributes.
- API timeout: Default 15 seconds (Options -> API timeout).
- Nominal voltage: Default 240 V; used to estimate power from amps when the API omits power.
- Fast while streaming: On by default; prefers faster polling while an explicit cloud live stream is active.
- Site-only mode: Skip charger polling when your site has no chargers; keeps the site device and lifetime energy sensors active.
- Scheduler support: Toggle Enable Scheduler Support to sync Enphase schedules into Home Assistant (see [Scheduler support](Using-the-Integration#scheduler-support)).

![Options dialog (polling and voltage)](images/options-top.png)
![Options dialog (scheduler and site-only)](images/options-bottom.png)
![Scheduler support enabled](images/options-scheduler-enabled.png)
![Options saved successfully](images/options-saved-success.png)

## Reconfigure

- You can reconfigure the integration (switch sites, update charger selection, or refresh credentials) without removing it.
- Go to Settings -> Devices and Services -> Integrations -> Enphase EV Charger 2 (Cloud) -> Reconfigure, then sign in with your Enlighten credentials.
- The wizard skips the site selector when reconfiguring and will abort with wrong_account if you try to switch to a different site; remove and add the integration again to change sites.
- Stored passwords pre-fill automatically; otherwise you will be asked to provide them during the flow.

## Removing the integration

- Go to Settings -> Devices and Services -> Integrations.
- Locate Enphase EV Charger 2 (Cloud) and choose Delete to remove the integration and its devices.
- If installed via HACS, you may also remove the repository entry from HACS after removal.

## Release notes and upgrading

### Release notes

- GitHub Releases: https://github.com/barneyonline/ha-enphase-ev-charger/releases
- Changelog: https://github.com/barneyonline/ha-enphase-ev-charger/blob/main/CHANGELOG.md

### Upgrading

1. Update the integration in HACS.
2. Restart Home Assistant.
3. Review the release notes for any breaking changes or required follow-up steps.

If you need to roll back, open the integration in HACS and select Redownload. Expand the Need a different version? section and choose a previous release from the dropdown, then restart Home Assistant.

![HACS Redownload dialog showing the Need a different version dropdown](images/hacs-rollback-version-dropdown.png)
