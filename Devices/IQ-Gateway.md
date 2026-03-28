# IQ Gateway Device

The **IQ Gateway** device hosts gateway diagnostics, optional IQ Energy Router diagnostics, and several battery/storm related controls and sensors.

## Controls

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `switch.enphase_site_<site_id>_storm_guard` | Switch | Enable/disable Storm Guard behavior at site level. | `on`, `off` | `on`: Storm Guard enabled. `off`: Storm Guard disabled. |
| `select.enphase_site_<site_id>_system_profile` | Select | Select site battery profile exposed by Enphase. | Common options: `Self-Consumption`, `Savings`, `Full Backup`; optional additional profile labels if backend exposes them. | Chooses active profile. Option list is dynamic by site capabilities and account permissions. |
| `button.enphase_site_<site_id>_cancel_pending_profile_change` | Button | Cancel a pending battery profile write. | Stateless action (press only). | Cancels pending profile update when one is waiting. |
| `button.enphase_site_<site_id>_storm_alert_opt_out` | Button | Opt out all currently active storm alerts. | Stateless action (press only). | Sends opt-out calls for active alerts; no-op if none active. |

## Sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `sensor.enphase_site_<site_id>_storm_alert` | Sensor | Site storm alert state. | `active`, `inactive` | `active`: one or more active non-opted-out storm alerts. `inactive`: no active alerts. |
| `sensor.enphase_site_<site_id>_system_profile_status` | Sensor | Effective/pending battery profile state. | `Updating...` or a profile label such as `Self-Consumption`, `Savings`, `Full Backup`, or backend-specific label. | `Updating...` means a profile write is pending; otherwise current effective profile label. |

## Diagnostic sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `sensor.enphase_site_<site_id>_gateway_status` | Sensor | Overall gateway fleet connectivity summary. | `Online`, `Offline`, `Degraded`, `Unknown` | `Online`: all known members connected. `Offline`: none connected and some disconnected. `Degraded`: partial connectivity. `Unknown`: no reliable connectivity classification yet. |
| `sensor.enphase_site_<site_id>_gateway_last_reported` | Sensor (timestamp) | Most recent last-reported timestamp among gateway members. | Timestamp or `unknown`/`unavailable`. | Latest telemetry timestamp from gateway inventory members. |
| `sensor.enphase_site_<site_id>_production_meter` | Sensor | Production-meter diagnostic status. | Common values: `Normal`, `Warning`, `Error`, `Not Reporting`, `Unknown`; backend text may pass through. | Status text from the production meter member in gateway inventory. |
| `sensor.enphase_site_<site_id>_consumption_meter` | Sensor | Consumption-meter diagnostic status. | Common values: `Normal`, `Warning`, `Error`, `Not Reporting`, `Unknown`; backend text may pass through. | Status text from the consumption meter member in gateway inventory. |
| `sensor.enphase_site_<site_id>_system_controller` | Sensor | System-controller diagnostics summary sourced from gateway inventory. | Common values: `Normal`, `Warning`, `Error`, `Not Reporting`, `Unknown`; backend text may pass through. | Status text for detected system-controller member. |
| `sensor.enphase_site_<site_id>_dry_contacts` | Sensor (optional) | Aggregated dry-contact diagnostics sourced from gateway inventory. | Combined status text (for example `Closed | Open`) or `unknown`/`unavailable` when no contact members are available. | Includes per-contact metadata in attributes (`contacts`, `member_count`, and optional visible/enabled/in-use counts when present in payloads). |
| `sensor.enphase_site_<site_id>_gateway_iq_energy_router_<member_key>` | Sensor (optional) | IQ Energy Router member diagnostics. | Common values: `Normal`, `Warning`, `Error`, `Not Reporting`, `Unknown`; backend text may pass through. | One sensor per active IQ Energy Router member exposed from dedicated HEMS inventory or compatible gateway inventory payloads. |

## Notes

- Some grid-control entities can move to the **IQ System Controller** device when that device is available.
- `System Profile` availability depends on battery capability, profile options, and confirmed owner or installer write access exposed by Enphase.
- Site-level Storm Guard control also stays hidden for read-only accounts even if inventory indicates battery support.
- Dry-contact metadata can also appear in IQ Gateway diagnostic attributes when provided by backend inventory payloads.
- Retired IQ Energy Router inventory members are skipped and do not create diagnostic entities.
- Legacy standalone dry-contact entries are normalized back onto the **IQ Gateway** device during migration/refresh.
