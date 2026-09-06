<img src="images/banners/battery-scheduler.svg" alt="Battery Scheduler banner" width="100%">

Use this page to enable and operate the battery schedule editor exposed on the IQ Battery device.

Battery schedule editing is optional and independent from EV charger schedule sync.

> **Requires write access:** Battery schedule actions require the same confirmed owner or installer battery write access as other battery write helpers.

## Contents

- [Enable scheduler](#enable-scheduler)
- [Use the editor](#use-the-editor)
- [Automation actions](#automation-actions)
- [Notes](#notes)
- [Related pages](#related-pages)

## Enable scheduler

| Step | Screenshot |
| --- | --- |
| 1. Open integration options for **Enphase Energy** and choose **Devices**. | <a href="images/options-v4-menu.png" target="_blank" rel="noopener"><img src="images/options-v4-menu.png" alt="Enphase Energy v4 options menu" width="420"></a> |
| 2. Under **Device Features**, enable **Battery Scheduler** and save. | <a href="images/options-v4-devices.png" target="_blank" rel="noopener"><img src="images/options-v4-devices.png" alt="Device Features with Battery Scheduler enabled" width="420"></a> |

## Use the editor

When enabled on supported battery sites, the **IQ Battery** device exposes:

- `Battery Schedule Summary` plus `Battery CFG Schedules`, `Battery DTG Schedules`, and `Battery RBD Schedules` diagnostic sensors with schedule IDs and full schedule objects in attributes.
- A site whose battery settings expose only a `dtgControl` start/end window can still receive the **Discharge To Grid Schedule** switch and its window attributes even when no DTG row exists in the schedule inventory.
- A shared editor surface using `Battery Schedule`, `Battery Schedule Type`, `Battery Schedule Start Time`, `Battery Schedule End Time`, `Battery Schedule Limit`, weekday switches, and `Battery Schedule Save` / `Battery Schedule Delete`.
- `Battery Schedule Refresh` for an immediate battery schedule refresh.

The shared editor uses a single form with a `New schedule` option instead of separate create/edit entity sets.

| Step | Screenshot |
| --- | --- |
| 1. Open the **IQ Battery** device and use the shared schedule editor to select, create, edit, save, or delete a battery schedule. | <a href="images/battery-schedule-editor.png" target="_blank" rel="noopener"><img src="images/battery-schedule-editor.png" alt="Battery schedule editor" width="420"></a> |
| 2. Review the schedule summary sensors for schedule IDs and full schedule details. | <a href="images/battery-schedule-summary-sensors.png" target="_blank" rel="noopener"><img src="images/battery-schedule-summary-sensors.png" alt="Battery schedule summary sensors" width="420"></a> |

## Automation actions

**Home Assistant permissions:** `add_schedule`, `update_schedule`, `delete_schedule`, and `update_cfg_schedule` require an administrator when called with a user context. `force_refresh` and `validate_schedule` retain their normal feature/Enphase permission checks. Entity targets are supported in v4.3.0; choose a battery/site entity belonging to one loaded Enphase site. See [action targets](Using-the-Integration#selecting-action-targets).

| Action | Use it for |
| --- | --- |
| `enphase_ev.force_refresh` | Refresh battery schedule data from Enphase immediately. Optional fields: `site_id`, `config_entry_id`. |
| `enphase_ev.add_schedule` | Create a battery schedule for `cfg`, `dtg`, or `rbd`. Requires `schedule_type`, `start_time`, `end_time`, `limit`, and `days`. |
| `enphase_ev.update_schedule` | Update a battery schedule by ID. Requires `schedule_id`, `schedule_type`, `start_time`, `end_time`, `limit`, `days`, and `confirm`. |
| `enphase_ev.delete_schedule` | Delete one or more battery schedules. Requires `confirm` plus `schedule_id` or `schedule_ids`. |
| `enphase_ev.validate_schedule` | Check whether schedule editing is available for a battery schedule family. Requires `schedule_type`. |

## Notes

- `schedule_type` values are `cfg`, `dtg`, and `rbd`.
- `days` uses weekday numbers with Monday=`1` through Sunday=`7`.
- These actions require the same confirmed owner/installer battery write access as other battery write helpers.
- `Battery Schedule Refresh` and `enphase_ev.force_refresh` refresh battery schedule data only; they do not modify schedules.
- In v4 the Battery Schedule Summary and CFG/DTG/RBD schedule sensors are removed from the entity registry whenever **Enable Battery Scheduler** is off. Re-enable the feature to restore the editor and those diagnostic sensors.

## Related pages

- [IQ Battery Device](IQ-Battery)
- [Charge From Grid Schedule](Charge-From-Grid-Schedule)
