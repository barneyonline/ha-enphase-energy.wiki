# Using the Integration

## Common tasks

- [Controls and services](Using-the-Integration#controls)
- [Automation examples](Using-the-Integration#automation-examples)
- [Scheduler support](Using-the-Integration#scheduler-support)
- [Energy dashboard](Using-the-Integration#energy-dashboard)
- [Storm Guard and storm alerts](Using-the-Integration#storm-guard-and-storm-alerts)
- [Green charging and authentication](Using-the-Integration#green-charging-and-authentication)
- [Entities and services reference](Using-the-Integration#entities-and-services)

## Entities and services

### Charger entities

| Sensor Name | Sensor Type | Entity ID | Description | Attribute(s) |
| --- | --- | --- | --- | --- |
| Connectivity | Binary Sensor | `binary_sensor.<charger_name>_connectivity` | Connectivity state from the status snapshot; attributes from summary v2. | `connection`<br>`ip_address` |
| Plugged In | Binary Sensor | `binary_sensor.<charger_name>_plugged_in` | Plugged-in state from the status snapshot. | None |
| Charging | Binary Sensor | `binary_sensor.<charger_name>_charging` | Charging state with connector status normalization. | None |
| Electrical Phase | Sensor | `sensor.<charger_name>_electrical_phase` | Phase mode with DLB indicators. | `phase_mode_raw`<br>`dlb_enabled`<br>`dlb_active` |
| Connector Status | Sensor | `sensor.<charger_name>_connector_status` | Connector status from the status snapshot. | `status_reason`<br>`connector_status_info`<br>`safe_limit_state` |
| Charge Mode | Sensor | `sensor.<charger_name>_charge_mode` | Active charge mode (manual/scheduled/green). | None |
| Charger Authentication | Sensor | `sensor.<charger_name>_charger_authentication` | Session authentication requirements and support flags. | `app_auth_enabled`<br>`rfid_auth_enabled`<br>`app_auth_supported`<br>`rfid_auth_supported` |
| Set Amps | Sensor | `sensor.<charger_name>_set_amps` | Configured charge current setpoint (reflects safe-limit overrides when active). | `min_amp`<br>`max_amp`<br>`max_current`<br>`amp_granularity` |
| Power | Sensor | `sensor.<charger_name>_power` | Derived power from lifetime energy deltas. | `last_lifetime_kwh`<br>`last_energy_ts`<br>`last_sample_ts`<br>`last_power_w`<br>`last_window_seconds`<br>`method`<br>`charging`<br>`operating_v`<br>`max_throughput_w`<br>`max_throughput_unbounded_w`<br>`max_throughput_source`<br>`max_throughput_amps`<br>`max_throughput_voltage`<br>`last_reset_at` |
| Last Session | Sensor | `sensor.<charger_name>_last_session` | Most recent or active session totals and metadata. | `energy_consumed_wh`<br>`energy_consumed_kwh`<br>`session_cost`<br>`session_charge_level`<br>`range_added`<br>`plugged_in_at`<br>`plugged_out_at`<br>`session_duration_min`<br>`session_id`<br>`session_started_at`<br>`session_ended_at`<br>`active_charge_time_s`<br>`avg_cost_per_kwh`<br>`cost_calculated`<br>`session_cost_state`<br>`manual_override`<br>`charge_profile_stack_level` |
| Lifetime Energy | Sensor | `sensor.<charger_name>_lifetime_energy` | Lifetime energy total. | `last_reset_value`<br>`last_reset_at` |
| Last Reported At | Sensor | `sensor.<charger_name>_last_reported` | Last report timestamp for the charger. | `reporting_interval` |
| Storm Guard State | Sensor | `sensor.<charger_name>_storm_guard_state` | Normalized site Storm Guard state (`enabled` / `disabled`) exposed on each charger device. | None |
| Status | Sensor | `sensor.<charger_name>_status` | Summary status with commission/fault/pause context. | `commissioned`<br>`charger_problem`<br>`suspended_by_evse`<br>`offline_since` |

### Site entities

| Sensor Name | Sensor Type | Entity ID | Description | Attribute(s) |
| --- | --- | --- | --- | --- |
| Cloud Reachable | Binary Sensor | `binary_sensor.enphase_site_<site_id>_cloud_reachable` | Cloud reachability derived from coordinator success timing. | `last_success_utc`<br>`last_failure_utc`<br>`last_failure_status`<br>`code_description`<br>`last_failure_response`<br>`last_failure_source`<br>`backoff_ends_utc` |
| Last Successful Update | Sensor | `sensor.enphase_site_<site_id>_last_successful_update` | Last successful update timestamp. | `last_success_utc`<br>`last_failure_utc`<br>`last_failure_status`<br>`code_description`<br>`last_failure_response`<br>`last_failure_source`<br>`backoff_ends_utc` |
| Cloud Latency | Sensor | `sensor.enphase_site_<site_id>_cloud_latency` | Last request latency in ms. | `last_success_utc`<br>`last_failure_utc`<br>`last_failure_status`<br>`code_description`<br>`last_failure_response`<br>`last_failure_source`<br>`backoff_ends_utc` |
| Cloud Error Code | Sensor | `sensor.enphase_site_<site_id>_cloud_error_code` | Last failure status or network error code. | `last_success_utc`<br>`last_failure_utc`<br>`last_failure_status`<br>`code_description`<br>`last_failure_response`<br>`last_failure_source`<br>`backoff_ends_utc` |
| Cloud Backoff Ends | Sensor | `sensor.enphase_site_<site_id>_cloud_backoff_ends` | Backoff end timestamp for cloud retries. | `last_success_utc`<br>`last_failure_utc`<br>`last_failure_status`<br>`code_description`<br>`last_failure_response`<br>`last_failure_source`<br>`backoff_ends_utc` |
| Storm Alert | Sensor | `sensor.enphase_site_<site_id>_storm_alert` | Storm alert diagnostic state for the site (`active` / `inactive`). | `storm_alert_active` |
| Site Solar Production | Sensor | `sensor.enphase_site_<site_id>_site_solar_production` | Lifetime solar production (disabled by default). | `start_date`<br>`last_report_date`<br>`bucket_count`<br>`source_fields`<br>`source_unit`<br>`interval_minutes`<br>`last_reset_at`<br>`update_pending` |
| Site Consumption | Sensor | `sensor.enphase_site_<site_id>_site_consumption` | Lifetime site consumption (disabled by default). | `start_date`<br>`last_report_date`<br>`bucket_count`<br>`source_fields`<br>`source_unit`<br>`interval_minutes`<br>`last_reset_at`<br>`update_pending` |
| Site Grid Import | Sensor | `sensor.enphase_site_<site_id>_site_grid_import` | Lifetime grid import (disabled by default). | `start_date`<br>`last_report_date`<br>`bucket_count`<br>`source_fields`<br>`source_unit`<br>`interval_minutes`<br>`last_reset_at`<br>`update_pending` |
| Site Grid Export | Sensor | `sensor.enphase_site_<site_id>_site_grid_export` | Lifetime grid export (disabled by default). | `start_date`<br>`last_report_date`<br>`bucket_count`<br>`source_fields`<br>`source_unit`<br>`interval_minutes`<br>`last_reset_at`<br>`update_pending` |
| Site Battery Charge | Sensor | `sensor.enphase_site_<site_id>_site_battery_charge` | Lifetime battery charge (disabled by default). | `start_date`<br>`last_report_date`<br>`bucket_count`<br>`source_fields`<br>`source_unit`<br>`interval_minutes`<br>`last_reset_at`<br>`update_pending` |
| Site Battery Discharge | Sensor | `sensor.enphase_site_<site_id>_site_battery_discharge` | Lifetime battery discharge (disabled by default). | `start_date`<br>`last_report_date`<br>`bucket_count`<br>`source_fields`<br>`source_unit`<br>`interval_minutes`<br>`last_reset_at`<br>`update_pending` |

### Controls

| Control Name | Entity Type | Entity ID | Description |
| --- | --- | --- | --- |
| Charging | Switch | `switch.<charger_name>_charging` | Per-charger on/off control that respects the configured charge mode. |
| Start Charging | Button | `button.<charger_name>_start_charging` | Start a charging session using the active charge mode preference. |
| Stop Charging | Button | `button.<charger_name>_stop_charging` | Stop the active charging session. |
| Charge Mode | Select | `select.<charger_name>_charge_mode` | Set Manual, Scheduled, or Green charge mode via the scheduler. |
| Charging Amps | Number | `number.<charger_name>_charging_amps` | Set charging amps without starting a session; clamped to charger limits. |
| Storm Guard | Switch | `switch.enphase_site_<site_id>_storm_guard` | Site-level Storm Guard toggle. |
| Storm Guard EV Charge | Switch | `switch.<charger_name>_storm_guard_ev_charge` | Per-charger toggle for charging EV to 100% during Storm Guard operation. |
| Use Battery for EV Charging | Switch | `switch.<charger_name>_use_battery_for_ev_charging` | Allow green mode to supplement solar with battery power when supported. |
| Auth via App | Switch | `switch.<charger_name>_auth_via_app` | Enable or disable app-based session authentication when supported. |

### Services (actions)

| Action | Description | Fields |
| --- | --- | --- |
| `enphase_ev.start_charging` | Start charging for the charger(s) selected via the service target (supports multiple devices) while preserving the charger's Manual/Scheduled/Green mode. | Advanced fields: `charging_level` (optional A; defaults to the stored/last session amps and is clamped to the charger limits), `connector_id` (optional; defaults to 1) |
| `enphase_ev.stop_charging` | Stop charging on the charger(s) selected via the service target. | None |
| `enphase_ev.trigger_message` | Request the selected charger(s) to send an OCPP message and return the cloud response. | `requested_message` (required; e.g. `MeterValues`). Advanced: `site_id` (optional override) |
| `enphase_ev.clear_reauth_issue` | Clear the integration's reauthentication repair for the chosen site device(s). | `site_id` (optional override) |
| `enphase_ev.start_live_stream` | Request faster cloud status updates for a short period. | Advanced fields: `site_id` (optional; stream a specific site) |
| `enphase_ev.stop_live_stream` | Stop the cloud live stream request. | Advanced fields: `site_id` (optional; stop streaming for a specific site) |
| `enphase_ev.sync_schedules` | Refresh Enphase schedules and update schedule helpers. | Optional field: `device_id` (target specific chargers for a focused sync) |

### Notes

- Sites without chargers can still be added in site-only mode to keep the site device and lifetime energy sensors active.
- The Last Session sensor exposes localized session metadata attributes (plug-in/out timestamps, energy consumed in kWh/Wh, duration, cost, charge level, and range added) and preserves the latest completed/active session totals across days and restarts.

![Integration entry overview](images/integration-entry.png)

## Behaviours

### Connector status meanings

| Connector Status | Meaning |
| --- | --- |
| AVAILABLE | Charger is idle and ready; no vehicle is drawing power. The integration treats this as the non-charging baseline. |
| CHARGING | Energy is flowing to the EV; the session is marked as active. |
| FINISHING | Charger is tapering a completed session while the vehicle remains plugged in; still considered active until the plug is removed. |
| SUSPENDED | Firmware-reported pause while the session remains logically active (for example, balancing or awaiting confirmation). Charging remains true so automations stay active. |
| SUSPENDED_EV | The vehicle requested a pause (typical OCPP behaviour). Because power can resume without a new session, Home Assistant continues to show an active charging posture. |
| SUSPENDED_EVSE | The charger itself paused delivery (load management, scheduling, insufficient solar, etc.). The coordinator records `suspended_by_evse = True` and flips `charging` to false so dashboards show a paused session. |
| FAULTED | Hardware or safety fault; user action or service intervention is required. The connector status sensor maps this to an alert icon for visibility. |

### Notes

- The Connector Status sensor exposes a Status Reason attribute mirroring Enlighten's `connectorStatusReason` value (for example, `INSUFFICIENT_SOLAR`) so automations can react to the underlying pause cause.
- Charging Amps (number) stores your desired setpoint but does not start charging. The Start button, Charging switch, or start service will reuse that stored/last session value, clamp it to the charger's supported range, and fall back to 32 A when the backend provides no hints. When you adjust the number during an active session, the integration automatically pauses charging, waits about 30 seconds, and restarts with the new amps so the updated limit sticks.
- When Enphase reports a safe-limit state, Charging Amps and Set Amps reflect the reduced limit until the safe condition clears; the Connector Status attributes include `safe_limit_state` so automations can detect it.
- Start/Stop actions require the EV to be plugged in; unplugged requests raise a validation error so the UI prompts to connect before trying again.
- Backend responses that report the charger as not ready or not plugged are treated as benign no-ops without optimistic state changes, keeping Home Assistant in sync with the hardware.
- Failed start attempts trigger a fast refresh so switch states (including HomeKit) revert promptly when the charger is unplugged or not ready.
- Charging state tracks the backend `charging` flag while EVSE-side suspensions (SUSPENDED_EVSE) are treated as paused; when you previously requested charging, the integration automatically re-sends the start command after reconnecting so cloud dropouts and Home Assistant restarts resume charging without manual intervention.
- The Charge Mode select works with the scheduler API and reflects the service's active mode.
- When you start charging from the switch, buttons, or start service, the integration enforces the active charge mode: Manual sends the explicit amps payload, Scheduled ensures the scheduler stays enabled, and Green omits the charging level so solar-only behaviour is preserved.

## Energy dashboard

Site-level energy sensors are disabled by default. Enable them on the Site device so they appear in the Energy Dashboard picker.

### Enable site energy sensors

1. Go to Settings -> Devices and Services -> Integrations.
2. Select Enphase EV Charger 2 (Cloud) and open the Site device.
3. Open the disabled entities list and enable the Site energy sensors you need:
   - Site Grid Import
   - Site Grid Export
   - Site Solar Production
   - Site Battery Charge
   - Site Battery Discharge
   - Site Consumption (optional)

![Site energy sensors enabled](images/site-energy-sensors.png)

In Settings -> Dashboards -> Energy, map the site sensors to the Energy Dashboard slots:

- Grid Consumption -> Site Grid Import
- Return to Grid -> Site Grid Export
- Solar Production -> Site Solar Production
- Battery Charge / Discharge -> Site Battery Charge and Site Battery Discharge

Site Consumption is available for total usage tracking and custom dashboards, but it is not required by the Energy Dashboard.

These sensors live on the Site device with device_class: energy, state_class: total_increasing, and kWh units, and they track lifetime totals with reset guards.

The charger Lifetime Energy sensor remains available for per-charger consumption tracking if you prefer.

## Storm Guard and storm alerts

The integration exposes Storm Guard as one site switch, one per-charger switch, and two sensors:

- **Storm Guard** (site switch): turns Storm Guard on or off for the site.
- **Storm Guard EV Charge** (charger switch): controls whether that charger should charge to 100% while Storm Guard is active.
- **Storm Guard State** (charger sensor): reports `enabled` or `disabled`.
- **Storm Alert** (site diagnostic sensor): reports `active` or `inactive`, with `storm_alert_active` in attributes.

Availability notes:

- If the Enphase battery profile endpoint does not return Storm Guard settings, Storm Guard controls remain unavailable.
- The Storm Guard EV Charge switch appears per charger, but the underlying setting is site-level and mirrored across chargers.

![Storm Guard site switch](images/storm-guard-site-switch.png)
![Storm Guard EV Charge switch](images/storm-guard-ev-charge-switch.png)
![Storm Guard State sensor](images/storm-guard-state-sensor.png)
![Storm Alert sensor](images/storm-alert-sensor.png)

## Green charging and authentication

### Use Battery for EV Charging

A **Use Battery for EV Charging** switch appears for chargers that report `supportsUseBattery`. When enabled and your charge mode is **Green**, the charger can supplement solar with battery power (when the site supports it). If the site does not support this capability, the switch is not shown.

This setting is per-charger and only affects green-mode sessions. It does not override Manual or Scheduled charging behavior.

![Use Battery for EV Charging switch](images/use-battery-for-ev-charging.png)

### Charger authentication (App/RFID)

The integration exposes a **Charger Authentication** diagnostic sensor plus an **Auth via App** switch.

- Charger Authentication indicates whether session authentication is required and surfaces app/RFID capabilities.
- Auth via App lets you enable or disable app-based session authentication directly in Home Assistant.

When authentication is required, starting a charge will proceed, but charging begins only after the app/RFID authentication completes.

![Auth via App switch](images/auth-via-app-switch.png)
![Charger Authentication sensor details](images/charger-authentication-sensor.png)

## Scheduler support

This integration can sync Enphase schedules into Home Assistant and let you edit them. Scheduler support is optional and disabled by default.

### Enable scheduler support

1. Open the integration options for Enphase EV Charger 2 (Cloud).
2. Toggle Enable Scheduler Support on.
3. Save and wait a moment for the first sync.

When enabled, the integration creates Home Assistant Schedule helpers for each Enphase "CUSTOM" schedule slot.

### View and edit schedules

- Schedule helpers appear as schedule entities in Home Assistant.
- Open a schedule helper to edit its time blocks and days.
- Changes are pushed back to Enphase on the next sync.

![Schedule editor](images/schedule-editor.png)
![Schedule entity settings](images/schedule-entity-settings.png)

Editing a schedule does not automatically enable it. Use the toggle switch below to control whether a schedule is active.

### Enable or disable a schedule

- Each schedule gets a switch entity named "<Schedule Name>".
- Turn the switch on or off to enable or disable the schedule in Enphase.

![Schedule switch detail](images/schedule-switch-detail.png)
![Schedule switches in controls card](images/controls-scheduler-switches.png)

### Off peak schedule behavior

- The Enphase Off Peak schedule is not shown as a schedule helper.
- If an Off Peak schedule exists on the Enphase side, the integration creates a switch named "Off Peak Schedule" so you can enable or disable it.

### Sync timing

- Sync runs on startup when the feature is enabled.
- The integration refreshes schedules every 5 minutes.
- Schedule edits and toggle changes are pushed immediately, then picked up on the next refresh.
- Use the `enphase_ev.sync_schedules` service to force a refresh when needed.

### Disable scheduler support

1. Turn Enable Scheduler Support off in the integration options.
2. The integration removes all schedule helpers and schedule switches.
3. Scheduler syncing stops.

Re-enable the option to recreate and resync schedules.

### Troubleshooting

- If schedules do not appear, confirm Enable Scheduler Support is on and wait for a sync cycle.
- Only Enphase "CUSTOM" schedules are editable in Home Assistant.

## Automation examples

Use the UI to select the target device or entity. The examples below show service calls with a device_id placeholder.

### Start charging (stored amps)

```yaml
service: enphase_ev.start_charging
target:
  device_id: <device_id>
```

### Start charging (explicit amps)

```yaml
service: enphase_ev.start_charging
target:
  device_id: <device_id>
data:
  charging_level: 24
  connector_id: 1
```

### Stop charging

```yaml
service: enphase_ev.stop_charging
target:
  device_id: <device_id>
```

### Trigger an OCPP message

```yaml
service: enphase_ev.trigger_message
target:
  device_id: <device_id>
data:
  requested_message: MeterValues
```

### Start live stream (short burst of fast updates)

```yaml
service: enphase_ev.start_live_stream
target:
  device_id: <device_id>
```

### Simple time-based automation (start at 23:00)

```yaml
alias: Start EV charging at 23:00
trigger:
  - platform: time
    at: "23:00:00"
action:
  - service: enphase_ev.start_charging
    target:
      device_id: <device_id>
mode: single
```

### Start charging when price is extremely low and the EV is plugged in

```yaml
alias: Start Charging EV
description: ""
triggers:
  - trigger: state
    entity_id:
      - sensor.home_general_price_descriptor
    to: extremely_low
  - trigger: state
    entity_id:
      - binary_sensor.iq_ev_charger_plugged_in
    to: "on"
conditions:
  - condition: state
    entity_id: binary_sensor.iq_ev_charger_plugged_in
    state: "on"
  - condition: state
    entity_id: sensor.home_general_price_descriptor
    state: extremely_low
actions:
  - device_id: <device_id>
    domain: button
    entity_id: <start_button_entity_id>
    type: press
mode: single
```

### Start charging when solar surplus exceeds a threshold

```yaml
alias: Start EV charging on solar surplus
description: ""
triggers:
  - trigger: numeric_state
    entity_id: sensor.solar_export_power_w
    above: 2500
conditions:
  - condition: state
    entity_id: binary_sensor.iq_ev_charger_plugged_in
    state: "on"
actions:
  - service: enphase_ev.start_charging
    target:
      device_id: <device_id>
mode: single
```

### Stop charging when price becomes high

```yaml
alias: Stop EV charging on high price
triggers:
  - trigger: state
    entity_id: sensor.home_general_price_descriptor
    to: high
actions:
  - service: enphase_ev.stop_charging
    target:
      device_id: <device_id>
mode: single
```

### Start charging when plugged in during off-peak window

```yaml
alias: Start EV charging when plugged in off-peak
triggers:
  - trigger: state
    entity_id: binary_sensor.iq_ev_charger_plugged_in
    to: "on"
conditions:
  - condition: time
    after: "23:00:00"
    before: "06:00:00"
actions:
  - service: enphase_ev.start_charging
    target:
      device_id: <device_id>
mode: single
```

### Stop charging after a target energy amount (session kWh)

```yaml
alias: Stop EV charging at 20 kWh session
description: ""
triggers:
  - trigger: numeric_state
    entity_id: sensor.iq_ev_charger_last_session
    attribute: energy_consumed_kwh
    above: 20
conditions:
  - condition: state
    entity_id: binary_sensor.iq_ev_charger_charging
    state: "on"
actions:
  - service: enphase_ev.stop_charging
    target:
      device_id: <device_id>
mode: single
```

### Stop charging after a fixed duration

```yaml
alias: Stop EV charging after 2 hours
triggers:
  - trigger: state
    entity_id: binary_sensor.iq_ev_charger_charging
    to: "on"
    for: "02:00:00"
actions:
  - service: enphase_ev.stop_charging
    target:
      device_id: <device_id>
mode: single
```

### Switch to Green charge mode on solar surplus

```yaml
alias: Switch EV charge mode to Green on solar surplus
description: ""
triggers:
  - trigger: numeric_state
    entity_id: sensor.solar_export_power_w
    above: 2000
conditions:
  - condition: state
    entity_id: binary_sensor.iq_ev_charger_plugged_in
    state: "on"
actions:
  - service: select.select_option
    target:
      entity_id: select.iq_ev_charger_charge_mode
    data:
      option: Green
mode: single
```

### Switch back to Scheduled charge mode when surplus ends

```yaml
alias: Switch EV charge mode to Scheduled when surplus ends
triggers:
  - trigger: numeric_state
    entity_id: sensor.solar_export_power_w
    below: 500
    for: "00:10:00"
actions:
  - service: select.select_option
    target:
      entity_id: select.iq_ev_charger_charge_mode
    data:
      option: Scheduled
mode: single
```

### Load shedding: stop charging on high home load

```yaml
alias: Pause EV charging on high home load
triggers:
  - trigger: numeric_state
    entity_id: sensor.house_power_w
    above: 9000
conditions:
  - condition: state
    entity_id: binary_sensor.iq_ev_charger_charging
    state: "on"
actions:
  - service: enphase_ev.stop_charging
    target:
      device_id: <device_id>
mode: single
```

### Load shedding: resume charging when load recovers

```yaml
alias: Resume EV charging when load recovers
description: ""
triggers:
  - trigger: numeric_state
    entity_id: sensor.house_power_w
    below: 6000
    for: "00:05:00"
conditions:
  - condition: state
    entity_id: binary_sensor.iq_ev_charger_plugged_in
    state: "on"
actions:
  - service: enphase_ev.start_charging
    target:
      device_id: <device_id>
mode: single
```

### Energy dashboard trigger (daily grid import cap)

This example assumes a utility meter sensor such as sensor.grid_import_daily_kwh.

```yaml
alias: Stop EV charging at daily grid import cap
description: ""
triggers:
  - trigger: numeric_state
    entity_id: sensor.grid_import_daily_kwh
    above: 25
actions:
  - service: enphase_ev.stop_charging
    target:
      device_id: <device_id>
mode: single
```

### Energy dashboard trigger (daily solar production threshold)

This example assumes a utility meter sensor such as sensor.solar_production_daily_kwh.

```yaml
alias: Start EV charging after daily solar threshold
description: ""
triggers:
  - trigger: numeric_state
    entity_id: sensor.solar_production_daily_kwh
    above: 10
conditions:
  - condition: state
    entity_id: binary_sensor.iq_ev_charger_plugged_in
    state: "on"
actions:
  - service: enphase_ev.start_charging
    target:
      device_id: <device_id>
mode: single
```
