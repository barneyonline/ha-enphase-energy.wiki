## Scope and availability

These entities appear only when the site reports compatible battery or system-controller capabilities.

- Battery control entities attach to the **IQ Battery** device.
- Storm/system-profile state sensors are attached to the **IQ Gateway** device.
- Grid-control entities are documented on the **IQ Gateway** device.
- Integration options expose **Enable Battery Scheduler** separately from **Enable EV Charger Scheduler**.
- Write controls stay hidden when Enphase reports the capability as unavailable or the account does not have confirmed owner/installer write access.
- Battery reserve and charge-from-grid availability prefer Enphase `cfgControl` visibility flags when those are present.
- The `Charge From Grid Schedule` switch only appears when Enphase exposes the writable force-schedule toggle.
- `Battery CFG Schedule Status` reports whether the charge-from-grid schedule is absent (`None`), waiting on Envoy sync (`Pending`), or active (`Active`).
- While `Battery CFG Schedule Status` is `Pending`, CFG schedule updates are blocked to avoid conflicting writes while Enphase is still syncing the previous change.
- The `Update CFG Schedule` action updates start time, end time, and/or limit in one request.
- While a write is pending, `System Profile Status` shows `Updating...` and charger `Storm Guard` can show `Updating`.
- CFG/DTG/RBD schedule-family switches expose the current start time, end time, limit, and pending/status metadata as switch attributes.

## Locate controls

| Step | Screenshot |
| --- | --- |
| 1. Open the **IQ Battery** device to review battery controls and schedule-related entities. | <img src="images/battery-controls-device-overview.png" alt="Battery controls on IQ Battery device" width="420"> |

Use [IQ Gateway Device](IQ-Gateway) for system profile, storm, and grid-control entities.

## Device map

| Device | Use it for |
| --- | --- |
| [IQ Battery Device](IQ-Battery) | Reserve, charge-from-grid controls/schedule, CFG/DTG/RBD schedule switches, battery schedule editor entities, battery schedule summary sensors, shutdown level, battery mode/status/telemetry, backup-history calendar. |
| [IQ Gateway Device](IQ-Gateway) | System Profile select, Cancel Pending Profile Change, Storm Alert Opt Out, System Profile Status, Grid Mode, Grid Control Status, and Request Grid Toggle OTP / grid-mode actions. |

## Related workflows

- [Battery Backup History](Battery-Backup-History)
- [Battery Scheduler](Battery-Scheduler)
- [Charge From Grid Schedule](Charge-From-Grid-Schedule)
- [Grid Control OTP Workflow](Grid-Control-OTP)
