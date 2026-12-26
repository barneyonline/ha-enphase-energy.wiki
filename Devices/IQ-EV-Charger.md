<img src="images/banners/energy-manager/iq-ev-charger.png" alt="IQ EV Charger" width="100%">

One **IQ EV Charger** device is created per charger serial when EV chargers are enabled/present.

## Contents

- [Where to find it](#where-to-find-it)
- [Device views](#device-views)
- [Controls](#controls)
- [EV charger scheduler editor controls](#ev-charger-scheduler-editor-controls)
- [Sensors](#sensors)
- [Connector status reference](#connector-status-reference)
- [Diagnostic sensors](#diagnostic-sensors)
- [Firmware update entity](#firmware-update-entity)
- [Attributes](#attributes)
- [Notes](#notes)
  - [Action targets and reload recovery](#action-targets-and-reload-recovery)
  - [Scheduler](#scheduler)
  - [Cloud refresh and diagnostics](#cloud-refresh-and-diagnostics)
  - [Firmware and degraded services](#firmware-and-degraded-services)
- [Runtime behavior](#runtime-behavior)
- [Storm Guard and green charging](#storm-guard-and-green-charging)
- [Charger authentication](#charger-authentication)
- [Scheduler workflow](#scheduler-workflow)
  - [Editing notes](#editing-notes)
  - [Scheduler troubleshooting](#scheduler-troubleshooting)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Energy Manager for Enphase -> Devices -> your **IQ EV Charger** device.

> **Safe mode:** Safe mode is a charger-side protection or load-management state reported by Enphase through `safe_limit_state`. It is only surfaced for charger configurations where Enphase returns safe-limit state and dynamic current-limit metadata, such as installations with charger-side load management or protection behavior. When safe mode is active during charging, the integration reports the effective charger limit on `Charging Amps` and `Set Amps`, but it does not save that limited value as the desired charging setpoint. Check `safe_limit_active`, `safe_limit_state`, and `min_amp` on `Set Amps` to confirm the state and limit being reported.

## Device views

| View | Screenshot |
| --- | --- |
| **Controls** show charging, mode, current-limit, authentication, Storm Guard, and battery-assisted charging controls. | <a href="images/iq-ev-charger-controls-v5.png" target="_blank" rel="noopener"><img src="images/iq-ev-charger-controls-v5.png" alt="Charger Controls showing Charging switch, mode, amps and supported preferences. Start Charging/Stop Charging buttons absent." width="420"></a> |
| **Sensors** show connector state, charging state, session energy, lifetime energy, and charger status. | <a href="images/iq-ev-charger-sensors-v5.png" target="_blank" rel="noopener"><img src="images/iq-ev-charger-sensors-v5.png" alt="Charger Sensors with Vehicle Connection replacing Plugged In and confirmed Storm Guard/mode/session values." width="420"></a> |
| **Diagnostic** shows charger health, connectivity, electrical phase, firmware status, and last report time. | <a href="images/iq-ev-charger-diagnostics-v5.png" target="_blank" rel="noopener"><img src="images/iq-ev-charger-diagnostics-v5.png" alt="Charger Diagnostic card with Connectivity, Last Reported and Update Status plus electrical/firmware/status entities." width="420"></a> |

## Controls

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Charging | `Switch` | Main start/stop control for charging sessions. `on` requests charging; `off` stops charging. | <code>switch.<wbr>&lt;charger_<wbr>name&gt;_<wbr>charging</code> | - |
| Charge Mode | `Select` | Chooses charger behavior. Options include `Manual`, `Scheduled`, and the `Green` and/or `Smart` solar modes advertised for that charger. Solar choices remain available while Manual or Scheduled is active. | <code>select.<wbr>&lt;charger_<wbr>name&gt;_<wbr>charge_<wbr>mode</code> | - |
| Charging Amps | `Number` | Requested charge-current setpoint. Uses dynamic charger limits with `1A` steps. | <code>number.<wbr>&lt;charger_<wbr>name&gt;_<wbr>charging_<wbr>amps</code> | - |
| Default Charge Level | `Number` | Persistent charger default current used by Enphase when the charger config endpoint exposes `DefaultChargeLevel`. Uses the charger's discovered amp limits and step size. | <code>number.<wbr>&lt;charger_<wbr>name&gt;_<wbr>default_<wbr>charge_<wbr>level</code> | <code>min_amp</code><br><code>max_amp</code><br><code>max_current</code><br><code>amp_granularity</code><br><code>charging_amps</code><br><code>default_charge_level_supported_source</code> |
| Storm Guard EVSE Charge | `Switch` | Enables or disables the charger-side Storm Guard EV full-charge preference. | <code>switch.<wbr>&lt;charger_<wbr>name&gt;_<wbr>storm_<wbr>guard_<wbr>evse_<wbr>charge</code> | - |
| Use Battery for EV Charging | `Switch` | Allows Green mode to supplement solar charging with battery power on legacy sites. On supported sites, controls one battery-use preference shared by all EV chargers. | <code>switch.<wbr>&lt;charger_<wbr>name&gt;_<wbr>use_<wbr>battery_<wbr>for_<wbr>ev_<wbr>charging</code> | - |
| Minimum battery for EV charging | `Number` | Shared EV battery threshold on the **IQ Battery** device. Uses the site-reported minimum, 1% steps, and a 100% ceiling. Separate from Battery Reserve. | Select the actual entity ID on **IQ Battery**. | - |
| Auth Via App | `Switch` | Requires Enphase app authentication before charging when the charger and auth-settings endpoint support it. | <code>switch.<wbr>&lt;charger_<wbr>name&gt;_<wbr>auth_<wbr>via_<wbr>app</code> | - |

## EV charger scheduler editor controls

These entities appear when **EV Charger Scheduler** is enabled and Enphase exposes editable charger schedules.

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Schedule | `Select` | Picks an existing Enphase `CUSTOM` schedule slot or switches the editor into `Create new schedule` mode. | <code>select.<wbr>&lt;charger_<wbr>name&gt;_<wbr>schedule</code> | - |
| Schedule Start Time | `Time` | Start boundary for the selected or new slot in local `HH:MM` time. | <code>time.<wbr>&lt;charger_<wbr>name&gt;_<wbr>schedule_<wbr>start_<wbr>time</code> | - |
| Schedule End Time | `Time` | End boundary for the selected or new slot in local `HH:MM` time. | <code>time.<wbr>&lt;charger_<wbr>name&gt;_<wbr>schedule_<wbr>end_<wbr>time</code> | - |
| Schedule Weekdays | `Switch` | Weekday flags for the selected or new slot. Turn a day on to include it. | <code>switch.<wbr>&lt;charger_<wbr>name&gt;_<wbr>schedule_<wbr>monday</code> through <code>switch.<wbr>&lt;charger_<wbr>name&gt;_<wbr>schedule_<wbr>sunday</code> | - |
| Schedule Refresh | `Button` | Reloads charger schedule slots from Enphase after app or cloud changes. | <code>button.<wbr>&lt;charger_<wbr>name&gt;_<wbr>schedule_<wbr>refresh</code> | - |
| Schedule Save | `Button` | Creates or updates the currently selected `CUSTOM` slot. | <code>button.<wbr>&lt;charger_<wbr>name&gt;_<wbr>schedule_<wbr>save</code> | - |
| Schedule Delete | `Button` | Removes the selected slot and is unavailable in create mode. | <code>button.<wbr>&lt;charger_<wbr>name&gt;_<wbr>schedule_<wbr>delete</code> | - |

## Sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Vehicle Connection | `Binary sensor` | Vehicle connection state. `on` means the connector is plugged into the EV. | <code>binary_<wbr>sensor.<wbr>&lt;charger_<wbr>name&gt;_<wbr>plugged_<wbr>in</code> | - |
| Charging | `Binary sensor` | Active charging state. `on` means the charger is delivering power. | <code>binary_<wbr>sensor.<wbr>&lt;charger_<wbr>name&gt;_<wbr>charging</code> | - |
| Connector Status | `Sensor` | Raw connector or session status for automation and diagnostics. Common values include `AVAILABLE`, `CHARGING`, `FINISHING`, `SUSPENDED`, `FAULTED`, and connected or unplugged variants. | <code>sensor.<wbr>&lt;charger_<wbr>name&gt;_<wbr>connector_<wbr>status</code> | <code>status_reason</code><br><code>connector_status_info</code> |
| Charge Mode | `Sensor` | Effective charger mode reported by cloud payloads and cached mode logic. Common values include `MANUAL_CHARGING`, `SCHEDULED_CHARGING`, `GREEN_CHARGING`, `SMART_CHARGING`, `IMMEDIATE`, and `IDLE`. | <code>sensor.<wbr>&lt;charger_<wbr>name&gt;_<wbr>charge_<wbr>mode</code> | <code>preferred_mode</code><br><code>effective_mode</code><br><code>schedule_status</code><br><code>schedule_days</code><br><code>green_battery_enabled</code> |
| Set Amps | `Sensor` | Current effective amps setpoint, including charger constraints and safe-limit handling. | <code>sensor.<wbr>&lt;charger_<wbr>name&gt;_<wbr>set_<wbr>amps</code> | <code>min_amp</code><br><code>max_amp</code><br><code>safe_limit_state</code><br><code>safe_limit_active</code><br><code>default_charge_level</code> |
| Power | `Sensor` | Measured charging watts from a fresh charger MQTT reading, otherwise a throughput-limited lifetime-energy estimate. | <code>sensor.<wbr>&lt;charger_<wbr>name&gt;_<wbr>power</code> | <code>sampled_at_utc</code><br><code>last_window_seconds</code><br><code>method</code><br><code>actual_charging</code> |
| Last Session | `Sensor` | Last completed session or active realtime session energy summary, with detailed attributes. | <code>sensor.<wbr>&lt;charger_<wbr>name&gt;_<wbr>last_<wbr>session</code> | <code>plugged_in_at</code><br><code>plugged_out_at</code><br><code>energy_consumed_kwh</code><br><code>session_cost</code><br><code>session_duration_min</code> |
| Lifetime Energy | `Sensor` | Monotonic lifetime charging energy total in `kWh`. | <code>sensor.<wbr>&lt;charger_<wbr>name&gt;_<wbr>lifetime_<wbr>energy</code> | <code>sampled_at_utc</code><br><code>last_reset_value</code><br><code>last_reset_at</code> |
| Storm Guard | `Sensor` | Charger-side Storm Guard state. Shows the confirmed `Enabled` or `Disabled` setting; write progress is separate in Update Status. | <code>sensor.<wbr>&lt;charger_<wbr>name&gt;_<wbr>storm_<wbr>guard</code> | - |
| Charger Authentication | `Sensor` | Whether app or RFID authentication is required for sessions. Usually `enabled`, `disabled`, `unknown`, or `unavailable`. | <code>sensor.<wbr>&lt;charger_<wbr>name&gt;_<wbr>charger_<wbr>authentication</code> | <code>app_auth_enabled</code><br><code>rfid_auth_enabled</code><br><code>app_auth_supported</code><br><code>plug_and_charge_supported</code> |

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

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Connectivity | `Binary sensor` | Charger reachability state. `on` means connected or reachable; missing reported connectivity leaves it unavailable. | <code>binary_<wbr>sensor.<wbr>&lt;charger_<wbr>name&gt;_<wbr>connectivity</code> | <code>connection</code><br><code>ip_address</code> |
| Gateway connectivity | `Binary sensor` | Local gateway link as reported in the charger summary. Missing, conflicting or failed reads show **Unknown**. | Choose Gateway connectivity on the charger. | Gateway counts, last connection event, charger report and cloud receipt times. |
| Electrical Phase | `Sensor` | Charger phase mode, usually `Single Phase` or `Three Phase`, with DLB and phase-switch attributes when available. | <code>sensor.<wbr>&lt;charger_<wbr>name&gt;_<wbr>electrical_<wbr>phase</code> | <code>phase_mode_raw</code><br><code>phase_switch_config</code><br><code>dlb_enabled</code><br><code>dlb_active</code> |
| Last Reported | `Timestamp sensor` | Last telemetry report time with compact operational connectivity attributes. Stable charger, firmware, IP, and gateway metadata moved to integration diagnostics in v4. | <code>sensor.<wbr>&lt;charger_<wbr>name&gt;_<wbr>last_<wbr>reported</code> | <code>reporting_interval</code><br><code>connection</code><br><code>is_connected</code> |
| Charger Status | `Sensor` | Normalized charger status text such as `Normal`, `Faulted`, `Suspended`, or `Offline`. | <code>sensor.<wbr>&lt;charger_<wbr>name&gt;_<wbr>charger_<wbr>status</code> | <code>offline_since</code><br><code>commissioned</code><br><code>charger_problem</code> |
| Update Status | `Diagnostic sensor` | This charger’s requested and confirmed control values, including shared Storm Guard EV preference. Remains visible through subsequent cloud read failures. | Select the actual entity in Home Assistant. | `updates` |
| EV Chargers Inventory | `Sensor` | Inventory summary showing the active EV charger count plus member, model, and status metadata. | <code>sensor.<wbr>ev_<wbr>chargers_<wbr>inventory</code> | <code>type_key</code><br><code>device_count</code><br><code>devices</code><br><code>status_counts</code><br><code>model_summary</code> |

<a href="images/iq-ev-charger-connectivity-details-v5.png" target="_blank" rel="noopener"><img src="images/iq-ev-charger-connectivity-details-v5.png" alt="Charger Connectivity details showing Ethernet, with the network address redacted." width="420"></a>

<img src="images/gateway-connectivity-v58.jpg" width="480" alt="IQ EV Charger Gateway connectivity showing Connected and its recent history">

The charger report time can be older than the cloud receipt time. This diagnostic makes no reconnect attempts and cannot establish whether Green Charging will work.

## Firmware update entity

- `update.<charger_name>_firmware`: `Update entity`. Advisory firmware version status with region-specific release-note links when Enphase firmware metadata and charger rollout flags are available.
- Firmware update attributes include `installed_version_history`, a bounded history of the last installed firmware versions observed for this charger.

## Attributes

| Attribute(s) | Applies to | Description |
| --- | --- | --- |
| `status_reason`, `connector_status_info` | Connector Status | Backend reason or detail text for the connector state. |
| `preferred_mode`, `effective_mode`, `schedule_status`, `schedule_days`, `green_battery_enabled` | Charge Mode | Mode selection, active schedule context, and Green/Smart battery support. |
| `min_amp`, `max_amp`, `max_current`, `amp_granularity`, `charging_amps`, `default_charge_level_supported_source` | Default Charge Level | Persistent default-charge current bounds and the source that confirmed support. |
| `min_amp`, `max_amp`, `safe_limit_state`, `safe_limit_active`, `default_charge_level` | Set Amps | Charger current limits and safe-limit state. |
| `sampled_at_utc`, `last_window_seconds`, `method`, `actual_charging` | Power | Compact sample/calculation status. Restore baselines and detailed throughput inputs are kept privately rather than published as frequently changing state attributes. |
| `plugged_in_at`, `plugged_out_at`, `energy_consumed_kwh`, `session_cost`, `session_duration_min` | Last Session | Session timing, energy, cost, and duration metadata. |
| `sampled_at_utc`, `last_reset_value`, `last_reset_at` | Lifetime Energy | Lifetime-energy sample and reset detection metadata. |
| `connection`, `ip_address` | Connectivity | Charger Connection Method and IP metadata. |
| `phase_mode_raw`, `phase_switch_config`, `dlb_enabled`, `dlb_active` | Electrical Phase | Phase mode and dynamic load balancing details. |
| `reporting_interval`, `connection`, `is_connected` | Last Reported | Compact reporting and connectivity status. Use integration diagnostics for complete charger metadata. |
| `app_auth_enabled`, `rfid_auth_enabled`, `app_auth_supported`, `plug_and_charge_supported` | Charger Authentication | Authentication feature flags reported by Enphase. |

## Notes

Device information uses friendly models and full shared SKUs, links to the Enlighten site, and no longer registers a charger MAC connection. Existing custom names are preserved when cloud firmware/model metadata refreshes.

### Action targets and reload recovery

The `enphase_ev.start_charging`, `stop_charging`, and `trigger_message` actions require a Home Assistant administrator when invoked with a user context. In v4.3.0, charger entity targets resolve to their owning charger, and area/floor/label charging targets ignore unrelated devices. See [action permissions and targets](Using-the-Integration#action-permissions).

Startup enrichment preserves newer charger commands and telemetry received while background requests run. Topology changes create a fresh runtime from detached discovery data, preserving known entity discovery while the old runtime shuts down.

### Scheduler

- Scheduler editor entities appear only when scheduler support is enabled and the Enphase schedule APIs are available.
- The charger schedule editor works on Enphase `CUSTOM` slots only; `OFF_PEAK` slots are skipped.
- The current editor does not expose a dedicated schedule-limit entity. Existing slot amp limits are preserved, and create mode seeds new slots from the charger's current/default charging amps.

### Cloud refresh and diagnostics

- The Charge Mode dropdown shows the pending choice. Its sensor keeps the confirmed mode while [Update Status](Control-Updates) reports progress. An accepted response alone does not confirm charging. Stop remains available while a Start is pending, and a newer stop supersedes obsolete starts, retries, auto-resume, and amp-change restarts.
- Automatic resume requires confirmed **Manual Charging**. Scheduled Charging stays under Enphase schedule control. An explicit **Start Charging** action remains available. Superseded or rate-limited commands stop retrying.
- Charger-status HTTP 5xx failures are isolated from site polling, including degraded startup. Battery/gateway data can keep updating while charger readings and affected writes remain unavailable. Cached charger data is not presented as current or used to confirm commands. Explicit Stop remains available; automatic retries of pending commands do not establish confirmation.
- Recovery waits for fresh charger state to be ready for publication, including required storage/follow-up reads. Endpoint retry times and redacted incident history are retained through recovery/restart. See [charger-status outages](Troubleshooting-and-Support#charger-status-outages).
- An isolated successful status response with an empty charger list is treated as inconclusive. Existing IQ EV Charger entities and their last good state are preserved instead of being removed immediately. Removal requires three consecutive empty status responses and conclusive device inventory confirming that the charger is absent; a non-empty response resets the confirmation count.
- If the first charger summary payload omits current-limit details, the integration forces an extra summary refresh and reuses previously known `min_amp`, `max_amp`, `max_current`, and step metadata where possible so `Charging Amps`, `Set Amps`, and `Default Charge Level` do not remain on fallback bounds.
- Charger energy refreshes request Enphase daily-energy data for the active site-local day explicitly, which restores updates on sites that reject daily timeseries requests without `start_date`.
- Charger diagnostic attributes retain charger-config metadata, including phase-switch configuration, default charge level, and preserved gateway connectivity details, when Enphase exposes them.
- Charger auth/config handling tolerates partial or variant payloads, so `Auth via App`, `Charger Authentication`, and related diagnostic attributes stay available on more sites.
- Charger Authentication reports **Off** when Enphase returns a present authentication setting with null values, matching the Enphase app, and accepts literal `on`/`off` variants.
- `Default Charge Level` appears only after Enphase returns the `DefaultChargeLevel` config key for the charger. It writes the stored charger default; use `Charging Amps` for the immediate/session charge-current request.
- Configuration readback takes priority over the summary’s `defaultChargeLevel`, including its `disabled` label. While a default-current write awaits numeric readback, the number retains its last confirmed value; inspect the charger’s **Update Status** for requested current and progress. An acknowledgement alone does not confirm the change.
- `Set Current` reports the session setpoint from charger status. It can differ from the persistent default until Enphase reports an updated session value.

### Firmware and degraded services

- Firmware update entities are status-only. Home Assistant install requests are rejected because Enphase controls firmware rollout.
- Firmware update entities keep up to 10 installed-version history entries and add a Logbook entry when the observed installed firmware version changes.
- If related endpoints are degraded, affected features continue with degraded behavior and an optional Repair is raised when degraded-service notifications are enabled, for example `scheduler_unavailable`, `session_history_unavailable`, or `auth_settings_unavailable`.
- See [Degraded Enphase subservices](Troubleshooting-and-Support#degraded-enphase-subservices).

## Runtime behavior

Use the Charging switch or `enphase_ev.start_charging` / `enphase_ev.stop_charging`, targeting the device or an existing charger entity.

- `Connector Status` includes reason and status-info attributes for automation branching.
- [Live Power](Live-Power) and scheduled MQTT samples of an active charger can supply measured watts. The charger publishes independently of site meters. Without fresh watts, the estimate starts at zero and uses consecutive lifetime-energy reports.
- EVSE power derivation treats `SUSPENDED`, `SUSPENDED_EV`, and `SUSPENDED_EVSE` as inactive for power estimation, while `CHARGING` and `FINISHING` are active.
- The power estimate is capped by resolved charger throughput. The cap prefers `session_charge_level`, then `charging_level`, then `max_amp`, then `max_current`; voltage comes from charger metadata or the configured nominal-voltage fallback, and three-phase chargers use topology metadata when available.
- Charging amps changes during an active session trigger a pause/restart so the new limit applies.
- `Charge Mode` retains each charger’s advertised `Green`/`Smart` choices through Manual and Scheduled charging. An inactive mode is not automatically unsupported; hidden modes are excluded. Missing or malformed solar metadata retains previously learned choices.
- `Smart` and `Green` remain distinct write values, so a saved Smart automation is not rewritten to Green. If choice metadata is unavailable, the select can retain the solar mode previously observed for that charger; a site-wide battery profile alone cannot establish another charger’s Smart support.
- In Manual mode, `preferred_mode` remains the scheduler preference rather than being overwritten by the numeric runtime mode. Newer explicit charger evidence takes precedence over weaker battery-profile hints.
- Effective `Charge Mode` also considers Enphase charger status `mode` values, so manual override/status states do not get misreported as green charging when the preference payload lags behind.
- Safe mode is surfaced via `Set Amps` attributes (`safe_limit_state`, `safe_limit_active`, and `min_amp`).
- When safe mode is active and the charger is charging, `Charging Amps` and `Set Amps` report the charger-side limited current instead of the normal requested setpoint.
- Start and stop actions require the EV to be plugged in.
- Start failures trigger fast refresh so dashboard and switch state reverts quickly.
- `enphase_ev.trigger_message` only accepts supported OCPP message names. Advanced diagnostic, firmware, or boot trigger messages require `confirm_advanced: true`.

## Storm Guard and green charging

The charger exposes charger-side Storm Guard and green-charging helpers, while site-wide storm controls remain on [IQ Gateway Device](IQ-Gateway).

Availability notes:

- `Storm Guard EV Charge` is exposed per charger but backs a site-level preference.
- While a Storm Guard write is pending, the sensor keeps the confirmed setting; Update Status tracks the shared `storm_evse` request.
- On legacy sites, `Use Battery for EV Charging` allows battery-assisted **Green** charging when supported.
- Battery-use controls ([PR #921](https://github.com/barneyonline/ha-energy-manager-for-enphase/pull/921)) use a shared site preference on supported sites, retaining existing switch IDs. Requires confirmed battery write access. Changing the minimum percentage preserves enable state; disabling preserves the threshold.
- The IQ EV Charger must stay connected to the IQ Gateway for the battery-use restriction to hold.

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
| 1. Open integration options for **Energy Manager for Enphase** and choose **Features**. | <a href="images/options-v5-menu.png" target="_blank" rel="noopener"><img src="images/options-v5-menu.png" alt="Energy Manager for Enphase Options menu with Polling, Devices, Features, Notifications, Authentication, Advanced, and Migrate Envoy history." width="420"></a> |
| 2. Under **Device Features**, enable **EV Charger Scheduler** and save. | <a href="images/options-v5-features-device.png" target="_blank" rel="noopener"><img src="images/options-v5-features-device.png" alt="Device Features form showing example saved selections; defaults are described in the adjacent table." width="420"></a> |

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
| 1. To create a new slot, select **Create new schedule**, set weekdays and start/end times, then save. | <a href="images/evse-schedule-editor.png" target="_blank" rel="noopener"><img src="images/evse-schedule-editor.png" alt="EV charger schedule editor" width="420"></a> |

### Editing notes

Refresh preserves unsaved edits and disabled slots. Creating a schedule with matching times leaves the existing slot intact. Select the existing slot to change it.

Rejected schedule edits/deletes raise errors in Home Assistant. Successful writes cannot be overwritten by an older concurrent cloud read, and competing writes are serialized per charger. Malformed/incomplete responses preserve the last valid schedules and session history; overlapping session pages are deduplicated.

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
- [Troubleshooting and Support](Troubleshooting-and-Support)
