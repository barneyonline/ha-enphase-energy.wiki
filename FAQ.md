# FAQ

## Why do I see a 401 Unauthorized error?

Start reauthentication from the integration options. See [Troubleshooting](Troubleshooting).

## Why do I have no entities after setup?

Confirm the charger is selected in the config flow and that the serial appears in the `/status` response (`evChargerData`). See [Troubleshooting](Troubleshooting).

## How often does the integration update?

The default poll interval is 30 seconds. You can adjust polling intervals in [Options](Options).

## Can I use local endpoints instead of the cloud?

Not currently. Local EV endpoints require installer scope. See [Future Local Path](Future-Local-Path).

## What is site-only mode?

Site-only mode keeps the site device and lifetime energy sensors active when no chargers are present. See [Options](Options).

## Why did charging pause after I changed amps?

The integration pauses and restarts charging to apply the new limit. See [Behaviours](Behaviours).

## How do I reduce rate limiting?

Increase the `scan_interval` in options to 30 seconds or more. See [Options](Options).
