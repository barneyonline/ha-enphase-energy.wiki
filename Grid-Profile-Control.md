<img src="images/banners/enphase-style/grid-profile-control.png" alt="Grid Profile Control banner" width="100%">

Use this page for the Enphase cloud workflow that reads the IQ Gateway grid-profile label and, with installer Activation access, browses or applies a profile.

## Contents

- [Eligibility and architecture](#eligibility-and-architecture)
- [Safety warning](#safety-warning)
- [Options workflow](#options-workflow)
- [Grid Profile sensor](#grid-profile-sensor)
- [Grid Profile actions](#grid-profile-actions)
  - [Browse Grid Profiles](#browse-grid-profiles)
  - [Refresh Grid Profiles](#refresh-grid-profiles)
  - [Set Grid Profile](#set-grid-profile)
- [Troubleshooting](#troubleshooting)
- [Related pages](#related-pages)

## Eligibility and architecture

First enable **Options -> Features -> Advanced Features -> Enable Installer Grid Profile Controls**. Since v4.2.3 this feature is **off by default**, and disabled entries make no Grid Profile discovery or refresh requests. Migration preserves prior use for entries with an existing Current Grid Profile entity. The toggle gates both profile monitoring and control; enabling it does not grant installer permissions.

Reading and changing the profile use different capability levels:

- A homeowner/owner account can receive the current profile label from authenticated Enlighten Settings. This creates the **Grid Profile** sensor with `support_state: read_only_available`, but does not expose the control workflow or write actions.
- Enphase decides catalog and write access. A country-specific catalog and verified gateway metadata are needed to apply a profile. Inconclusive legacy installer status can still allow a confirmed submission. A read-only Settings label alone grants no write access.

The implementation is cloud-only. It bootstraps the short-lived Activation launch context from authenticated Enlighten Settings, does not authenticate directly to the IQ Gateway, and does not require LAN access or local Gateway credentials. When enabled, owner-read mode refreshes the Settings-derived label hourly without repeatedly calling installer-only Activation endpoints. If discovery is denied and no readable label is available, automatic retries back off from one hour to six hours, then daily. A preserved installer denial still permits another Settings lookup for an owner-readable label.

If you own or are authorised and qualified to service the site but do not have the required account role, see [Requesting Enphase Installer Access](Installer-Access).

## Safety warning

> **WARNING:** Applying an incorrect grid profile can cause the system to malfunction. Grid profiles can affect regulatory and grid-interconnection behaviour. Change a profile only for a system you own or are authorised and qualified to service, and only when the profile is correct for the site, network, equipment, and local rules. The integration cannot determine whether a profile is legally or technically appropriate.

## Options workflow

1. Enable **Options -> Features -> Advanced Features -> Enable Installer Grid Profile Controls**, then open **Options -> Advanced -> Grid Profile Control** after discovery confirms access.
2. Choose a region. Only regions returned for the site's country are offered.
3. Choose **Commonly used** or **All profiles** for the profile list.
4. Choose a grid profile. This stages the selection; it does not apply anything.
5. Review the confirmation page:
   - current profile;
   - selected profile and full profile ID;
   - PEL Enhanced status;
   - 277 V compatibility;
   - country and region; and
   - cloud apply availability.
6. Explicitly select **Apply the selected grid profile**.
7. Submit the confirmation.
8. The integration submits once. Wait for fresh Activation data to confirm the exact profile ID on the same gateway. A Settings label alone cannot confirm the write.

![Grid Profile Control confirmation](images/grid-profile-confirm.png)

## Grid Profile sensor

With the feature enabled, the **Grid Profile** sensor is created on the IQ Gateway device after either installer Activation discovery succeeds or an owner-readable Settings profile label is found. Its state is the current profile name.

Installer-backed attributes can include the full `profile_id`, profile group, PEL Enhanced status, 277 V compatibility, recommended status, country, region, and Gateway target count. Owner-read mode sets `source` to the Settings-derived source and `support_state` to `read_only_available`; catalog-only attributes may be `null` because the account cannot query those installer routes.

![Current Grid Profile sensor](images/grid-profile-sensor.png)

## Grid Profile actions

Run these actions from **Developer Tools -> Actions**, scripts, or automations with the feature enabled. **Set Grid Profile** requires a Home Assistant administrator; Browse and Refresh do not add that admin requirement. Enphase checks access to each Activation operation. Prefer a site device/entity target. Use `site_id` or `config_entry_id` only when an explicit target is not available. Read-only owner access does not make these actions writable.

### Browse Grid Profiles

`enphase_ev.browse_grid_profiles` returns available Activation regions and profiles for the site country.

| Input | Required | Description |
| --- | --- | --- |
| `region_code` | No | Limits results to a region returned for the site country. |
| `query` | No | Searches matching region and profile information. |
| `commonly_used` | No | `true` by default; set to `false` to include all profiles. |
| Site/device target | No | Preferred way to select the integration entry. |
| `site_id` or `config_entry_id` | No | Advanced explicit site/entry selection. |

### Refresh Grid Profiles

`enphase_ev.refresh_grid_profiles` bypasses cached Activation reference/profile data and reloads it.

| Input | Required | Description |
| --- | --- | --- |
| `region_code` | No | Refreshes profile data for a selected valid region. |
| `commonly_used` | No | `true` by default; set to `false` to load all profiles. |
| Site/device target | No | Preferred way to select the integration entry. |
| `site_id` or `config_entry_id` | No | Advanced explicit site/entry selection. |

Use Refresh after an Enphase-side catalog or profile change, or after the apply processing window. Do not use it as a frequent poll.

### Set Grid Profile

`enphase_ev.set_grid_profile` applies a profile through Enphase Activation.

| Input | Required | Description |
| --- | --- | --- |
| `profile_id` | Yes | Exact ID returned by Browse, including its `agf:` prefix. |
| `confirm` | Yes | Must be `true`; an unconfirmed request is rejected. |
| `region_code` | No | Validates that the profile belongs to the selected site country and region. |
| `gateway_serial` | No | Selects a Gateway when the Activation record contains multiple Gateways. |
| Site/device target | No | Preferred way to select the integration entry. |
| `site_id` or `config_entry_id` | No | Advanced explicit site/entry selection. |

The action rejects a missing confirmation and profiles outside the site's valid country/region catalog. Applying a profile remains subject to Activation access, Gateway metadata, and Enphase validation.

## Troubleshooting

During an Activation outage, verified Enlighten Settings can still supply the current label. A rate limit or server error can delay the catalog even after a Home Assistant restart. Wait for the retry deadline before refreshing.

An enabled Grid Profile Control stays visible during session failures and shows reauthentication guidance. An expired/rejected session is distinct from installer permission denial and takes precedence when errors are mixed. Pending-profile polling stops until session access recovers. Complete **Authentication -> Start Reauthentication**, then reopen the workflow. Accepted requests and confirmed state are reported separately through gateway [Update Status](Control-Updates). Intermediate filter/selection forms use **Next** before the explicit apply confirmation.

| Symptom | Meaning and next step |
| --- | --- |
| Grid Profile Control does not appear | Enable the feature, check catalog access and confirm that Enphase returns regions for the site country. During a service outage, wait for the retry deadline. |
| Grid Profile sensor appears but control does not | Expected for an owner account. `support_state: read_only_available` means the Settings label is readable but profile catalogs and writes remain installer-only. |
| **Enable Installer Grid Profile Controls** error | The feature toggle is off. Enable it under **Options -> Features -> Advanced Features**, then allow discovery to complete. |
| **Session expired or rejected** | Complete Authentication -> Start Reauthentication, then retry. This is not evidence of installer-role denial. |
| **Installer access required** | Enphase denied the installer-only Activation route. The read-only sensor may still work from Settings. Other owner-level integration features can continue. See [Installer Access](Installer-Access). |
| **Grid profile control is unavailable** | The runtime or Activation data is temporarily unavailable; this is distinct from a confirmed permission denial. Retry after cloud access recovers. |
| No regions available | Activation returned no region for the site's country. Confirm the site country and installer access, then retry. |
| No profiles match | Switch between commonly used and all profiles, clear the search, or choose another offered region. |
| Selected region is no longer valid | Return to the first Grid Profile Control step and select a currently offered region. |
| Selected profile is invalid | Choose a profile currently returned for the site country and selected region. |
| Gateway metadata is missing | Activation cannot apply until the site record contains a target Gateway. Check the site in Enphase or contact Support. |
| Apply request failed | Review the Home Assistant error, confirm permissions and profile selection, then retry after any Activation outage clears. |
| Apply accepted but sensor unchanged | Wait up to five minutes, then run **Refresh Grid Profiles** or reopen the Options page after the Activation/Gateway processing window. |

## Related pages

- [Getting Started](Getting-Started#advanced)
- [IQ Gateway Device](IQ-Gateway)
- [Using the Integration](Using-the-Integration#grid-profile-actions)
- [Requesting Enphase Installer Access](Installer-Access)
- [Troubleshooting and Support](Troubleshooting-and-Support#grid-profile-control-is-missing-or-delayed)
