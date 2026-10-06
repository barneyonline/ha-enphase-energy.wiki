<img src="images/banners/activity.svg" alt="Activity banner" width="100%">

Descriptive Home Assistant Activity entries are optional and **disabled by default** in **v5.0.0b6**.

## Enable descriptive entries

Open **Configure / Options -> Notifications -> Enable Descriptive Activity Entries** and save. Open the Activity panel, filter to the Enphase device/entity, and select an entry. The descriptive message appears in the **Event** row of the Activity details popup.

Messages accompany ordinary state-change entries. Entity states and automation behaviour retain their existing meanings. No frontend extension or additional cloud polling is required.

<a href="images/options-v5-notifications.png" target="_blank" rel="noopener"><img src="images/options-v5-notifications.png" alt="Notifications form showing all three switches, including Enable Descriptive Activity Entries and independent Repair settings." width="420"></a>

## What is described

| Source | Examples |
| --- | --- |
| System Events | Active and recovered conditions, with sanitized Enphase fault descriptions when supplied. A missing description does not establish a fault cause. |
| Service Status and cloud diagnostics | Service degradation/recovery, reachability, and errors. |
| IQ EV Charger | Reported charger status and recovery. |
| IQ Gateway / IQ Microinverters | Connectivity changes. |
| IQ Battery | Overall battery status changes. |
| Export Limit | Requested settings and request outcomes; confirmation requires matching gateway readback. |
| Heat Pump | Reported status and SG Ready changes. |

Only enabled status entities participate. The first valid observation after setup, reload, discovery, or enabling the option establishes a quiet baseline. Repeated polls, ordinary report timestamps, and retry countdowns do not create descriptive entries.

## Language, retention, and Repairs

Descriptions use Home Assistant's configured language and timezone and follow its Activity filters and Recorder retention. Turning the option off stops new descriptive entries; existing entries remain subject to Recorder retention.

**Enable Degraded Service Repairs**, **Enable System Event Repair Notifications**, and **Enable Descriptive Activity Entries** are independent settings. Activity does not replace the System Event History calendar, System Events Problem sensor, Update Status sensors, or Repairs.

## Related pages

- [Getting Started: Notifications](Getting-Started#notifications)
- [Enphase Cloud](Enphase-Cloud)
- [Control Updates](Control-Updates)
- [Troubleshooting and Support](Troubleshooting-and-Support)
