# Automation Examples

Use the UI to select the target device or entity. The examples below show service calls with a `device_id` placeholder.

## Start charging (stored amps)

```yaml
service: enphase_ev.start_charging
target:
  device_id: <device_id>
```

## Start charging (explicit amps)

```yaml
service: enphase_ev.start_charging
target:
  device_id: <device_id>
data:
  charging_level: 24
  connector_id: 1
```

## Stop charging

```yaml
service: enphase_ev.stop_charging
target:
  device_id: <device_id>
```

## Trigger an OCPP message

```yaml
service: enphase_ev.trigger_message
target:
  device_id: <device_id>
data:
  requested_message: MeterValues
```

## Start live stream (short burst of fast updates)

```yaml
service: enphase_ev.start_live_stream
target:
  device_id: <device_id>
```

## Simple time-based automation (start at 23:00)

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

## Start charging when price is extremely low and the EV is plugged in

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

## Start charging when solar surplus exceeds a threshold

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

## Stop charging when price becomes high

```yaml
alias: Stop EV charging on high price
description: ""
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

## Start charging when plugged in during off-peak window

```yaml
alias: Start EV charging when plugged in off-peak
description: ""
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
