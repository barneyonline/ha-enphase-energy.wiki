# Using the Integration

## Common tasks

- [Controls and services](Using-the-Integration#controls)
- [Battery and grid controls](Using-the-Integration#battery-and-grid-controls)
- [Inventory and microinverters](Using-the-Integration#inventory-and-microinverters)
- [Energy dashboard](Using-the-Integration#energy-dashboard)
- [Storm Guard and storm alerts](Using-the-Integration#storm-guard-and-storm-alerts)
- [Green charging and authentication](Using-the-Integration#green-charging-and-authentication)
- [Scheduler support](Using-the-Integration#scheduler-support)
- [Entities and services reference](Using-the-Integration#entities-and-services)
- [Automation examples](Using-the-Integration#automation-examples)

## Entities and services

### Charger entities

| Sensor Name | Sensor Type | Entity ID | Description | Attribute(s) |
| --- | --- | --- | --- | --- |
| Connectivity | Binary Sensor | `binary_sensor.<charger_name>_connectivity` | Connectivity state from status/summary. | `connection`<br>`ip_address` |
| Plugged In | Binary Sensor | `binary_sensor.<charger_name>_plugged_in` | Plugged-in state from status snapshot. | None |
| Charging | Binary Sensor | `binary_sensor.<charger_name>_charging` | Charging state with connector normalization. | None |
| Electrical Phase | Sensor | `sensor.<charger_name>_electrical_phase` | Phase mode with DLB indicators. | `phase_mode_raw`<br>`dlb_enabled`<br>`dlb_active` |
| Connector Status | Sensor | `sensor.<charger_name>_connector_status` | Connector status from the status snapshot. | `status_reason`<br>`connector_status_info`<br>`suspended_by_evse` |
| Charge Mode | Sensor | `sensor.<charger_name>_charge_mode` | Active charge mode (Manual/Scheduled/Green). | None |
| Charger Authentication | Sensor | `sensor.<charger_name>_charger_authentication` | Session authentication requirements/support flags. | `app_auth_enabled`<br>`rfid_auth_enabled`<br>`app_auth_supported`<br>`rfid_auth_supported` |
| Set Amps | Sensor | `sensor.<charger_name>_set_amps` | Current setpoint (safe-limit aware while charging). | `min_amp`<br>`max_amp`<br>`max_current`<br>`amp_granularity`<br>`safe_limit_state`<br>`safe_limit_active` |
| Power | Sensor | `sensor.<charger_name>_power` | Derived power and throughput metadata. | `last_lifetime_kwh`<br>`last_power_w`<br>`max_throughput_w`<br>`max_throughput_amps` |
| Last Session | Sensor | `sensor.<charger_name>_last_session` | Most recent/active session totals and metadata. | `energy_consumed_wh`<br>`energy_consumed_kwh`<br>`session_cost`<br>`session_duration_min`<br>`session_auth_*` |
| Lifetime Energy | Sensor | `sensor.<charger_name>_lifetime_energy` | Charger lifetime energy total. | `last_reset_value`<br>`last_reset_at` |
| Last Reported At | Sensor | `sensor.<charger_name>_last_reported` | Last report timestamp. | `reporting_interval` |
| Storm Guard | Sensor | `sensor.<charger_name>_storm_guard` | Charger Storm Guard state mirror; shows `Updating` while pending. | None |
| Charger Status | Sensor | `sensor.<charger_name>_charger_status` | Summary charger status. | `commissioned`<br>`charger_problem`<br>`suspended_by_evse`<br>`offline_since` |

### Site, cloud, battery, and microinverter entities

| Entity Name | Type | Typical entity ID | Notes |
| --- | --- | --- | --- |
| Cloud Reachable | Binary Sensor | `binary_sensor.enphase_site_<site_id>_cloud_reachable` | Cloud reachability state. |
| Last Successful Update | Sensor | `sensor.enphase_site_<site_id>_last_successful_update` | Cloud last-success timestamp. |
| Cloud Latency | Sensor | `sensor.enphase_site_<site_id>_cloud_latency` | Request latency diagnostics. |
| Cloud Error Code | Sensor | `sensor.enphase_site_<site_id>_cloud_error_code` | Last cloud/network error code context. |
| Cloud Backoff Ends | Sensor | `sensor.enphase_site_<site_id>_cloud_backoff_ends` | Backoff window end timestamp. |
| Site Solar Production | Sensor | `sensor.enphase_site_<site_id>_site_solar_production` | Site energy flow sensor on Enphase Cloud device. |
| Site Consumption | Sensor | `sensor.enphase_site_<site_id>_site_consumption` | Site energy flow sensor on Enphase Cloud device. |
| Site Grid Import | Sensor | `sensor.enphase_site_<site_id>_site_grid_import` | Site energy flow sensor on Enphase Cloud device. |
| Site Grid Export | Sensor | `sensor.enphase_site_<site_id>_site_grid_export` | Site energy flow sensor on Enphase Cloud device. |
| Site Battery Charge | Sensor | `sensor.enphase_site_<site_id>_site_battery_charge` | Site energy flow sensor on Enphase Cloud device. |
| Site Battery Discharge | Sensor | `sensor.enphase_site_<site_id>_site_battery_discharge` | Site energy flow sensor on Enphase Cloud device. |
| Gateway Status | Sensor | `sensor.enphase_site_<site_id>_gateway_status` | Gateway connectivity status. |
| Gateway Last Reported | Sensor | `sensor.enphase_site_<site_id>_gateway_last_reported` | Gateway telemetry timestamp. |
| Production Meter | Sensor | `sensor.enphase_site_<site_id>_production_meter` | Gateway meter diagnostics. |
| Consumption Meter | Sensor | `sensor.enphase_site_<site_id>_consumption_meter` | Gateway meter diagnostics. |
| System Controller | Sensor | `sensor.enphase_site_<site_id>_system_controller` | System controller diagnostics summary. |
| Storm Alert | Sensor | `sensor.enphase_site_<site_id>_storm_alert` | Site storm alert state on Gateway. |
| System Profile Status | Sensor | `sensor.enphase_site_<site_id>_system_profile_status` | Effective/selected/pending battery profile state; shows `Updating...` while pending. |
| Battery Mode | Sensor | `sensor.enphase_site_<site_id>_battery_mode` | Battery grid mode + control context. |
| Battery Overall Charge | Sensor | `sensor.enphase_site_<site_id>_battery_overall_charge` | Aggregate battery SoC. |
| Battery Overall Status | Sensor | `sensor.enphase_site_<site_id>_battery_overall_status` | Aggregate battery status summary. |
| Battery Available Energy | Sensor | `sensor.enphase_site_<site_id>_battery_available_energy` | Available energy (kWh). |
| Battery Available Power | Sensor | `sensor.enphase_site_<site_id>_battery_available_power` | Available power (kW). |
| Battery Active Microinverters | Sensor | `sensor.enphase_site_<site_id>_battery_active_microinverters` | Battery-context active microinverter count. |
| Battery Last Reported | Sensor | `sensor.enphase_site_<site_id>_battery_last_reported` | Site-level battery last report timestamp. |
| Per-battery telemetry | Sensors | `sensor.<battery_serial>_charge_level` and related | Per-battery charge/status/health/cycle sensors. |
| Backup History | Calendar | `calendar.enphase_site_<site_id>_backup_history` | Backup/outage event history. |
| Grid Mode | Sensor | `sensor.enphase_site_<site_id>_grid_mode` | `on_grid` / `off_grid` / `unknown`; includes support/eligibility attrs. |
| Grid Control Status | Sensor | `sensor.enphase_site_<site_id>_grid_control_status` | `ready` / `blocked` / `pending` with guard flags. |
| Microinverter Connectivity Status | Sensor | `sensor.enphase_site_<site_id>_microinverter_connectivity_status` | Microinverter fleet connectivity summary. |
| Active Microinverters | Sensor | `sensor.enphase_site_<site_id>_active_microinverters` | Active reporting microinverter count. |
| Microinverter Last Reported | Sensor | `sensor.enphase_site_<site_id>_microinverter_last_reported` | Latest microinverter report timestamp. |
| Per-inverter Lifetime Energy | Sensor | `sensor.<inverter_serial>_lifetime_energy` | Per-inverter lifetime production (`kWh`). |
| `<Type> Inventory` | Sensor | `sensor.<type>_inventory` | Inventory diagnostics for applicable non-gateway/non-microinverter types. |

### Controls

| Control Name | Entity Type | Entity ID | Description |
| --- | --- | --- | --- |
| Charging | Switch | `switch.<charger_name>_charging` | Per-charger on/off that respects charge mode. |
| Start Charging | Button | `button.<charger_name>_start_charging` | Start session using active mode behavior. |
| Stop Charging | Button | `button.<charger_name>_stop_charging` | Stop active session. |
| Charge Mode | Select | `select.<charger_name>_charge_mode` | Manual / Scheduled / Green charge mode. |
| Charging Amps | Number | `number.<charger_name>_charging_amps` | Desired amps setpoint; does not directly start charging. |
| Storm Guard | Switch | `switch.enphase_site_<site_id>_storm_guard` | Site-level Storm Guard toggle. |
| Storm Guard EV Charge | Switch | `switch.<charger_name>_storm_guard_ev_charge` | Per-charger 100% preference during Storm Guard. |
| Use Battery for EV Charging | Switch | `switch.<charger_name>_use_battery_for_ev_charging` | Green-mode battery supplementation toggle. |
| Auth via App | Switch | `switch.<charger_name>_auth_via_app` | App-based auth toggle when supported. |
| System Profile | Select | `select.enphase_site_<site_id>_system_profile` | Battery profile selector. |
| Battery Reserve | Number | `number.enphase_site_<site_id>_battery_reserve` | Reserve percentage control. |
| Charge Battery From Grid | Switch | `switch.enphase_site_<site_id>_charge_battery_from_grid` | Charge-from-grid control. |
| Charge From Grid Schedule | Switch | `switch.enphase_site_<site_id>_charge_from_grid_schedule` | Schedule on/off control. |
| Charge From Grid Start Time | Time | `time.enphase_site_<site_id>_charge_from_grid_start_time` | Schedule start time. |
| Charge From Grid End Time | Time | `time.enphase_site_<site_id>_charge_from_grid_end_time` | Schedule end time. |
| Battery Shutdown Level | Number | `number.enphase_site_<site_id>_battery_shutdown_level` | Very-low SoC threshold. |
| Use Battery After Peak Hours | Switch | `switch.enphase_site_<site_id>_use_battery_after_peak_hours` | Cost-savings behavior toggle. |
| Cancel Pending Profile Change | Button | `button.enphase_site_<site_id>_cancel_pending_profile_change` | Cancel pending profile request. |
| Request Grid Toggle OTP | Button | `button.enphase_site_<site_id>_request_grid_toggle_otp` | Trigger OTP delivery for grid-mode change. |
| Storm Alert Opt Out | Button | `button.enphase_site_<site_id>_storm_alert_opt_out` | Bulk-opt out all currently active Storm Guard alerts. |

### Services (actions)

| Action | Description | Fields |
| --- | --- | --- |
| `enphase_ev.start_charging` | Start charging on selected charger entity/device targets. | Advanced: `charging_level` (optional), `connector_id` (optional). |
| `enphase_ev.stop_charging` | Stop charging on selected charger entity/device targets. | None |
| `enphase_ev.trigger_message` | Trigger OCPP message on selected chargers. | `requested_message` (required), `site_id` (optional). |
| `enphase_ev.clear_reauth_issue` | Clear reauthentication repair issue for selected entities/devices. | `site_id` (optional). |
| `enphase_ev.start_live_stream` | Request faster cloud updates briefly. | `site_id` (optional). |
| `enphase_ev.stop_live_stream` | Stop cloud stream request. | `site_id` (optional). |
| `enphase_ev.sync_schedules` | Refresh Enphase schedules and helper state. | `device_id` (optional). |
| `enphase_ev.request_grid_toggle_otp` | Request one-time code delivery for grid changes. | `site_id` (optional). |
| `enphase_ev.set_grid_mode` | Change site grid mode using OTP validation flow. | `mode` + `otp` required, `site_id` optional. |

### Notes

- Integration display name is **Enphase Energy**; domain stays `enphase_ev`.
- Category toggles drive entity creation. Disabling EV Chargers behaves like site-only mode.
- Type-device parenting can adjust as inventory refreshes and migration rules run.
- Existing device-targeted automations from legacy site anchors may need target re-selection.

![Integration entry overview](images/integration-entry.png)

## Battery and grid controls

- Full guide: [Battery and Grid Controls](Battery-and-Grid-Controls)
- Includes System Profile/Battery Reserve controls, charge-from-grid scheduling, backup history calendar, and OTP-gated grid mode actions.

### Grid control (OTP workflow)

Grid control uses a strict two-step flow:

1. Request OTP.
2. Run a script with `mode` + `otp`.

#### Setup

1. Add the **Request Grid Toggle OTP** integration button entity to a dashboard.
2. Import blueprint `blueprints/script/enphase_ev/grid_mode_otp.yaml`.
3. Create one script from that blueprint.
4. Add a dashboard button that opens `more-info` for the script entity.

#### Runtime flow

1. Tap **Request OTP**.
2. Receive OTP by email/SMS.
3. Tap the script button, choose `on_grid` or `off_grid`, enter OTP, then tap **Run**.

Replace example entity IDs below with your actual Home Assistant entity IDs.

#### Example cards

Request OTP button:

```yaml
type: button
entity: button.<your_request_otp_entity>
name: Request OTP
tap_action:
  action: perform-action
  perform_action: button.press
  target:
    entity_id: button.<your_request_otp_entity>
```

Grid mode script launcher:

```yaml
type: button
entity: script.<your_grid_mode_script>
name: Grid Control
tap_action:
  action: more-info
```

## Inventory and microinverters

- Use the dedicated guide for type-device diagnostics and inverter setup:
  - [Device Inventory and Microinverters](Device-Inventory-and-Microinverters)
- Includes category-based device onboarding and per-inverter lifetime sensors.

## Behaviours

### Connector status meanings

| Connector Status | Meaning |
| --- | --- |
| AVAILABLE | Charger is idle and ready. |
| CHARGING | Energy is flowing to the EV. |
| FINISHING | Session taper/finalization while vehicle remains connected. |
| SUSPENDED | Firmware-reported pause while session is still active. |
| SUSPENDED_EV | Vehicle-requested pause (session remains active). |
| SUSPENDED_EVSE | Charger-side pause (load, scheduling, insufficient solar, etc.). |
| FAULTED | Fault condition requiring user/installer action. |

### Notes

- `Connector Status` includes reason and status-info attributes for automation branching.
- Charging amps changes during an active session trigger a pause/restart so the new limit applies.
- Safe-limit mode is surfaced via `Set Amps` attributes (`safe_limit_state`, `safe_limit_active`).
- Start/Stop actions require the EV to be plugged in.
- Start failures trigger fast refresh so dashboard/switch state reverts quickly.

## Energy dashboard

Site energy flow sensors live on the **Enphase Cloud** device and are enabled by default.
Existing installations are migrated to this placement automatically.

In Settings -> Dashboards -> Energy, map:

- Grid Consumption -> Site Grid Import
- Return to Grid -> Site Grid Export
- Solar Production -> Site Solar Production
- Battery Charge / Discharge -> Site Battery Charge and Site Battery Discharge

Site Consumption is available for total usage dashboards but is optional for Energy.

![Site energy sensors enabled](images/site-energy-sensors.png)

## Storm Guard and storm alerts

The integration exposes Storm Guard as one site switch, one per-charger switch, one IQ Gateway button, and storm sensors:

- **Storm Guard** (site switch)
- **Storm Guard EV Charge** (charger switch)
- **Storm Alert Opt Out** (site button)
- **Storm Guard** (charger sensor mirror)
- **Storm Alert** (site diagnostic sensor)

Availability notes:

- If BatteryConfig does not return Storm Guard capability/state, controls remain unavailable.
- Storm Guard may not be available in all regions; when unavailable in your region, it appears as unavailable.
- Storm Guard EV Charge is exposed per charger but backs a site-level setting.
- While a Storm Guard write is pending, the charger Storm Guard sensor state shows `Updating`.
- Storm Alert sensor `Active` reflects alerts that are not opted out/inactive, based on alert status or explicit active flags.
- Storm Alert Opt Out sends one request per active alert and no-ops when there are no active alerts.

![Storm Guard site switch](images/storm-guard-site-switch.png)
![Storm Guard EV Charge switch](images/storm-guard-ev-charge-switch.png)
![Storm Guard State sensor](images/storm-guard-state-sensor.png)
![Storm Alert sensor](images/storm-alert-sensor.png)

## Green charging and authentication

### Use Battery for EV Charging

A **Use Battery for EV Charging** switch appears for chargers that report support. When enabled and charge mode is **Green**, charging can supplement solar with battery power.

![Use Battery for EV Charging switch](images/use-battery-for-ev-charging.png)

### Charger authentication (App/RFID)

The integration exposes **Charger Authentication** plus **Auth via App** controls.

- Charger Authentication indicates app/RFID requirements/support.
- Auth via App toggles app-based auth directly in Home Assistant.

![Auth via App switch](images/auth-via-app-switch.png)
![Charger Authentication sensor details](images/charger-authentication-sensor.png)

## Scheduler support

Scheduler sync is optional.

### Enable scheduler support

1. Open integration options for **Enphase Energy**.
2. Enable Scheduler Support.
3. Save and wait for sync.

When enabled, Home Assistant schedule helpers are created for Enphase `CUSTOM` schedules.

### View and edit schedules

- Open schedule helpers to edit days/time blocks.
- Changes sync back to Enphase.

![Schedule editor](images/schedule-editor.png)
![Schedule entity settings](images/schedule-entity-settings.png)

### Enable or disable a schedule

- Each schedule has a switch entity (`<Schedule Name>`).
- Toggle the switch to enable/disable it in Enphase.

![Schedule switch detail](images/schedule-switch-detail.png)
![Schedule switches in controls card](images/controls-scheduler-switches.png)

### Troubleshooting

- If schedules do not appear, confirm scheduler sync is enabled and wait for a cycle.
- Only Enphase `CUSTOM` schedules are editable from Home Assistant.

## Screenshots

![Controls card](images/controls-card.png)
![Sensors card](images/sensors-card.png)
![Diagnostic card](images/diagnostic-card.png)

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
