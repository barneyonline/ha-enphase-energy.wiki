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

```yaml
service: enphase_ev.start_live_stream
target:
  device_id: <device_id>
```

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
