# Troubleshooting and Support

## Troubleshooting

- 401 Unauthorized: Open the integration options and choose Start reauthentication to refresh credentials.
- No entities: Check that your serial is present in the /status response (evChargerData), and matches the configured serial.
- Rate limiting: Increase scan_interval to 60s or more.
- wrong_account: The reconfigure flow stays tied to the site that was originally configured. Remove and re-add the integration if you need to link a different site/account.

![Repair flow success](images/repair-success.png)

## Known limitations

- Cloud connectivity is required; local endpoints need installer scope today.
- MFA can be required depending on your Enlighten account configuration.
- Site-only mode keeps site energy sensors but skips charger entities.

## FAQ

### Why do I see a 401 Unauthorized error?

Start reauthentication from the integration options.

### Why do I have no entities after setup?

Confirm the charger is selected in the config flow and that the serial appears in the /status response (evChargerData).

### How often does the integration update?

The default poll interval is 60 seconds. You can adjust polling intervals in the integration options.

### Can I use local endpoints instead of the cloud?

Not currently. Local EV endpoints require installer scope. See [Future local path](Technical-Reference#future-local-path).

### What is site-only mode?

Site-only mode keeps the site device and lifetime energy sensors active when no chargers are present. See [Options](Getting-Started#options).

### Why did charging pause after I changed amps?

The integration pauses and restarts charging to apply the new limit. See [Behaviours](Using-the-Integration#behaviours).

### How do I reduce rate limiting?

Increase scan_interval in options to 60 seconds or more.

## System health and diagnostics

### System health

Settings -> System -> Repairs -> System Health:

- Site ID: your configured site identifier
- Can reach server: live reachability to Enlighten cloud
- Last successful update: timestamp of most recent poll
- Cloud latency: round-trip time for the last status request

### Diagnostics

Downloaded JSON excludes sensitive headers (e-auth-token, Cookie) and other secrets.

![Site diagnostic sensors](images/site-diagnostic-sensors.png)

## Support and issue reporting

### Where to report issues

- GitHub issues: https://github.com/barneyonline/ha-enphase-ev-charger/issues
- GitHub discussions: https://github.com/barneyonline/ha-enphase-ev-charger/discussions

### Before opening an issue

- Review Troubleshooting and confirm Home Assistant/integration versions.
- Download diagnostics from the integration and attach them to the issue.

### Diagnostics and logs

#### Diagnostics

Home Assistant -> Settings -> Devices and Services -> Enphase EV Charger 2 (Cloud) -> Download Diagnostics.

Diagnostics redact sensitive headers and credentials.

#### Debug logging

Add the following to configuration.yaml, restart Home Assistant, then reproduce the issue:

```yaml
logger:
  default: info
  logs:
    custom_components.enphase_ev: debug
```

Include the relevant log excerpt and describe the exact steps to reproduce.

## Privacy and rate limits

- Credentials are stored in Home Assistant config entries and redacted from diagnostics.
- The integration polls /status every 60 seconds by default (configurable).
- Uses the Enlighten login flow to obtain session headers and refreshes them automatically when the password is stored.
