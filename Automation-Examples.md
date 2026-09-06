<img src="images/banners/automation-examples.svg" alt="Automation Examples banner" width="100%">

Use these examples as starting points for Home Assistant automations that call integration actions or react to Enphase entities.

Use the UI to select the target device or entity. Replace placeholders like `<device_id>` and example entity IDs with your own.

## Contents

- [Service call snippets](Automation-Examples#service-call-snippets)
- [Start charging (stored amps)](Automation-Examples#start-charging-stored-amps)
- [Start charging (explicit amps)](Automation-Examples#start-charging-explicit-amps)
- [Stop charging](Automation-Examples#stop-charging)
- [Trigger an OCPP message](Automation-Examples#trigger-an-ocpp-message)
- [Start live stream](Automation-Examples#start-live-stream-short-burst-of-fast-updates)
- [Grid Mode actions](Automation-Examples#grid-mode-actions)
- [IQ EV Charger device triggers](Automation-Examples#iq-ev-charger-device-triggers)
- [Automation recipes](Automation-Examples#automation-recipes)
- [Simple time-based automation](Automation-Examples#simple-time-based-automation-start-at-2300)
- [Start charging when price is extremely low and the EV is plugged in](Automation-Examples#start-charging-when-price-is-extremely-low-and-the-ev-is-plugged-in)
- [Start charging when solar surplus exceeds a threshold](Automation-Examples#start-charging-when-solar-surplus-exceeds-a-threshold)
- [Stop charging when price becomes high](Automation-Examples#stop-charging-when-price-becomes-high)
- [Start charging when plugged in during off-peak window](Automation-Examples#start-charging-when-plugged-in-during-off-peak-window)
- [Stop charging after a target energy amount](Automation-Examples#stop-charging-after-a-target-energy-amount-session-kwh)
- [Stop charging after a fixed duration](Automation-Examples#stop-charging-after-a-fixed-duration)
- [Switch to Green charge mode on solar surplus](Automation-Examples#switch-to-green-charge-mode-on-solar-surplus)
- [Switch back to Scheduled charge mode when surplus ends](Automation-Examples#switch-back-to-scheduled-charge-mode-when-surplus-ends)
- [Load shedding: stop charging on high home load](Automation-Examples#load-shedding-stop-charging-on-high-home-load)
- [Load shedding: resume charging when load recovers](Automation-Examples#load-shedding-resume-charging-when-load-recovers)
- [Energy dashboard trigger: daily grid import cap](Automation-Examples#energy-dashboard-trigger-daily-grid-import-cap)
- [Energy dashboard trigger: daily solar production threshold](Automation-Examples#energy-dashboard-trigger-daily-solar-production-threshold)
- [Related pages](Automation-Examples#related-pages)

Credential-backed Enphase actions require a Home Assistant administrator when invoked with a user context (since v4.2.4). Review the [action permission table](Using-the-Integration#action-permissions) if a dashboard or manually run script fails for a non-admin user. In v4.3.0, supported entity targets resolve to the owning charger or site; `device_id` always means a Home Assistant device-registry ID.

## Service call snippets

### Start charging (stored amps)

```yaml
service: enphase_ev.start_charging
target:
  device_id: <device_id>
```

### Start charging (explicit amps)

`charging_level` is applied only when the charger Charge Mode is **Manual** or **Scheduled**. In **Green** or **Smart** mode, Enphase controls the charging rate and the integration starts charging without sending the amps setpoint.

```yaml
service: enphase_ev.start_charging
target:
  device_id: <device_id>
data:
  charging_level: 24
  connector_id: 1
```

If this service call starts charging at full rate, check `select.<charger_name>_charge_mode` and switch it to Manual or Scheduled before calling `enphase_ev.start_charging`.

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

This administrator-only action starts IQ EV Charger live updates for the selected Enphase site. The selected device identifies its site; it does not limit the stream to that device. Use a Home Assistant device ID below, or pass the numeric Enphase ID as `data.site_id`.

```yaml
service: enphase_ev.start_live_stream
target:
  device_id: <device_id>
```

### Grid Mode actions

Use the guided **Configure -> Advanced -> Grid Mode** flow for manual changes. For deliberate automation, the Grid Mode actions are admin-only and require an Enphase config entry; they no longer accept device/entity targets or `site_id`.

Request the OTP:

```yaml
action: enphase_ev.request_grid_toggle_otp
data:
  config_entry_id: <config_entry_id>
```

After the four-digit code arrives, apply the requested mode:

```yaml
action: enphase_ev.set_grid_mode
data:
  config_entry_id: <config_entry_id>
  mode: off_grid
  otp: "1234"
```

Prefer building these calls in the Home Assistant action editor so its Enphase config-entry selector supplies the opaque ID. The bundled script and automation blueprints have also moved to config-entry selection; see [Grid Control OTP Workflow](Grid-Control-OTP#bundled-blueprints).

## IQ EV Charger device triggers

The integration provides four IQ EV Charger device triggers when the charger has the matching Charging or Plugged In binary sensor:

| Trigger | Fires when |
| --- | --- |
| `charging_started` | Charging changes from `off` to `on`. |
| `charging_stopped` | Charging changes from `on` to `off`. |
| `plugged_in` | Plugged In changes to on. |
| `unplugged` | Plugged In changes to off. |

The charging triggers require a real transition: `charging_started` does not fire merely because an unavailable sensor first becomes available as `on`, and `charging_stopped` does not fire merely because an unavailable sensor first becomes available as `off`. Plugged/unplugged triggers fire whenever their sensor changes to the named state.

### Create a trigger in the automation editor

1. Open **Settings -> Automations & scenes**.
2. Create or edit an automation.
3. Add a **Device** trigger.
4. Select the IQ EV Charger.
5. Select the required charging or cable trigger.

Prefer creating the trigger in the editor first so Home Assistant fills in the installation-specific identifiers. If a charger is removed and re-added as a different device, review automations that reference the old `device_id`.

![IQ EV Charger automation triggers](images/ev-charger-device-triggers.png)

### YAML fields

| Field | Description |
| --- | --- |
| `platform` | Required. Must be `device`. |
| `domain` | Required. Must be `enphase_ev`. |
| `device_id` | Required. The IQ EV Charger device-registry identifier. |
| `entity_id` | Required. The matching charging or plugged-in binary sensor. |
| `type` | Required. One of `charging_started`, `charging_stopped`, `plugged_in`, or `unplugged`. |

#### Charging started

```yaml
triggers:
  - platform: device
    domain: enphase_ev
    device_id: YOUR_CHARGER_DEVICE_ID
    entity_id: binary_sensor.iq_ev_charger_charging
    type: charging_started
```

#### Charging stopped

```yaml
triggers:
  - platform: device
    domain: enphase_ev
    device_id: YOUR_CHARGER_DEVICE_ID
    entity_id: binary_sensor.iq_ev_charger_charging
    type: charging_stopped
```

#### Plugged in

```yaml
triggers:
  - platform: device
    domain: enphase_ev
    device_id: YOUR_CHARGER_DEVICE_ID
    entity_id: binary_sensor.iq_ev_charger_plugged_in
    type: plugged_in
```

#### Unplugged

```yaml
triggers:
  - platform: device
    domain: enphase_ev
    device_id: YOUR_CHARGER_DEVICE_ID
    entity_id: binary_sensor.iq_ev_charger_plugged_in
    type: unplugged
```

The integration does not provide custom automation conditions. Combine these triggers with Home Assistant's standard device/entity state conditions, for example requiring the Plugged In binary sensor to be `on` before a charging action.

## Automation recipes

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
trigger:
  - platform: state
    entity_id: sensor.home_general_price_descriptor
    to: extremely_low
  - platform: state
    entity_id: binary_sensor.iq_ev_charger_plugged_in
    to: "on"
condition:
  - condition: state
    entity_id: binary_sensor.iq_ev_charger_plugged_in
    state: "on"
  - condition: state
    entity_id: sensor.home_general_price_descriptor
    state: extremely_low
action:
  - service: enphase_ev.start_charging
    target:
      device_id: <device_id>
mode: single
```

### Start charging when solar surplus exceeds a threshold

```yaml
alias: Start EV charging on solar surplus
description: ""
trigger:
  - platform: numeric_state
    entity_id: sensor.solar_export_power_w
    above: 2500
condition:
  - condition: state
    entity_id: binary_sensor.iq_ev_charger_plugged_in
    state: "on"
action:
  - service: enphase_ev.start_charging
    target:
      device_id: <device_id>
mode: single
```

### Stop charging when price becomes high

```yaml
alias: Stop EV charging on high price
trigger:
  - platform: state
    entity_id: sensor.home_general_price_descriptor
    to: high
action:
  - service: enphase_ev.stop_charging
    target:
      device_id: <device_id>
mode: single
```

### Start charging when plugged in during off-peak window

```yaml
alias: Start EV charging when plugged in off-peak
trigger:
  - platform: state
    entity_id: binary_sensor.iq_ev_charger_plugged_in
    to: "on"
condition:
  - condition: time
    after: "23:00:00"
    before: "06:00:00"
action:
  - service: enphase_ev.start_charging
    target:
      device_id: <device_id>
mode: single
```

### Stop charging after a target energy amount (session kWh)

```yaml
alias: Stop EV charging at 20 kWh session
description: ""
trigger:
  - platform: numeric_state
    entity_id: sensor.iq_ev_charger_last_session
    attribute: energy_consumed_kwh
    above: 20
condition:
  - condition: state
    entity_id: binary_sensor.iq_ev_charger_charging
    state: "on"
action:
  - service: enphase_ev.stop_charging
    target:
      device_id: <device_id>
mode: single
```

### Stop charging after a fixed duration

```yaml
alias: Stop EV charging after 2 hours
trigger:
  - platform: state
    entity_id: binary_sensor.iq_ev_charger_charging
    to: "on"
    for: "02:00:00"
action:
  - service: enphase_ev.stop_charging
    target:
      device_id: <device_id>
mode: single
```

### Switch to Green charge mode on solar surplus

```yaml
alias: Switch EV charge mode to Green on solar surplus
description: ""
trigger:
  - platform: numeric_state
    entity_id: sensor.solar_export_power_w
    above: 2000
condition:
  - condition: state
    entity_id: binary_sensor.iq_ev_charger_plugged_in
    state: "on"
action:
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
trigger:
  - platform: numeric_state
    entity_id: sensor.solar_export_power_w
    below: 500
    for: "00:10:00"
action:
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
trigger:
  - platform: numeric_state
    entity_id: sensor.house_power_w
    above: 9000
condition:
  - condition: state
    entity_id: binary_sensor.iq_ev_charger_charging
    state: "on"
action:
  - service: enphase_ev.stop_charging
    target:
      device_id: <device_id>
mode: single
```

### Load shedding: resume charging when load recovers

```yaml
alias: Resume EV charging when load recovers
description: ""
trigger:
  - platform: numeric_state
    entity_id: sensor.house_power_w
    below: 6000
    for: "00:05:00"
condition:
  - condition: state
    entity_id: binary_sensor.iq_ev_charger_plugged_in
    state: "on"
action:
  - service: enphase_ev.start_charging
    target:
      device_id: <device_id>
mode: single
```

### Energy dashboard trigger (daily grid import cap)

This example assumes a utility meter sensor such as `sensor.grid_import_daily_kwh`.

```yaml
alias: Stop EV charging at daily grid import cap
description: ""
trigger:
  - platform: numeric_state
    entity_id: sensor.grid_import_daily_kwh
    above: 25
action:
  - service: enphase_ev.stop_charging
    target:
      device_id: <device_id>
mode: single
```

### Energy dashboard trigger (daily solar production threshold)

This example assumes a utility meter sensor such as `sensor.solar_production_daily_kwh`.

```yaml
alias: Start EV charging after daily solar threshold
description: ""
trigger:
  - platform: numeric_state
    entity_id: sensor.solar_production_daily_kwh
    above: 10
condition:
  - condition: state
    entity_id: binary_sensor.iq_ev_charger_plugged_in
    state: "on"
action:
  - service: enphase_ev.start_charging
    target:
      device_id: <device_id>
mode: single
```

## Related pages

- [Using the Integration](Using-the-Integration#services-actions)
- [IQ EV Charger Device](IQ-EV-Charger)
- [IQ Battery Device](IQ-Battery)
