<img src="images/banners/charge-from-grid-schedule.svg" alt="Charge From Grid Schedule banner" width="100%">

Use this page when you only need to adjust the existing charge-from-grid schedule window or limit.

Use `enphase_ev.update_cfg_schedule` when you want to change the charge-from-grid window and charge limit together in one write.

## Contents

- [Action example](#action-example)
- [Notes](#notes)
- [Related pages](#related-pages)

`enphase_ev.update_cfg_schedule` requires a Home Assistant administrator in addition to Enphase battery write access. In v4.3.0, you can select a battery/site entity as the target; use `site_id` only for the numeric Enphase site ID, not a Home Assistant device ID.

## Action example

```yaml
service: enphase_ev.update_cfg_schedule
target:
  device_id: <your_battery_device_id>
data:
  start_time: "02:00:00"
  end_time: "08:00:00"
  limit: 90
```

## Notes

- You can provide any combination of `start_time`, `end_time`, and `limit`; omitted values are preserved from the current schedule.
- This action is preferred over separate start/end/limit updates when you want one cloud update.
- This is the simplest path for an existing CFG schedule when you do not need the full battery schedule editor or schedule ID based CRUD actions.
- Use the shared [Battery Scheduler](Battery-Scheduler) editor when you want to create a new CFG/DTG/RBD slot or edit a non-CFG battery schedule by schedule ID.
- If the current CFG schedule is still `Pending`, wait for it to return to `Active` before sending another schedule update.

## Related pages

- [IQ Battery Device](IQ-Battery)
- [Battery Scheduler](Battery-Scheduler)
