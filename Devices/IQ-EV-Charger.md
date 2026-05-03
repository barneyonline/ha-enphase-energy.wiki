<img src="images/banners/iq-ev-charger.svg" alt="IQ EV Charger Device banner" width="100%">

One **IQ EV Charger** device is created per charger serial when EV chargers are enabled/present.

## Contents

- [Where to find it](#where-to-find-it)
- [Controls](#controls)
- [EV charger scheduler editor controls](#ev-charger-scheduler-editor-controls)
- [Sensors](#sensors)
- [Connector status reference](#connector-status-reference)
- [Diagnostic sensors](#diagnostic-sensors)
- [Firmware update entity](#firmware-update-entity)
- [Notes](#notes)
- [Runtime behavior](#runtime-behavior)
- [Storm Guard and green charging](#storm-guard-and-green-charging)
- [Charger authentication](#charger-authentication)
- [Scheduler workflow](#scheduler-workflow)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Enphase Energy -> Devices -> your **IQ EV Charger** device.

> **Safe-limit behavior:** An `8 A` value alone does not prove safe mode. Check the `Set Amps` attributes `safe_limit_active` and `safe_limit_state`.

## Controls

| Entity | Type | Description |
| --- | --- | --- |
| `switch.<charger_name>_charging` | `Switch` | Main start/stop control for charging sessions. `on` requests charging; `off` stops charging. |
| `button.<charger_name>_start_charging` | `Button` | Explicit start action using the current mode and configured amps. |
| `button.<charger_name>_stop_charging` | `Button` | Explicit stop action for the active session. |
| `select.<charger_name>_charge_mode` | `Select` | Chooses charger behavior. Options include `Manual`, `Scheduled`, and a solar-led third mode shown as `Green` or `Smart` depending on site context. |
| `number.<charger_name>_charging_amps` | `Number` | Requested charge-current setpoint. Uses dynamic charger limits with `1A` steps. |
| `switch.<charger_name>_storm_guard_evse_charge` | `Switch` | Enables or disables the charger-side Storm Guard EV full-charge preference. |
| `switch.<charger_name>_use_battery_for_ev_charging` | `Switch` | Allows Green mode to supplement solar charging with battery power when supported. |
| `switch.<charger_name>_auth_via_app` | `Switch` | Requires Enphase app authentication before charging when the charger and auth-settings endpoint support it. |

## EV charger scheduler editor controls

These entities appear when **EV Charger Scheduler** is enabled and Enphase exposes editable charger schedules.

| Entity | Type | Description |
| --- | --- | --- |
| `select.<charger_name>_schedule` | `Select` | Picks an existing Enphase `CUSTOM` schedule slot or switches the editor into `Create new schedule` mode. |
| `time.<charger_name>_schedule_start_time` | `Time` | Start boundary for the selected or new slot in local `HH:MM` time. |
| `time.<charger_name>_schedule_end_time` | `Time` | End boundary for the selected or new slot in local `HH:MM` time. |
| `switch.<charger_name>_schedule_monday` through `switch.<charger_name>_schedule_sunday` | `Switch` | Weekday flags for the selected or new slot. Turn a day on to include it. |
| `button.<charger_name>_schedule_refresh` | `Button` | Reloads charger schedule slots from Enphase after app or cloud changes. |
| `button.<charger_name>_schedule_save` | `Button` | Creates or updates the currently selected `CUSTOM` slot. |
| `button.<charger_name>_schedule_delete` | `Button` | Removes the selected slot and is unavailable in create mode. |

## Sensors

| Entity | Type | Description |
| --- | --- | --- |
| `binary_sensor.<charger_name>_plugged_in` | `Binary sensor` | Vehicle connection state. `on` means the connector is plugged into the EV. |
| `binary_sensor.<charger_name>_charging` | `Binary sensor` | Active charging state. `on` means the charger is delivering power. |
| `sensor.<charger_name>_connector_status` | `Sensor` | Raw connector or session status for automation and diagnostics. Common values include `AVAILABLE`, `CHARGING`, `FINISHING`, `SUSPENDED`, `FAULTED`, and connected or unplugged variants. |
| `sensor.<charger_name>_charge_mode` | `Sensor` | Effective charger mode reported by cloud payloads and cached mode logic. Common values include `MANUAL_CHARGING`, `SCHEDULED_CHARGING`, `GREEN_CHARGING`, `SMART_CHARGING`, `IMMEDIATE`, and `IDLE`. |
| `sensor.<charger_name>_set_amps` | `Sensor` | Current effective amps setpoint, including charger constraints and safe-limit handling. |
| `sensor.<charger_name>_power` | `Sensor` | Estimated active charging power in watts derived from lifetime-energy deltas. |
| `sensor.<charger_name>_last_session` | `Sensor` | Last completed session or active realtime session energy summary, with detailed attributes. |
| `sensor.<charger_name>_lifetime_energy` | `Sensor` | Monotonic lifetime charging energy total in `kWh`. |
| `sensor.<charger_name>_storm_guard` | `Sensor` | Charger-side Storm Guard state. Shows `Updating` while a write is pending, otherwise `Enabled` or `Disabled`. |
| `sensor.<charger_name>_charger_authentication` | `Sensor` | Whether app or RFID authentication is required for sessions. Usually `enabled`, `disabled`, `unknown`, or `unavailable`. |

## Connector status reference

`sensor.<charger_name>_connector_status` commonly reports:

- `AVAILABLE`: Charger is idle and ready for a session.
- `CHARGING`: Energy is actively flowing to the EV.
- `FINISHING`: Session is finalizing or tapering while still connected.
- `SUSPENDED`: Firmware-reported pause while the session remains active.
- `SUSPENDED_EV`: Vehicle-requested pause.
- `SUSPENDED_EVSE`: Charger or site-requested pause, for example because of load, schedule, or solar constraints.
- `FAULTED`: Fault condition that may require user or installer action.
- `PLUGGED` / `CONNECTED` / `OCCUPIED`: Connector is engaged with a vehicle or port state but may not be charging yet.
- `DISCONNECTED` / `UNPLUGGED`: Connector is not engaged.

Other backend pass-through values can appear on some firmware versions.

## Diagnostic sensors

| Entity | Type | Description |
| --- | --- | --- |
| `binary_sensor.<charger_name>_connectivity` | `Binary sensor` | Charger reachability state. `on` means connected or reachable. |
| `sensor.<charger_name>_electrical_phase` | `Sensor` | Charger phase mode, usually `Single Phase` or `Three Phase`, with DLB and phase-switch attributes when available. |
| `sensor.<charger_name>_last_reported` | `Timestamp sensor` | Last telemetry report time, with extra charger-config and preserved gateway-connectivity metadata when available. |
| `sensor.<charger_name>_charger_status` | `Sensor` | Normalized charger status text such as `Normal`, `Faulted`, `Suspended`, or `Offline`. |
| `sensor.ev_chargers_inventory` | `Sensor` | Inventory summary showing the active EV charger count plus member, model, and status metadata. |

## Firmware update entity

- `update.<charger_name>_firmware`: `Update entity`. Advisory firmware version status with region-specific release-note links when Enphase firmware metadata and charger rollout flags are available.

## Notes

- Scheduler editor entities appear only when scheduler support is enabled and the Enphase schedule APIs are available.
- The charger schedule editor works on Enphase `CUSTOM` slots only; `OFF_PEAK` slots are skipped.
- The current editor does not expose a dedicated schedule-limit entity. Existing slot amp limits are preserved, and create mode seeds new slots from the charger's current/default charging amps.
- Start/stop controls can return quickly while cloud state catches up; the integration runs fast refresh after toggles.
- Charger energy refreshes request Enphase daily-energy data for the active site-local day explicitly, which restores updates on sites that reject daily timeseries requests without `start_date`.
- Charger diagnostic attributes retain charger-config metadata, including phase-switch configuration, default charge level, and preserved gateway connectivity details, when Enphase exposes them.
- Charger auth/config handling is more resilient to partial or variant payloads, so `Auth via App`, `Charger Authentication`, and related diagnostic attributes stay available on more sites instead of dropping out during transient backend differences.
- Firmware update entities are status-only. Home Assistant install requests are rejected with a clear error because Enphase firmware rollout is controlled by Enphase.
- If related endpoints are degraded, affected features continue with degraded behavior and a Repair issue is raised (for example `scheduler_unavailable`, `session_history_unavailable`, `auth_settings_unavailable`); see [Degraded Enphase subservices](Troubleshooting-and-Support#degraded-enphase-subservices).

## Runtime behavior

- `Connector Status` includes reason and status-info attributes for automation branching.
- Charging amps changes during an active session trigger a pause/restart so the new limit applies.
- `Charge Mode` can surface `Green` or `Smart` as the third selectable mode depending on the site's current Enphase charging context.
- Effective `Charge Mode` also considers Enphase charger status `mode` values, so manual override/status states do not get misreported as green charging when the preference payload lags behind.
- Safe-limit mode is surfaced via `Set Amps` attributes (`safe_limit_state`, `safe_limit_active`).
- In safe-limit mode, `Charging Amps` / `Set Amps` report the charger-specific safe-limit current instead of assuming a fixed `8 A` value.
- Start and stop actions require the EV to be plugged in.
- Start failures trigger fast refresh so dashboard and switch state reverts quickly.
- `enphase_ev.trigger_message` only accepts supported OCPP message names. Advanced diagnostic, firmware, or boot trigger messages require `confirm_advanced: true`.

## Storm Guard and green charging

The charger exposes charger-side Storm Guard and green-charging helpers, while site-wide storm controls remain on [IQ Gateway Device](IQ-Gateway).

Availability notes:

- `Storm Guard EV Charge` is exposed per charger but backs a site-level preference.
- While a Storm Guard write is pending, the `Storm Guard` charger sensor can show `Updating`.
- `Use Battery for EV Charging` appears only for chargers that report support. When enabled and charge mode is `Green`, charging can supplement solar with battery power.

![Storm Guard EV Charge switch](images/storm-guard-ev-charge-switch.png)
![Storm Guard State sensor](images/storm-guard-state-sensor.png)
![Use Battery for EV Charging switch](images/use-battery-for-ev-charging.png)

## Charger authentication

The integration exposes **Charger Authentication** plus **Auth via App** controls on supported chargers.

- `Charger Authentication` indicates whether app or RFID authentication is required or supported.
- `Auth via App` toggles app-based authentication directly in Home Assistant.
- If Enphase authentication-settings APIs are degraded, these controls can become temporarily unavailable; see [Troubleshooting and Support](Troubleshooting-and-Support#degraded-enphase-subservices).

![Auth via App switch](images/auth-via-app-switch.png)
![Charger Authentication sensor details](images/charger-authentication-sensor.png)

## Scheduler workflow

Enable charger schedule editing from integration options:

| Step | Screenshot |
| --- | --- |
| 1. Open integration options for **Enphase Energy**. | <img src="images/options-bottom.png" alt="Options dialog showing scheduler toggles" width="420"> |
| 2. Enable **EV Charger Scheduler**. | <img src="images/options-scheduler-enabled.png" alt="EV Charger Scheduler enabled" width="420"> |
| 3. Save and wait for sync. | <img src="images/options-saved-success.png" alt="Options saved successfully" width="420"> |

When enabled, each supported **IQ EV Charger** device gets an on-device schedule editor. The current surface is:

- `select.<charger>_schedule`
- `time.<charger>_schedule_start_time`
- `time.<charger>_schedule_end_time`
- `switch.<charger>_schedule_monday` through `switch.<charger>_schedule_sunday`
- `button.<charger>_schedule_refresh`
- `button.<charger>_schedule_save`
- `button.<charger>_schedule_delete`

The schedule selector lists existing Enphase `CUSTOM` slots using labels like `08:00-09:30 (24 A)`.

| Step | Screenshot |
| --- | --- |
| 1. To create a new slot, select **Create new schedule**, set weekdays and start/end times, then save. | <img src="images/evse-schedule-editor.png" alt="EV charger schedule editor" width="420"> |

### Editing notes

- Edit the selected slot's weekdays and start/end time directly on the charger device.
- Use **Schedule Save** to write the current form back to Enphase.
- Use **Schedule Delete** to remove the selected slot.
- Use **Schedule Refresh** if Enphase or the mobile app changed schedules out of band.
- Charge mode selection can still fail with `Enable at least one schedule before selecting Scheduled charging` if all slots are disabled or missing upstream.

### Scheduler troubleshooting

- If charger schedules do not appear, confirm **EV Charger Scheduler** is enabled and wait for a cycle.
- Open the charger device and look for `Schedule`, `Schedule Save`, and weekday entities; the integration no longer creates Home Assistant `schedule` helpers for charger schedules.
- If Enphase returns a login page while schedule data is being fetched, the integration treats it as an authentication failure. Check Repairs for `reauth_required` or `auth_blocked` before retrying repeatedly.

## Related pages

- [Using the Integration](Using-the-Integration#services-actions)
- [Automation Examples](Automation-Examples)
- [Troubleshooting and Support](Troubleshooting-and-Support#charging-at-8a-safe-mode)
