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
