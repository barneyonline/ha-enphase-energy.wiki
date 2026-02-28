# Using the Integration

## Common tasks

- [Entities and services reference](Using-the-Integration#entities-and-services)
- [Battery and grid controls](Using-the-Integration#battery-and-grid-controls)
- [Inventory and microinverters](Using-the-Integration#inventory-and-microinverters)
- [Energy dashboard](Using-the-Integration#energy-dashboard)
- [Storm Guard and storm alerts](Using-the-Integration#storm-guard-and-storm-alerts)
- [Green charging and authentication](Using-the-Integration#green-charging-and-authentication)
- [Scheduler support](Using-the-Integration#scheduler-support)
- [Endpoint resilience and repair issues](Using-the-Integration#endpoint-resilience-and-repair-issues)
- [Automation examples](Using-the-Integration#automation-examples)

## Entities and services

Entity details are now organized by device. For complete controls/sensors/diagnostics (including possible states and meanings), use:

- [Enphase Cloud Device](Devices/Enphase-Cloud)
- [IQ Gateway Device](Devices/IQ-Gateway)
- [IQ System Controller Device](Devices/IQ-System-Controller)
- [IQ Battery Device](Devices/IQ-Battery)
- [IQ EV Charger Device](Devices/IQ-EV-Charger)
- [IQ Microinverters Device](Devices/IQ-Microinverters)
- [Heat Pump Device](Devices/Heat-Pump)
- [Generator Device](Devices/Generator)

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
- Device entity/state references:
  - [IQ Battery Device](Devices/IQ-Battery)
  - [IQ Gateway Device](Devices/IQ-Gateway)
  - [IQ System Controller Device](Devices/IQ-System-Controller)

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
  - [Device Inventory and Microinverters](Devices/Inventory-and-Microinverters)
- Includes category-based device onboarding and per-inverter lifetime sensors.

## Behaviours

Device-level state definitions are maintained on the device pages:

- [IQ EV Charger Device](Devices/IQ-EV-Charger): connector status meanings, charge-mode states, charger auth, Storm Guard EV state.
- [IQ Gateway Device](Devices/IQ-Gateway): storm alert and system-profile status.
- [IQ System Controller Device](Devices/IQ-System-Controller): grid mode and grid-control status/blocked reasons.

### Runtime notes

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

State/option details for related entities are documented on [IQ Gateway Device](Devices/IQ-Gateway) and [IQ EV Charger Device](Devices/IQ-EV-Charger).  
This section focuses on behavior and availability.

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
- Full state meanings and options are on [IQ EV Charger Device](Devices/IQ-EV-Charger).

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

## Endpoint resilience and repair issues

The integration is designed to degrade gracefully when a specific Enphase subservice is unavailable:

- Unaffected entities/features continue working.
- The affected subservice enters a backoff window.
- Cached values are reused where available (for example session history and site energy).
- A Home Assistant **Repair issue** is raised for visibility.
- The integration homepage includes an **Enphase Service Status** badge that checks monitored Enphase endpoints hourly: [ha-enphase-ev-charger](https://github.com/barneyonline/ha-enphase-ev-charger).

### Subservice behavior map

| Subservice / endpoint group | Affected features | Degraded behavior | Repair issue raised |
| --- | --- | --- | --- |
| Core cloud polling (`status` + site APIs) | Most charger/site refreshes | Exponential backoff; last known entity values remain until next success. | `cloud_unreachable`, `cloud_dns_resolution`, `cloud_service_unavailable`, `rate_limited` |
| Scheduler endpoints (`evse_scheduler`) | Charge mode select + schedule sync/editing + schedule toggles | Scheduler features become unavailable during scheduler backoff. | `scheduler_unavailable` |
| Session history (`historical_events_ms`) | Last Session enrichment/history details | Uses cached/previous history data and pauses further history fetches during backoff. | `session_history_unavailable` |
| Lifetime energy (`lifetime_energy`) | Site energy flow sensors | Retains cached flow totals while site-energy service is unavailable. | `site_energy_unavailable` |
| Charger auth settings (`ev_charger_config`) | Auth via App + Charger Authentication details | Auth entities temporarily unavailable until service recovers. | `auth_settings_unavailable` |
| Auth/session validity | All cloud features requiring valid session | Automatic token refresh is attempted (if password storage is enabled); otherwise integration requests reauth. | `reauth_required` |
| Battery profile writes | System profile update flow | If profile change remains pending too long, pending warning is raised. | `battery_profile_pending` |

### Recovery behavior

- Most availability issues clear automatically when affected services recover and successful polling resumes.
- `rate_limited` indicates repeated 429 responses and polling slowdown; it may persist until conditions improve.
- `reauth_required` clears after successful reauthentication (or via `enphase_ev.clear_reauth_issue`).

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
