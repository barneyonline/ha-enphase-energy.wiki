<img src="images/banners/enphase-style/charge-from-grid-schedule.png" alt="Charge From Grid Schedule banner" width="100%">

Use this page when you only need to adjust the existing charge-from-grid schedule window or limit.

Use `enphase_ev.update_cfg_schedule` when you want to change the charge-from-grid window and charge limit together in one write.

## Contents

- [Action example](#action-example)
- [Notes](#notes)
- [Related pages](#related-pages)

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

- Check **Charge Battery From Grid** separately. Under [AI Optimisation](IQ-Battery#ai-optimisation) the schedule switch can be unavailable while grid charging is enabled. **Battery CFG Schedule Status** tracks schedule synchronisation.
- You can provide any combination of `start_time`, `end_time`, and `limit`; omitted values are preserved from the current schedule.
- This action is preferred over separate start/end/limit updates when you want one cloud update.
- This is the simplest path for an existing CFG schedule when you do not need the full battery schedule editor or schedule ID based CRUD actions.
- Use the shared [Battery Scheduler](Battery-Scheduler) editor when you want to create a new CFG/DTG/RBD slot or edit a non-CFG battery schedule by schedule ID.
- If the current CFG schedule is still `Pending`, wait for it to return to `Active` before sending another schedule update.

Use the IQ Battery diagnostic [Update Status](Control-Updates) to distinguish the requested window/limit from confirmed values. A successful action call alone is not confirmation that Enphase has applied the schedule.

## Related pages

- [IQ Battery Device](IQ-Battery)
- [Battery Scheduler](Battery-Scheduler)
