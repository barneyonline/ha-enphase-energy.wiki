# Support and Issue Reporting

## Where to report issues

- GitHub issues: https://github.com/barneyonline/ha-enphase-ev-charger/issues
- GitHub discussions: https://github.com/barneyonline/ha-enphase-ev-charger/discussions

## Before opening an issue

- Review [Troubleshooting](Troubleshooting).
- Confirm the Home Assistant version and integration version.
- Download diagnostics from the integration and attach them to the issue.

## Diagnostics and logs

### Diagnostics

Home Assistant -> Settings -> Devices and Services -> Enphase EV Charger 2 (Cloud) -> Download Diagnostics.

Diagnostics redact sensitive headers and credentials.

### Debug logging

Add the following to `configuration.yaml`, restart Home Assistant, then reproduce the issue:

```yaml
logger:
  default: info
  logs:
    custom_components.enphase_ev: debug
```

Include the relevant log excerpt and describe the exact steps to reproduce.
