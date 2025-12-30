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
  - device_id: 9b7f7d9df46ec3d363388e3bbf5e2d87
    domain: button
    entity_id: 2a0ce4c4509e41ddc52b9f51b75d2fd4
    type: press
mode: single
```
