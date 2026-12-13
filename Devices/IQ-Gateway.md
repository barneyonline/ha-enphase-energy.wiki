<img src="images/banners/enphase-style/iq-gateway.png" alt="IQ Gateway Device banner" width="100%">

The **IQ Gateway** device hosts gateway diagnostics, optional IQ Energy Router diagnostics, system-controller and read-only Grid Mode entities, and several battery/storm related controls and sensors.

## Contents

- [Where to find it](#where-to-find-it)
- [Controls](#controls)
- [Export Limit](#export-limit)
- [Sensors](#sensors)
- [Diagnostic sensors](#diagnostic-sensors)
- [Tariff entities](#tariff-entities)
- [Grid profile control](#grid-profile-control)
- [Firmware update entity](#firmware-update-entity)
- [Attributes](#attributes)
- [Control confirmation and profile recovery](#control-confirmation-and-profile-recovery)
- [Notes](#notes)
  - [Controls and access](#controls-and-access)
  - [Diagnostics](#diagnostics)
  - [Tariffs and firmware](#tariffs-and-firmware)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Enphase Energy -> Devices -> **IQ Gateway**.

> **Guarded control workflow:** Grid-mode changes use **Configure -> Advanced -> Grid Mode**. The workflow refreshes eligibility, requests an OTP, requires explicit confirmation, and revalidates eligibility before submission. The read-only Grid Mode sensor remains available independently. See [Grid Control OTP Workflow](Grid-Control-OTP).

## Controls

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Live Power | `Switch` | Starts or stops a [Live Power](Live-Power) session for up to 15 minutes. | Choose this gateway’s Live Power switch. | `power_entities`, `context_entities`, `session_ends_at` |
| Storm Guard | `Switch` | Enables or disables site-level Storm Guard behavior. | <code>switch.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>storm_<wbr>guard</code> | - |
| System Profile | `Select` | Chooses the active Enphase battery profile. Common options are `Self-Consumption`, `Savings`, and `Full Backup`, with site-specific additions when exposed. | <code>select.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>system_<wbr>profile</code> | - |
| Storm Alert Opt Out | `Button` | Opts out all currently active storm alerts for the site. | <code>button.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>storm_<wbr>alert_<wbr>opt_<wbr>out</code> | - |
| Storm Alert Opt-In | `Button` | Rejoins unexpired opted-out storm advisories; confirmation tracks each targeted alert. Requires supported battery and Storm Guard controls. | Select the actual IQ Gateway entity in Home Assistant. | - |
| Tariff Import Rate | `Number` | Editable import tariff rate value when **Enable Pricing Edits** is on and Enphase returns a writable tariff locator. | <code>number.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>tariff_<wbr>import_<wbr>rate_<wbr>&lt;rate_<wbr>key&gt;</code> | <code>rate</code><br><code>formatted_rate</code><br><code>tariff_<wbr>locator</code><br><code>season_<wbr>id</code><br><code>period_<wbr>type</code> |
| Tariff Export Rate | `Number` | Editable export tariff rate value when **Enable Pricing Edits** is on and Enphase returns a writable tariff locator. | <code>number.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>tariff_<wbr>export_<wbr>rate_<wbr>&lt;rate_<wbr>key&gt;</code> | <code>rate</code><br><code>formatted_rate</code><br><code>tariff_<wbr>locator</code><br><code>season_<wbr>id</code><br><code>period_<wbr>type</code> |
| Request Grid Toggle OTP | `Admin action` | Refreshes eligibility and requests OTP delivery for one explicitly selected Enphase config entry. | <code>enphase_<wbr>ev.<wbr>request_<wbr>grid_<wbr>toggle_<wbr>otp</code> | <code>config_<wbr>entry_<wbr>id</code> |
| Set Grid Mode | `Admin action` | Revalidates eligibility and changes site grid mode after OTP validation. | <code>enphase_<wbr>ev.<wbr>set_<wbr>grid_<wbr>mode</code> | <code>config_<wbr>entry_<wbr>id</code><br><code>mode</code><br><code>otp</code> |
| Update Tariff | `Service` | Updates billing-cycle fields, tariff structures, and one or more existing import/export rate values. | <code>enphase_<wbr>ev.<wbr>update_<wbr>tariff</code> | - |

<a href="images/iq-gateway-controls-v5.png" target="_blank" rel="noopener"><img src="images/iq-gateway-controls-v5.png" alt="Gateway Controls with System Profile, Storm Guard and Export Limit selector (Enabled/Disabled); Cancel Pending Profile Change absent." width="420"></a>

Live battery status labelled **Savings Mode** is normalized to **Savings**. Profile confirmation and the battery’s **Use Battery After Peak Hours** switch use that normalized profile; **AI Optimisation** remains distinct.

**System Profile** and **Export Limit** show pending choices. Check the matching read-only sensor for confirmation. A fresh MQTT relay state updates **Grid Mode** and can add `generator_relay_status` until the frame expires. The relay reading does not grant permission to change grid mode.

## Export Limit

Default-off installer export limiting adds an **Export Limit** selector under **Controls**, an Export Limit sensor, and request progress in gateway **Update Status**. The selector displays **Enabled** / **Disabled**; enabling submits saved defaults, initially 0 W. See [Export Limit](Export-Limit) for the complete guided workflow, slew-rate handling, actions, and ten-minute unconfirmed Repair.

## Sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Storm Alert | `Sensor` | Site storm alert state. `active` means one or more non-opted-out alerts are active; `inactive` means none are active. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>storm_<wbr>alert</code> | <code>storm_alert_active</code><br><code>critical_alert_override</code><br><code>storm_alert_count</code><br><code>storm_alerts</code> |
| System Profile | `Sensor` | Confirmed effective battery profile. It retains the confirmed label during writes; requested values and progress appear separately in Update Status. Its existing registry identity is preserved. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>system_<wbr>profile_<wbr>status</code> | <code>effective_profile</code><br><code>configured_profile</code><br><code>requested_profile</code><br><code>pending</code><br><code>available_profile_keys</code> |
| Grid Mode | `Sensor` | Effective site grid mode from a shared MQTT frame or dedicated relay read, falling back to outage context when live relay state is unavailable: `on_grid`, `off_grid`, or `unknown`. Always available when supported. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>grid_<wbr>mode</code> | <code>source</code><br><code>raw_states</code><br><code>grid_<wbr>mode_<wbr>status_<wbr>supported</code><br><code>grid_<wbr>relay</code><br><code>grid_<wbr>outage_<wbr>context_<wbr>supported</code><br><code>is_<wbr>grid_<wbr>outage</code><br><code>show_<wbr>grid_<wbr>connect</code><br><code>has_<wbr>battery</code><br><code>is_<wbr>sunlight_<wbr>backup</code> |
| Grid Profile | `Sensor` | Current Gateway grid-profile label. Installer accounts receive Activation catalog metadata; owner accounts can receive the read-only label parsed from Enlighten Settings when installer-only Activation calls are denied. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>current_<wbr>grid_<wbr>profile</code> | <code>profile_id</code><br><code>profile_group</code><br><code>pel_enabled</code><br><code>is_277v_compatible</code><br><code>recommended</code><br><code>source</code><br><code>country_code</code><br><code>region_code</code><br><code>support_state</code><br><code>gateway_target_count</code> |

<a href="images/iq-gateway-sensors-v5.png" target="_blank" rel="noopener"><img src="images/iq-gateway-sensors-v5.png" alt="Gateway Sensors with renamed System Profile, Grid Mode/Profile and Export Limit sensor when enabled; show confirmed values." width="420"></a>

## Diagnostic sensors

Gateway labels are **Connectivity** and **Last Reported** in v5; existing entity identities are retained. Connection Method appears as a connectivity attribute.

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Connectivity | `Sensor` | Overall gateway fleet connectivity summary: `Online`, `Offline`, `Degraded`, or `Unknown`. Adds phase/topology fields only after authoritative multi-gateway phase-map discovery succeeds. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>gateway_<wbr>status</code> | <code>total_devices</code><br><code>connected_devices</code><br><code>status_counts</code><br><code>model_summary</code><br><code>firmware_summary</code><br><code>ip_address</code><br><code>connection_method</code><br><code>gateway_count</code><br><code>multi_gateway</code><br><code>preferred_gateway_phase_count</code> |
| Last Reported | `Timestamp sensor` | Most recent telemetry report time across gateway inventory members. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>gateway_<wbr>last_<wbr>reported</code> | <code>latest_reported_device</code><br><code>without_last_report_count</code><br><code>total_devices</code><br><code>status_summary</code> |
| Production Meter | `Sensor` | Production-meter diagnostic status sourced from gateway inventory. Usually `Normal`, `Warning`, `Error`, `Not Reporting`, or `Unknown`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>production_<wbr>meter</code> | <code>meter_name</code><br><code>meter_type</code><br><code>serial_number</code><br><code>connected</code><br><code>meter_attributes</code> |
| Consumption Meter | `Sensor` | Consumption-meter diagnostic status sourced from gateway inventory. Usually `Normal`, `Warning`, `Error`, `Not Reporting`, or `Unknown`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>consumption_<wbr>meter</code> | <code>meter_name</code><br><code>meter_type</code><br><code>serial_number</code><br><code>connected</code><br><code>meter_attributes</code> |
| System Controller | `Sensor` | System-controller diagnostic summary sourced from gateway inventory. Usually `Normal`, `Warning`, `Error`, `Not Reporting`, or `Unknown`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>system_<wbr>controller</code> | <code>name</code><br><code>status_text</code><br><code>connected</code><br><code>serial_number</code><br><code>terminal_descriptions</code> |
| Dry Contacts | `Sensor` | Optional aggregated dry-contact diagnostics with per-contact metadata in attributes. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>dry_<wbr>contacts</code> | <code>members</code><br><code>contacts</code><br><code>unmatched_settings</code><br><code>last_reported_utc</code> |
| Update Status | `Diagnostic sensor` | Gateway and system-controller control progress, including System Profile, Storm Guard, grid controls, Export Limit, and gateway tariffs. | Select the actual entity in Home Assistant. | `updates` |
| Gateway IQ Energy Router | `Sensor` | Optional per-member IQ Energy Router diagnostic sensor exposed from compatible HEMS or gateway inventory payloads. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>gateway_<wbr>iq_<wbr>energy_<wbr>router_<wbr>&lt;member_<wbr>key&gt;</code> | <code>name</code><br><code>status_text</code><br><code>device_uid</code><br><code>model</code><br><code>last_reported_utc</code> |

<a href="images/iq-gateway-diagnostics-v5.png" target="_blank" rel="noopener"><img src="images/iq-gateway-diagnostics-v5.png" alt="Gateway Diagnostic card showing Connectivity, Last Reported and Update Status, plus available meter/controller diagnostics." width="420"></a>

<a href="images/iq-gateway-connectivity-details-v5.png" target="_blank" rel="noopener"><img src="images/iq-gateway-connectivity-details-v5.png" alt="Gateway Connectivity details with identifiers and network address redacted. Connection Method is Unknown in this example." width="420"></a>

## Tariff entities

Tariff entities are exposed on the **IQ Gateway** device when Enphase returns tariff or billing data for the site.

| Entity | Type | Description |
| --- | --- | --- |
| `sensor.enphase_site_<site_id>_tariff_billing_cycle` | `Sensor` | Billing-cycle metadata, including billing frequency, interval, and next billing date attributes when available. |
| `sensor.enphase_site_<site_id>_tariff_current_import_rate` | `Sensor` | Current import tariff rate selected from the active import tariff schedule. |
| `sensor.enphase_site_<site_id>_tariff_current_export_rate` | `Sensor` | Current export tariff rate selected from the active export tariff schedule. |
| `number.enphase_site_<site_id>_tariff_import_rate_<rate_key>` | `Number` | Editable import tariff rate value for a specific tariff period or tier. |
| `number.enphase_site_<site_id>_tariff_export_rate_<rate_key>` | `Number` | Editable export tariff rate value for a specific tariff period or tier. |

Use `enphase_ev.update_tariff` to update these entities or tariff structures. See [Update tariff action](Using-the-Integration#update-tariff-action).

Pricing Edits are enabled by default under **Options -> Features -> Device Features**. When enabled, editable import/export tariff-rate numbers can be created if Enphase returns writable tariff locators.

When disabled, editable tariff number entities are hidden or removed and direct writes through those entities are blocked. Read-only current import/export prices, billing-cycle data, and next-billing-date data remain available. The advanced `enphase_ev.update_tariff` action also remains available for deliberate billing, rate, or tariff-structure updates. Tariff refreshes run every five minutes. Confirmed tariff values remain visible while Update Status tracks requested edits and bounded read-after-write reconciliation. A successful tariff write is still reconciled if a later billing write fails; a combined call can have a partial remote outcome.

![IQ Gateway tariff configuration](images/iq-gateway-configuration.png)

## Grid profile control

Enable **Options -> Features -> Advanced Features -> Enable Installer Grid Profile Controls** first. This option is off by default since v4.2.3 and gates monitoring as well as controls; disabled entries make no Grid Profile requests. Migration preserves prior use for entries with an existing Current Grid Profile entity. Applying a profile via `enphase_ev.set_grid_profile` requires a Home Assistant administrator in addition to installer Activation access.

Owners can see a verified Settings label with `support_state: read_only_available`. Catalog access depends on Enphase and the site country. With verified gateway metadata, Enphase can decide a confirmed request even when legacy installer status is inconclusive. Only fresh Activation data for that gateway confirms the change.

See [Grid Profile Control](Grid-Profile-Control) for eligibility, the complete Options workflow, safety guidance, actions, and troubleshooting. If installer permissions are missing, see [Requesting Enphase Installer Access](Installer-Access).

> **WARNING:** Applying an incorrect grid profile may cause the system to malfunction. Use only a profile that is correct for the site, network, equipment, and local rules.

![Grid Profile Control confirmation](images/grid-profile-confirm.png)

![Current Grid Profile sensor](images/grid-profile-sensor.png)

## Firmware update entity

| Entity | Type | Description |
| --- | --- | --- |
| `update.enphase_site_<site_id>_gateway_firmware` | `Update entity` | Advisory firmware version plus read-only live update progress, percentage, timing, installed image version, and sanitized component-transfer status. |

The entity is status-only. Home Assistant install requests are rejected because Enphase controls firmware rollout.

## Attributes

| Attribute(s) | Applies to | Description |
| --- | --- | --- |
| `storm_alert_active`, `critical_alert_override`, `storm_alert_count`, `storm_alerts` | Storm Alert | Active alert state and sanitized alert metadata. |
| `effective_profile`, `configured_profile`, `requested_profile`, `pending`, `available_profile_keys` | System Profile | Current, selected, and pending battery profile state plus available options. |
| `source`, `raw_states`, `grid_mode_status_supported`, `grid_relay`, `grid_outage_context_supported`, `is_grid_outage`, `show_grid_connect`, `has_battery`, `is_sunlight_backup` | Grid Mode | Live relay and Gateway/battery grid-outage context used to derive the observed mode. Eligibility is checked on demand by the control workflow rather than exposed as sensor attributes. |
| `total_devices`, `connected_devices`, `status_counts`, `model_summary`, `firmware_summary`, `ip_address`, `connection_method` | Connectivity | Gateway inventory health and fleet summary, including the primary gateway LAN IP and Connection Method when Enphase exposes them. Connection Method can fall back to serial-matched site-today transport flags. |
| `meter_name`, `meter_type`, `serial_number`, `connected`, `meter_attributes` | Production Meter, Consumption Meter | Meter identity, connectivity, and normalized source payload metadata. |
| `terminal_descriptions` and terminal values | System Controller | System-controller terminal diagnostics when Enphase exposes them. |
| `members`, `contacts`, `unmatched_settings`, `last_reported_utc` | Dry Contacts | Aggregated dry-contact members, settings matches, and reporting metadata. |
| `rate`, `formatted_rate`, `tariff_locator`, `season_id`, `period_type` | Tariff rate entities | Tariff value, display metadata, and the locator used for edits. |
| `catalog_source_scope`, `catalog_generated_at`, `catalog_last_error`, `installed_version_history`, `software_update_current_status`, `estimated_time_left`, `total_update_duration`, `installed_image_version`, `software_update_components` | Gateway Firmware | Firmware catalog metadata, up to 10 observed versions, and bounded live update progress details. Home Assistant's standard `in_progress` and `update_percentage` properties are also populated. |
| `profile_id`, `profile_group`, `pel_enabled`, `is_277v_compatible`, `recommended`, `source`, `country_code`, `region_code`, `support_state`, `gateway_target_count` | Grid Profile | Current grid-profile label and its source/access context. Owner-read state uses the Settings label and may not include catalog metadata. |

## Control confirmation and profile recovery

Use [Control Updates](Control-Updates) to track accepted writes separately from confirmed state. The old Cancel Pending Profile Change button is removed. After ten minutes without profile confirmation, open the battery-profile Repair and use **Check again** or confirmed **Cancel change**. System Profile keeps its last confirmed label during processing.

If Enphase configuration and live battery status disagree persistently, a separate **Battery profile sources disagree** Repair offers **Check again** and an explicitly confirmed **Retry profile from battery status** using the reviewed reserve. No profile is restored or retried automatically. See [Control Updates](Control-Updates#recover-disagreement-between-profile-sources).

## Notes

### Controls and access

- `System Profile` availability depends on battery capability, profile options, and confirmed owner or installer write access exposed by Enphase.
- Site-level Storm Guard control stays hidden for read-only accounts even if inventory indicates battery support.
- Grid Mode control is now a guided flow under **Configure -> Advanced -> Grid Mode** rather than opt-in entities. Config-entry migration removes the retired enable option, **Grid Control Status** sensor, and **Request Grid Toggle OTP** button automatically. The read-only **Grid Mode** sensor is retained.
- The request/set actions remain available for advanced use, are admin-only, and require `config_entry_id`. Device, entity, and `site_id` routing are not accepted for these actions.
- Owner-readable Grid Profile state does not grant write access. Browse, refresh, and set actions continue to reject accounts without installer-level Activation permissions.
- Storm Alert Opt Out uses the BatteryConfig XSRF/cookie compatibility flow, including regional fallback. If Full Backup remains pending while the battery reports Self-Consumption, open [Repairs](Troubleshooting-and-Support#battery-profile-pending) and choose **Check again**. Opt-In rejoins only unexpired opted-out advisories and confirms the targeted alerts.

### Diagnostics

- Grid-control eligibility is force-refreshed only while the guided workflow or an advanced Grid Mode action is running. Blocking reasons are presented in the flow rather than through a persistent status entity.
- `Grid Mode` prefers the live-stream `meters.gridRelay` value. It falls back to gateway/battery outage fields such as `show_grid_connect` only when live relay state is unavailable.
- `Connectivity` can expose `ip_address` from gateway inventory or system-dashboard metadata. Treat it as sensitive LAN metadata when sharing screenshots or diagnostics.
- On multi-gateway sites, controls prefer the primary/default gateway. Connectivity exposes phase and topology fields only when the dedicated phase-map response is authoritative.
- Dry-contact metadata can appear in IQ Gateway diagnostic attributes when provided by backend inventory payloads.
- Retired IQ Energy Router inventory members are skipped and do not create diagnostic entities.
- System-controller inventory health is exposed through `sensor.enphase_site_<site_id>_system_controller`.
- Legacy standalone dry-contact and system-controller documentation is normalized back onto the **IQ Gateway** page for current installs.

### Tariffs and firmware

- Tariff entities attach to the **IQ Gateway** device when gateway inventory is enabled. On site-only entries without a gateway type device, they can attach to the cloud/site device instead.
- Current export-rate data can use Enphase's dated tariff-rates endpoint when export buyback/NEM rates are not present in the main tariff payload.
- Unsupported regional dated-rate endpoints back off without marking the main tariff refresh failed.
- Gateway firmware catalog filtering excludes US commercial-only gateway release notes from residential and regional gateway update entities.
- Firmware update entities keep up to 10 installed-version history entries and add a Logbook entry when the observed installed firmware version changes.
- Gateway firmware progress uses a cancellation-safe background refresh with active/idle cache intervals, bounded debug timeouts, failure backoff, and stale-state preservation. Status strings such as `50% complete` remain in progress rather than being treated as finished.

## Related pages

- [Export Limit](Export-Limit)
- [Control Updates](Control-Updates)

- [Grid Profile Control](Grid-Profile-Control)
- [Grid Control OTP Workflow](Grid-Control-OTP)
- [Using the Integration](Using-the-Integration#update-tariff-action)
- [Requesting Enphase Installer Access](Installer-Access)
- [IQ Battery Device](IQ-Battery)
