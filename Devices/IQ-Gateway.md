<img src="images/banners/iq-gateway.svg" alt="IQ Gateway Device banner" width="100%">

The **IQ Gateway** device hosts gateway diagnostics, optional IQ Energy Router diagnostics, system-controller and grid-control entities, and several battery/storm related controls and sensors.

## Contents

- [Where to find it](#where-to-find-it)
- [Controls](#controls)
- [Sensors](#sensors)
- [Diagnostic sensors](#diagnostic-sensors)
- [Tariff entities](#tariff-entities)
- [Firmware update entity](#firmware-update-entity)
- [Attributes](#attributes)
- [Notes](#notes)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Enphase Energy -> Devices -> **IQ Gateway**.

> **Guarded controls:** Grid-mode changes require the OTP workflow and only run when `Grid Control Status` is `ready`.

## Controls

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Storm Guard | `Switch` | Enables or disables site-level Storm Guard behavior. | <code>switch.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>storm_<wbr>guard</code> | - |
| System Profile | `Select` | Chooses the active Enphase battery profile. Common options are `Self-Consumption`, `Savings`, and `Full Backup`, with site-specific additions when exposed. | <code>select.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>system_<wbr>profile</code> | - |
| Cancel Pending Profile Change | `Button` | Cancels a pending battery profile update. | <code>button.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>cancel_<wbr>pending_<wbr>profile_<wbr>change</code> | - |
| Storm Alert Opt Out | `Button` | Opts out all currently active storm alerts for the site. | <code>button.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>storm_<wbr>alert_<wbr>opt_<wbr>out</code> | - |
| Request Grid Toggle OTP | `Button` | Requests OTP delivery by email or SMS for a later grid mode change. | <code>button.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>request_<wbr>grid_<wbr>toggle_<wbr>otp</code> | - |
| Tariff Import Rate | `Number` | Editable import tariff rate value when Enphase returns a writable tariff locator. | <code>number.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>tariff_<wbr>import_<wbr>rate_<wbr>&lt;rate_<wbr>key&gt;</code> | <code>rate</code><br><code>formatted_rate</code><br><code>tariff_locator</code><br><code>season_id</code><br><code>period_type</code> |
| Tariff Export Rate | `Number` | Editable export tariff rate value when Enphase returns a writable tariff locator. | <code>number.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>tariff_<wbr>export_<wbr>rate_<wbr>&lt;rate_<wbr>key&gt;</code> | <code>rate</code><br><code>formatted_rate</code><br><code>tariff_locator</code><br><code>season_id</code><br><code>period_type</code> |
| Request Grid Toggle OTP | `Service` | Service equivalent of the OTP request button for the selected site. | <code>enphase_<wbr>ev.<wbr>request_<wbr>grid_<wbr>toggle_<wbr>otp</code> | - |
| Set Grid Mode | `Service` | Changes site grid mode using OTP validation. Requires `mode` (`on_grid` or `off_grid`) and a 4-digit `otp`. | <code>enphase_<wbr>ev.<wbr>set_<wbr>grid_<wbr>mode</code> | - |
| Update Tariff | `Service` | Updates billing-cycle fields, tariff structures, and one or more existing import/export rate values. | <code>enphase_<wbr>ev.<wbr>update_<wbr>tariff</code> | - |

![IQ Gateway controls](images/iq-gateway-controls.png)

## Sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Storm Alert | `Sensor` | Site storm alert state. `active` means one or more non-opted-out alerts are active; `inactive` means none are active. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>storm_<wbr>alert</code> | <code>storm_alert_active</code><br><code>critical_alert_override</code><br><code>storm_alert_count</code><br><code>storm_alerts</code> |
| System Profile Status | `Sensor` | Effective or pending battery profile state. Shows `Updating...` while a profile write is pending, otherwise the current profile label. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>system_<wbr>profile_<wbr>status</code> | <code>effective_profile</code><br><code>configured_profile</code><br><code>requested_profile</code><br><code>pending</code><br><code>available_profile_keys</code> |
| Grid Mode | `Sensor` | Effective site grid mode from gateway/battery grid-outage context: `on_grid`, `off_grid`, or `unknown` when context is unavailable. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>grid_<wbr>mode</code> | <code>source</code><br><code>raw_states</code><br><code>grid_outage_context_supported</code><br><code>is_grid_outage</code><br><code>show_grid_connect</code><br><code>has_battery</code><br><code>is_sunlight_backup</code><br><code>grid_control_supported</code><br><code>grid_toggle_allowed</code> |
| Grid Control Status | `Sensor` | Grid-toggle readiness state. Common values are `ready`, `blocked`, `pending`, `unknown`, or `unavailable`, with `blocked_reasons` attributes for guard failures. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>grid_<wbr>control_<wbr>status</code> | <code>grid_toggle_pending</code><br><code>blocked_reasons</code><br><code>active_download</code><br><code>grid_outage_check</code> |

![IQ Gateway sensors](images/iq-gateway-sensors.png)

## Diagnostic sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Gateway Status | `Sensor` | Overall gateway fleet connectivity summary: `Online`, `Offline`, `Degraded`, or `Unknown`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>gateway_<wbr>status</code> | <code>total_devices</code><br><code>connected_devices</code><br><code>status_counts</code><br><code>model_summary</code><br><code>firmware_summary</code><br><code>ip_address</code> |
| Gateway Last Reported | `Timestamp sensor` | Most recent telemetry report time across gateway inventory members. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>gateway_<wbr>last_<wbr>reported</code> | <code>latest_reported_device</code><br><code>without_last_report_count</code><br><code>total_devices</code><br><code>status_summary</code> |
| Production Meter | `Sensor` | Production-meter diagnostic status sourced from gateway inventory. Usually `Normal`, `Warning`, `Error`, `Not Reporting`, or `Unknown`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>production_<wbr>meter</code> | <code>meter_name</code><br><code>meter_type</code><br><code>serial_number</code><br><code>connected</code><br><code>meter_attributes</code> |
| Consumption Meter | `Sensor` | Consumption-meter diagnostic status sourced from gateway inventory. Usually `Normal`, `Warning`, `Error`, `Not Reporting`, or `Unknown`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>consumption_<wbr>meter</code> | <code>meter_name</code><br><code>meter_type</code><br><code>serial_number</code><br><code>connected</code><br><code>meter_attributes</code> |
| System Controller | `Sensor` | System-controller diagnostic summary sourced from gateway inventory. Usually `Normal`, `Warning`, `Error`, `Not Reporting`, or `Unknown`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>system_<wbr>controller</code> | <code>name</code><br><code>status_text</code><br><code>connected</code><br><code>serial_number</code><br><code>terminal_descriptions</code> |
| Dry Contacts | `Sensor` | Optional aggregated dry-contact diagnostics with per-contact metadata in attributes. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>dry_<wbr>contacts</code> | <code>members</code><br><code>contacts</code><br><code>unmatched_settings</code><br><code>last_reported_utc</code> |
| Gateway IQ Energy Router | `Sensor` | Optional per-member IQ Energy Router diagnostic sensor exposed from compatible HEMS or gateway inventory payloads. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>gateway_<wbr>iq_<wbr>energy_<wbr>router_<wbr>&lt;member_<wbr>key&gt;</code> | <code>name</code><br><code>status_text</code><br><code>device_uid</code><br><code>model</code><br><code>last_reported_utc</code> |

![IQ Gateway diagnostics](images/iq-gateway-diagnostics.png)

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

![IQ Gateway tariff configuration](images/iq-gateway-configuration.png)

## Firmware update entity

| Entity | Type | Description |
| --- | --- | --- |
| `update.enphase_site_<site_id>_gateway_firmware` | `Update entity` | Advisory firmware version status with locale-aware release-note links when catalog metadata is available. |

The entity is status-only. Home Assistant install requests are rejected because Enphase controls firmware rollout.

## Attributes

| Attribute(s) | Applies to | Description |
| --- | --- | --- |
| `storm_alert_active`, `critical_alert_override`, `storm_alert_count`, `storm_alerts` | Storm Alert | Active alert state and sanitized alert metadata. |
| `effective_profile`, `configured_profile`, `requested_profile`, `pending`, `available_profile_keys` | System Profile Status | Current, selected, and pending battery profile state plus available options. |
| `source`, `raw_states`, `grid_outage_context_supported`, `is_grid_outage`, `show_grid_connect`, `has_battery`, `is_sunlight_backup`, `grid_control_supported`, `grid_toggle_allowed` | Grid Mode | Gateway/battery grid-outage context and whether grid toggling is currently possible. |
| `grid_toggle_pending`, `blocked_reasons`, `active_download`, `grid_outage_check` | Grid Control Status | OTP/grid-control readiness and guardrail details. |
| `total_devices`, `connected_devices`, `status_counts`, `model_summary`, `firmware_summary`, `ip_address` | Gateway Status | Gateway inventory health and fleet summary, including the primary gateway LAN IP when Enphase exposes it. |
| `meter_name`, `meter_type`, `serial_number`, `connected`, `meter_attributes` | Production Meter, Consumption Meter | Meter identity, connectivity, and normalized source payload metadata. |
| `terminal_descriptions` and terminal values | System Controller | System-controller terminal diagnostics when Enphase exposes them. |
| `members`, `contacts`, `unmatched_settings`, `last_reported_utc` | Dry Contacts | Aggregated dry-contact members, settings matches, and reporting metadata. |
| `rate`, `formatted_rate`, `tariff_locator`, `season_id`, `period_type` | Tariff rate entities | Tariff value, display metadata, and the locator used for edits. |
| `catalog_source_scope`, `catalog_generated_at`, `catalog_last_error`, `installed_version_history` | Gateway Firmware | Firmware catalog selection metadata plus up to 10 observed installed-version history entries. |

## Notes

### Controls and access

- `System Profile` availability depends on battery capability, profile options, and confirmed owner or installer write access exposed by Enphase.
- Site-level Storm Guard control stays hidden for read-only accounts even if inventory indicates battery support.
- If grid-control capability is stale or unsupported, related entities become unavailable.

### Diagnostics

- `Grid Control Status` exposes guard attributes such as `blocked_reasons`, `active_download`, `sunlight_backup_system_check`, and `grid_outage_check`.
- `Grid Mode` uses the gateway/battery grid-outage context endpoint. When `grid_outage_context_supported` is `true`, `is_grid_outage: true` maps to `off_grid` and `is_grid_outage: false` maps to `on_grid`.
- `Gateway Status` can expose `ip_address` from gateway inventory or system-dashboard metadata. Treat it as sensitive LAN metadata when sharing screenshots or diagnostics.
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

## Related pages

- [Grid Control OTP Workflow](Grid-Control-OTP)
- [Using the Integration](Using-the-Integration#update-tariff-action)
- [IQ Battery Device](IQ-Battery)
