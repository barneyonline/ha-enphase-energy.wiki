# Scheduler Support

This integration can sync Enphase schedules into Home Assistant and let you edit them. Scheduler support is optional and disabled by default.

## Enable Scheduler Support
1. Open the integration options for Enphase EV Charger 2 (Cloud).
2. Toggle **Enable Scheduler Support** on.
3. Save and wait a moment for the first sync.

When enabled, the integration creates Home Assistant Schedule helpers for each Enphase "CUSTOM" schedule slot.

## View and Edit Schedules
- Schedule helpers appear as `schedule` entities in Home Assistant.
- Open a schedule helper to edit its time blocks and days.
- Changes are pushed back to Enphase on the next sync.

Editing a schedule does not automatically enable it. Use the toggle switch below to control whether a schedule is active.

## Enable or Disable a Schedule
- Each schedule gets a switch entity named `"<Schedule Name>"`.
- Turn the switch on or off to enable or disable the schedule in Enphase.

## Off Peak Schedule Behavior
- The Enphase Off Peak schedule is not shown as a schedule helper.
- If an Off Peak schedule exists on the Enphase side, the integration creates a switch named `"Off Peak Schedule"` so you can enable or disable it.

## Sync Timing
- Sync runs on startup when the feature is enabled.
- The integration refreshes schedules every 5 minutes.
- Schedule edits and toggle changes are pushed immediately, then picked up on the next refresh.

## Disable Scheduler Support
1. Turn **Enable Scheduler Support** off in the integration options.
2. The integration removes all schedule helpers and schedule switches.
3. Scheduler syncing stops.

Re-enable the option to recreate and resync schedules.

## Troubleshooting
- If schedules do not appear, confirm **Enable Scheduler Support** is on and wait for a sync cycle.
- Only Enphase "CUSTOM" schedules are editable in Home Assistant.
