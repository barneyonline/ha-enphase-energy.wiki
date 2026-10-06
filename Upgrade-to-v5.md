<img src="images/banners/upgrade-to-v5.svg" alt="Upgrade to v5 banner" width="100%">

This guide covers **v4.3.5 -> v5.0.0b6**. v5.0.0b6 was published on **October 3, 2026** and is a **pre-release**. It requires **Home Assistant 2026.9.0 or newer**, the same minimum introduced by v4.3.5.

## Before updating

1. Create a full Home Assistant backup and note important dashboard/automation targets.
2. Confirm Home Assistant meets the minimum version.
3. In HACS, use the available pre-release/version selection controls to select **v5.0.0b6**, download, then restart Home Assistant. Confirm the installed integration version after restarting.
4. Review device categories, **Features**, and **Notifications**. Existing saved feature choices are preserved; defaults apply to unsaved/new choices.

The public repository and integration name are **Enphase Energy**. The integration domain, action prefix, installation folder, and release ZIP remain `enphase_ev`, `enphase_ev.*`, `custom_components/enphase_ev`, and `enphase_ev.zip`. Do not rename the installation directory to match the repository name.

<a href="images/hacs-download-v5-b6.png" target="_blank" rel="noopener"><img src="images/hacs-download-v5-b6.png" alt="HACS download/version dialog with v5.0.0b6 selected and custom_components/enphase_ev destination visible." width="420"></a>

<a href="images/hacs-prerelease-selection-v5.png" target="_blank" rel="noopener"><img src="images/hacs-prerelease-selection-v5.png" alt="HACS-managed Enphase Energy device with Pre-release enabled. Use the separate download dialog to select the version." width="840"></a>

The HACS device screenshot shows the Pre-release switch; the download dialog above confirms the selected b6 version.

## Required dashboard and automation changes

| Removed or changed surface | What to do |
| --- | --- |
| Legacy AC Battery category, device, sensors, sleep controls, and polling (b1) | Remove associated dashboard cards and automation targets. Legacy AC Battery entities and empty device records are retired on upgrade. IQ Battery remains supported. |
| IQ EV Charger Start Charging / Stop Charging buttons (b4) | Replace `button.press` calls with the Charging switch or `enphase_ev.start_charging` / `enphase_ev.stop_charging`. Select the charger device or an existing charger entity. |
| Central Control Update Status sensor from b5 (b6) | Re-select the owning device's diagnostic **Update Status**. See [Control Updates](Control-Updates). |
| Cancel Pending Profile Change button (b6) | Use the overdue battery-profile Repair's **Check again** / confirmed **Cancel change** workflow. Remove automations pressing the retired button. |
| Options -> Features -> Device Features | Features now has its own top-level menu. Installer Grid Profile, Microinverter Power, and Export Limit toggles are under **Features -> Advanced Features**. |
| Per-inverter Lifetime Energy and Power defaults | Both default off for new/unsaved choices. Existing saved selections are preserved. Feature-off removes the corresponding individual sensor entities; re-enable to rediscover. Array and capacity entities have separate discovery requirements. |

## Renamed and relocated entities

These are display-name/category changes. Existing registry identities are retained for renamed entities; Home Assistant may keep an existing or customized entity ID. Use the entity picker instead of guessing a new ID from the label.

| Previous name / location | v5 label / location |
| --- | --- |
| Current Power Consumption | Consumption Power |
| Current Production Power | Production Power |
| Current Grid Power / Grid Power | Grid Power |
| Current Battery Power / Battery Power | Battery Power |
| Active System Events | System Events |
| Plugged In | Vehicle Connection |
| Gateway Status / Gateway Last Reported | Connectivity / Last Reported |
| System Profile Status | System Profile; confirmed profile state is separate from Update Status. |
| IQ Battery Battery Mode and Battery Available Power | Diagnostic section. |
| Export Limit selector (b1/b2 Configuration) | Controls section since b3; translated options Enabled / Disabled. |

Charger and gateway diagnostics show **Connection Method**. Device information uses friendly model names with full shared SKUs in brackets, summarizes mixed models, and links to the Enlighten site. The Enphase Cloud Service info card no longer includes the integration version. Charger MAC connections are removed from the device registry.

## New features and reliability changes by beta

| Release | Changes to review |
| --- | --- |
| b1 | [Export Limit](Export-Limit); Total Array Size and Total Inverter Capacity; Site information and Account access diagnostics; immediate consumption power balance; whole-percent battery charge rounding down; command ordering, tariff reconciliation, and independent power freshness. |
| b2 | Export Limit installer HTML/session compatibility and current-gateway resolution; telemetry pacing and durable independent rate-limit cooldown; individual-sensor cleanup and reload recovery. |
| b3 | Per-array Lifetime Energy and Current Power on IQ Microinverters, independently of individual-sensor switches when the required readings are available. |
| b4 | [Descriptive Activity](Activity); clearer option defaults and intermediate Next buttons; entity names/categories; Export Limit reviewed slew-rate preservation; retired charger buttons. |
| b5 | Confirmed control state separated from request progress; fresh-read confirmation guards; concurrent schedule/session/site-energy reliability; bounded request budgets, runtime unload safety, metadata refresh, and large-inventory caching. |
| b6 | Per-device Update Status; overdue battery-profile Repairs; charger-status outage isolation and durable redacted incident history; restart-safe lifetime-energy totals and lower-correction handling. |

## Selected changes merged after b6

These PRs were merged after the **v5.0.0b6** tag. They are not part of that release; use a release/build containing the indicated commit to obtain runtime fixes.

| PR | Wiki impact |
| --- | --- |
| [#913](https://github.com/barneyonline/ha-enphase-energy/pull/913) | Restores public firmware-catalog generation from Enphase's new documentation widget. It changes the maintenance script, with no new Home Assistant settings or firmware-install capability. Catalog generation/publication remains a separate step. |
| [#915](https://github.com/barneyonline/ha-enphase-energy/pull/915) | Prevents rapid coordinator reschedules near cloud-backoff expiry. Existing deadlines, longer waits and expiry recovery are preserved. See [Troubleshooting](Troubleshooting-and-Support#update-frequency-and-rate-limits). |
| [#916](https://github.com/barneyonline/ha-enphase-energy/pull/916) | Requirements-file comments trigger a fresh GitHub dependency graph scan. Dependency declarations, constraints and installation behaviour are unchanged; no setup or option change is needed. |

## After restarting

- Check cloud, gateway, battery, and charger availability independently. A charger-status server outage can leave battery and gateway polling healthy.
- Verify the Energy dashboard still uses cumulative site totals. Live power sensors do not replace energy totals.
- Check requested and confirmed values on the owning device's **Update Status** after a control change. Keep Stop available during a pending Start.
- Enable new optional features deliberately. Export Limit and Activity are default off and depend on the permissions/hardware described on their pages.
- Re-select any targets removed above. See [Automation Examples](Automation-Examples) and [Troubleshooting](Troubleshooting-and-Support).

## Sources and related pages

- [v5.0.0b6 release](https://github.com/barneyonline/ha-enphase-energy/releases/tag/v5.0.0b6)
- [Changelog through v5.0.0b6](https://github.com/barneyonline/ha-enphase-energy/blob/v5.0.0b6/CHANGELOG.md)
- [Full v4.3.5...v5.0.0b6 comparison](https://github.com/barneyonline/ha-enphase-energy/compare/v4.3.5...v5.0.0b6)
- [Getting Started](Getting-Started)
