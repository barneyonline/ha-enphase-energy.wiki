# IQ EV Charger Device

One **IQ EV Charger** device is created per charger serial when EV chargers are enabled/present.

## Controls

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `switch.<charger_name>_charging` | Switch | Main start/stop charging control. | `on`, `off` | `on`: request/start charging session. `off`: stop charging session. |
| `button.<charger_name>_start_charging` | Button | Explicit start action. | Stateless action (press only). | Starts charging using current mode and configured amps logic. |
| `button.<charger_name>_stop_charging` | Button | Explicit stop action. | Stateless action (press only). | Stops active charging. |
| `select.<charger_name>_charge_mode` | Select | Charging mode selector. | `Manual`, `Scheduled`, plus `Green` or `Smart` depending on site context. | `Manual`: immediate/manual charging behavior. `Scheduled`: follow Enphase schedule. The third option reflects Enphase's solar-led mode label for the current site context. |
| `number.<charger_name>_charging_amps` | Number | Requested charging current setpoint. | Integer amps; dynamic `min_amp..max_amp` (`1A` step). | Desired amps setpoint used on start (or session restart when already charging). |
| `switch.<charger_name>_storm_guard_evse_charge` | Switch | Storm Guard EV full-charge preference. | `on`, `off` | `on`: allow Storm Guard EV charging preference. `off`: disable preference. |
| `switch.<charger_name>_use_battery_for_ev_charging` | Switch | Green-mode battery supplementation toggle. | `on`, `off` | `on`: allow battery use in Green mode (when supported). |
| `switch.<charger_name>_auth_via_app` | Switch | App authentication requirement toggle. | `on`, `off` | `on`: app auth required before charging. `off`: app auth not required. Appears when the charger reports app-auth support and the auth-settings service is reachable. |

## EV charger scheduler editor controls

These entities appear when **EV Charger Scheduler** is enabled and Enphase exposes editable charger schedules.

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `select.<charger_name>_schedule` | Select | Pick an existing charger schedule slot or switch into create mode. | Existing slot labels such as `08:00-09:30 (24 A)` plus `Create new schedule`. | Selects which Enphase `CUSTOM` slot the editor is currently showing. |
| `time.<charger_name>_schedule_start_time` | Time | Start time for the selected/new schedule slot. | `HH:MM` local time. | Start boundary for the current editor form. |
| `time.<charger_name>_schedule_end_time` | Time | End time for the selected/new schedule slot. | `HH:MM` local time. | End boundary for the current editor form. |
| `switch.<charger_name>_schedule_monday` through `switch.<charger_name>_schedule_sunday` | Switch | Weekday flags for the selected/new slot. | `on`, `off` | `on`: include that weekday in the current slot. |
| `button.<charger_name>_schedule_refresh` | Button | Reload charger schedule slots from Enphase. | Stateless action (press only). | Refreshes the editor after app/cloud changes. |
| `button.<charger_name>_schedule_save` | Button | Save the current editor form. | Stateless action (press only). | Creates or updates the selected `CUSTOM` slot. |
| `button.<charger_name>_schedule_delete` | Button | Delete the selected slot. | Stateless action (press only). | Removes the currently selected slot; unavailable in create mode. |

## Sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `binary_sensor.<charger_name>_plugged_in` | Binary Sensor | Vehicle plug connection state. | `on`, `off` | `on`: connector plugged to vehicle. `off`: unplugged. |
| `binary_sensor.<charger_name>_charging` | Binary Sensor | Charging state. | `on`, `off` | `on`: charger delivering power. `off`: not actively charging. |
| `sensor.<charger_name>_connector_status` | Sensor | Connector state from charger/session payload. | Common values: `AVAILABLE`, `CHARGING`, `FINISHING`, `SUSPENDED`, `SUSPENDED_EV`, `SUSPENDED_EVSE`, `FAULTED`, `PLUGGED`, `CONNECTED`, `DISCONNECTED`, `UNPLUGGED`, `OCCUPIED`; backend pass-through values may appear. | Connector/session status used for automation and diagnostics. |
| `sensor.<charger_name>_charge_mode` | Sensor | Effective/preferred charger mode from payload. | Common values: `MANUAL_CHARGING`, `SCHEDULED_CHARGING`, `GREEN_CHARGING`, `SMART_CHARGING`, `IMMEDIATE`, `IDLE`; backend pass-through values may appear. | Current mode state reported by cloud payloads/cached mode logic. |
| `sensor.<charger_name>_set_amps` | Sensor | Effective amp setpoint view. | Integer amps. During safe-limit while charging, forces `8A`. | Shows current setpoint with safe-limit handling and charger constraints. |
| `sensor.<charger_name>_power` | Sensor | Estimated active charging power. | Numeric watts (`W`). | Derived from lifetime-energy deltas with throughput capping and charging-state guards. |
| `sensor.<charger_name>_last_session` | Sensor | Last/active session energy summary. | Numeric `kWh` (state) plus detailed session attributes. | Last completed session (or active realtime session when charging). |
| `sensor.<charger_name>_lifetime_energy` | Sensor | Charger lifetime energy total. | Numeric `kWh` total-increasing. | Monotonic lifetime energy with jitter/drop guards and reset tracking. |
| `sensor.<charger_name>_storm_guard` | Sensor | Charger Storm Guard mirror state. | `Enabled`, `Disabled`, `Updating` | `Updating` while write is pending; otherwise enabled/disabled state. |
| `sensor.<charger_name>_charger_authentication` | Sensor | Charging authentication requirement summary. | `enabled`, `disabled`, or `unknown`/`unavailable` | Whether auth is required for sessions (`enabled`) or not (`disabled`). |

