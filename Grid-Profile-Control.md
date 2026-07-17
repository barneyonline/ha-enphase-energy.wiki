<img src="images/banners/grid-profile-control.svg" alt="Grid Profile Control banner" width="100%">

Use this page for the installer-only Enphase Activation workflow that reads or applies the IQ Gateway grid profile.

## Contents

- [Eligibility and architecture](#eligibility-and-architecture)
- [Safety warning](#safety-warning)
- [Options workflow](#options-workflow)
- [Grid Profile sensor](#grid-profile-sensor)
- [Grid Profile actions](#grid-profile-actions)
- [Troubleshooting](#troubleshooting)
- [Related pages](#related-pages)

## Eligibility and architecture

Grid Profile Control requires confirmed installer-level Enphase Activation access. The option appears only after the integration confirms installer access and Activation returns at least one region for the site's country. A homeowner account can continue using other supported integration features when Grid Profile Control is unavailable.

The implementation is cloud-only. It uses Enphase Activation endpoints, does not authenticate directly to the IQ Gateway, and does not require LAN access or local Gateway credentials. When access is available, the IQ Gateway device exposes the current profile through its **Grid Profile** sensor.

If you own or are authorised and qualified to service the site but do not have the required account role, see [Requesting Enphase Installer Access](Installer-Access).

## Safety warning

> **WARNING:** Applying an incorrect grid profile can cause the system to malfunction. Grid profiles can affect regulatory and grid-interconnection behaviour. Change a profile only for a system you own or are authorised and qualified to service, and only when the profile is correct for the site, network, equipment, and local rules. The integration cannot determine whether a profile is legally or technically appropriate.

## Options workflow

1. Open the integration's **Options -> Advanced -> Grid Profile Control** page.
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
8. After Enphase accepts the request, allow up to five minutes for Activation and the Gateway to process it. The Grid Profile sensor updates after Activation reports the new current profile.

![Grid Profile Control confirmation](images/grid-profile-confirm.png)

## Grid Profile sensor

The **Grid Profile** sensor is created on the IQ Gateway device only after installer access and Activation support are confirmed. Its state is the current profile name. Attributes include the full `profile_id`, profile group, PEL Enhanced status, 277 V compatibility, recommended status, country, region, support state, and Gateway target count.

![Current Grid Profile sensor](images/grid-profile-sensor.png)

## Grid Profile actions

Run these actions from **Developer Tools -> Actions**, scripts, or automations. Prefer a site device/entity target. Use `site_id` or `config_entry_id` only when an explicit target is not available.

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

| Symptom | Meaning and next step |
| --- | --- |
| Grid Profile Control does not appear | Installer Activation access was not confirmed, no country-scoped regions were returned, or Activation data is temporarily unavailable. Reload after access/data recovers. |
| **Installer access required** | Enphase denied the Activation route for this account. Other owner-level integration features can continue. See [Installer Access](Installer-Access). |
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
