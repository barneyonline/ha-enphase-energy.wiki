# IQ Gateway Device

The **IQ Gateway** device hosts gateway diagnostics, optional IQ Energy Router diagnostics, system-controller and grid-control entities, and several battery/storm related controls and sensors.

## Controls

- `switch.enphase_site_<site_id>_storm_guard`: `Switch`. Enables or disables site-level Storm Guard behavior.
- `select.enphase_site_<site_id>_system_profile`: `Select`. Chooses the active Enphase battery profile. Common options are `Self-Consumption`, `Savings`, and `Full Backup`, with site-specific additions when exposed.
- `button.enphase_site_<site_id>_cancel_pending_profile_change`: `Button`. Cancels a pending battery profile update.
- `button.enphase_site_<site_id>_storm_alert_opt_out`: `Button`. Opts out all currently active storm alerts for the site.
- `button.enphase_site_<site_id>_request_grid_toggle_otp`: `Button`. Requests OTP delivery by email or SMS for a later grid mode change.
- `enphase_ev.request_grid_toggle_otp`: `Service`. Service equivalent of the OTP request button for the selected site.
- `enphase_ev.set_grid_mode`: `Service`. Changes site grid mode using OTP validation. Requires `mode` (`on_grid` or `off_grid`) and a 4-digit `otp`.

## Sensors

- `sensor.enphase_site_<site_id>_storm_alert`: `Sensor`. Site storm alert state. `active` means one or more non-opted-out alerts are active; `inactive` means none are active.
- `sensor.enphase_site_<site_id>_system_profile_status`: `Sensor`. Effective or pending battery profile state. Shows `Updating...` while a profile write is pending, otherwise the current profile label.
- `sensor.enphase_site_<site_id>_grid_mode`: `Sensor`. Effective site grid mode: `on_grid`, `off_grid`, or `unknown` for mixed or unsupported raw states.
- `sensor.enphase_site_<site_id>_grid_control_status`: `Sensor`. Grid-toggle readiness state. Common values are `ready`, `blocked`, `pending`, `unknown`, or `unavailable`, with `blocked_reasons` attributes for guard failures.

## Diagnostic sensors

- `sensor.enphase_site_<site_id>_gateway_status`: `Sensor`. Overall gateway fleet connectivity summary: `Online`, `Offline`, `Degraded`, or `Unknown`.
- `sensor.enphase_site_<site_id>_gateway_last_reported`: `Timestamp sensor`. Most recent telemetry report time across gateway inventory members.
- `sensor.enphase_site_<site_id>_production_meter`: `Sensor`. Production-meter diagnostic status sourced from gateway inventory. Usually `Normal`, `Warning`, `Error`, `Not Reporting`, or `Unknown`.
- `sensor.enphase_site_<site_id>_consumption_meter`: `Sensor`. Consumption-meter diagnostic status sourced from gateway inventory. Usually `Normal`, `Warning`, `Error`, `Not Reporting`, or `Unknown`.
- `sensor.enphase_site_<site_id>_system_controller`: `Sensor`. System-controller diagnostic summary sourced from gateway inventory. Usually `Normal`, `Warning`, `Error`, `Not Reporting`, or `Unknown`.
- `sensor.enphase_site_<site_id>_dry_contacts`: `Sensor`. Optional aggregated dry-contact diagnostics with per-contact metadata in attributes.
- `sensor.enphase_site_<site_id>_gateway_iq_energy_router_<member_key>`: `Sensor`. Optional per-member IQ Energy Router diagnostic sensor exposed from compatible HEMS or gateway inventory payloads.

## Firmware update entity

- `update.enphase_site_<site_id>_gateway_firmware`: `Update entity`. Advisory firmware version status with locale-aware release-note links when catalog metadata is available.

## Notes

- `System Profile` availability depends on battery capability, profile options, and confirmed owner or installer write access exposed by Enphase.
- Site-level Storm Guard control also stays hidden for read-only accounts even if inventory indicates battery support.
- `sensor.enphase_site_<site_id>_grid_control_status` exposes guard attributes such as `blocked_reasons`, `active_download`, `sunlight_backup_system_check`, and `grid_outage_check`.
- If grid-control capability is stale or unsupported, related entities become unavailable.
- Dry-contact metadata can also appear in IQ Gateway diagnostic attributes when provided by backend inventory payloads.
- Retired IQ Energy Router inventory members are skipped and do not create diagnostic entities.
- System-controller inventory health is exposed through `sensor.enphase_site_<site_id>_system_controller`.
- Legacy standalone dry-contact and system-controller documentation is normalized back onto the **IQ Gateway** page for current installs.
- Firmware update entities are status-only. Home Assistant install requests are rejected with a clear error because Enphase firmware rollout is controlled by Enphase.