## Connector status reference

`sensor.<charger_name>_connector_status` commonly reports:

| Status | Meaning |
| --- | --- |
| `AVAILABLE` | Charger is idle and ready for a session. |
| `CHARGING` | Energy is actively flowing to the EV. |
| `FINISHING` | Session is finalizing/tapering while still connected. |
| `SUSPENDED` | Firmware-reported pause while session remains active. |
| `SUSPENDED_EV` | Vehicle-requested pause. |
| `SUSPENDED_EVSE` | Charger/site-requested pause (for example load, schedule, or solar constraints). |
| `FAULTED` | Fault condition that may require user or installer action. |
| `PLUGGED` / `CONNECTED` / `OCCUPIED` | Connector is engaged with a vehicle/port state but may not be charging yet. |
| `DISCONNECTED` / `UNPLUGGED` | Connector is not engaged. |

Other backend pass-through values can appear on some firmware versions.

## Diagnostic sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `binary_sensor.<charger_name>_connectivity` | Binary Sensor | Charger connectivity state. | `on`, `off` | `on`: connected/reachable. `off`: not connected. |
| `sensor.<charger_name>_electrical_phase` | Sensor | Charger electrical phase mode. | `Single Phase`, `Three Phase`, or backend pass-through value. | Phase mode with DLB state attributes plus preserved phase-switch configuration when the charger config endpoint reports it. |
| `sensor.<charger_name>_last_reported` | Sensor (timestamp) | Last charger telemetry report timestamp. | Timestamp or `unknown`/`unavailable`. | Last seen report time from summary/status payloads, with extra attributes for charger config and preserved gateway connectivity metadata when available. |
| `sensor.<charger_name>_charger_status` | Sensor | Normalized charger status text. | Any non-empty normalized status string; for example `Normal`, `Faulted`, `Suspended`, `Offline`. | Charger status text normalized from raw status fields. |
| `sensor.ev_chargers_inventory` | Sensor | EV charger inventory summary. | Integer count (`0..n`). | Active EV charger count; attributes include member list, status/model summaries, and metadata. |

## Notes

- Scheduler editor entities appear only when scheduler support is enabled and Enphase slots are present.
- The charger schedule editor works on Enphase `CUSTOM` slots only; `OFF_PEAK` slots are skipped.
- The current editor does not expose a dedicated schedule-limit entity. Existing slot amp limits are preserved, and create mode seeds new slots from the charger's current/default charging amps.
- Start/stop controls can return quickly while cloud state catches up; the integration runs fast refresh after toggles.
- Charger energy refreshes request Enphase daily-energy data for the active site-local day explicitly, which restores updates on sites that reject daily timeseries requests without `start_date`.
- Charger diagnostic attributes now retain more charger-config metadata, including phase-switch configuration, default charge level, and preserved gateway connectivity details, when Enphase exposes them.
- Charger auth/config handling is more resilient to partial or variant payloads, so `Auth via App`, `Charger Authentication`, and related diagnostic attributes stay available on more sites instead of dropping out during transient backend differences.
- If related endpoints are degraded, affected features continue with degraded behavior and a Repair issue is raised (for example `scheduler_unavailable`, `session_history_unavailable`, `auth_settings_unavailable`); see [Degraded Enphase subservices](Troubleshooting-and-Support#degraded-enphase-subservices).
