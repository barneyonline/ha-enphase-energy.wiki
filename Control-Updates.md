<img src="images/banners/energy-manager/control-updates.png" alt="Control updates" width="100%">

Use **Update Status** to distinguish a requested control change from the state confirmed by Enphase.

## Confirmed values and requests

**Export Limit**, **System Profile** and **Charge Mode** dropdowns show the requested selection while pending. Read the matching sensor for the confirmed value and **Update Status** for progress. Wait for the request to finish before choosing again.

On supported sites an MQTT response can update Battery Reserve request status or trigger a fresh System Profile read. The displayed reserve still follows BatteryConfig. A profile request is confirmed when fresh readback matches.

| State | Meaning |
| --- | --- |
| `idle` | No pending, unconfirmed, or failed update. Individual completed updates can remain in attributes. |
| `pending` | A request is awaiting fresh confirmation. |
| `unconfirmed` | Confirmation has not arrived within the bounded window, normally ten minutes. This does not prove the command failed. |
| `failed` | A tracked write failed. Inspect the affected control and its error before retrying. |

Aggregate priority is pending, then unconfirmed, then failed. The `updates` attribute identifies individual controls and usually contains `status`, `requested`, and `confirmed`. Export Limit uses its own durable request attributes inside `updates.export_limit`; Grid Profile can include a pending profile ID.

## Where to look

| Device | Progress covered |
| --- | --- |
| Each IQ EV Charger | Its charging commands, current/settings, mode, authentication, battery-assisted charging, and shared Storm Guard EV preference. |
| IQ Gateway | System Profile, site Storm Guard and opt-out, Grid Mode, Grid Profile, Export Limit, and gateway-hosted tariff edits. System-controller control progress is reported here. |
| IQ Battery | Reserve, shutdown level, PowerMatch, charge-from-grid, after-peak use, schedule switches, and battery schedule create/update/delete. |
| Enphase Cloud | Tariff-only progress when tariff controls are hosted on Cloud because no gateway device owns them. |

Use your actual Home Assistant entity IDs. Gateway and battery sensor registry keys are `envoy_update_status` and `encharge_update_status`; each charger has a serial-scoped `update_status` key. Names can change when the user customizes a device or entity.

Charger Update Status can remain visible through later charger cloud read failures. It shows local command progress and does not make cached charger telemetry fresh or confirm a command during an outage.

<a href="images/update-status-gateway-v5.png" target="_blank" rel="noopener"><img src="images/update-status-gateway-v5.png" alt="Gateway Update Status is currently Idle; Activity shows earlier Pending and Idle transitions. Requested/confirmed attributes are not expanded." width="420"></a>

This example is currently Idle; its ordinary Activity history shows earlier Pending-to-Idle transitions. Open entity details to inspect `updates`, requested and confirmed values.

<a href="images/update-status-battery-v5.png" target="_blank" rel="noopener"><img src="images/update-status-battery-v5.png" alt="Battery Update Status in Idle with no Activity entries. Requested/confirmed attributes are not expanded." width="420"></a>

Battery Update Status in Idle. A quiet Activity panel does not prove a control write was exercised.

<a href="images/update-status-charger-v5.png" target="_blank" rel="noopener"><img src="images/update-status-charger-v5.png" alt="Charger Update Status in Idle with no Activity entries. Requested/confirmed attributes are not expanded." width="420"></a>

Charger Update Status in Idle. This capture illustrates the entity location/state, not a pending write.

Battery Reserve also exposes `reserve_source`, `pending`, `backend_pending`, `requested_reserve_percentage`, and `control_update_status`. These distinguish local intent from Enphase’s cloud pending flag, including when a profile transaction owns the reserve change. Local confirmation can leave `backend_pending: true`; neither idle tracking nor a matching cloud value verifies the gateway’s enforced reserve. See [IQ Battery](IQ-Battery#recovery-and-freshness).

The charger’s Default Charge Level retains the last confirmed numeric current while a write awaits numeric configuration readback. Requested current remains separate in charger Update Status; an older summary or acknowledgement cannot confirm it.

## Avoid conflicting writes

Wait for readback before submitting a conflicting change. Conflict guards cover charger settings and commands, battery profiles/settings/schedules, Storm Guard, grid controls, and tariffs. Extra confirmation polling is bounded. An explicit **Stop** remains available during a pending Start and newer stop intent supersedes obsolete starts, retries, and automatic resumes.

If a command remains unconfirmed, check the owning device, its requested/confirmed attributes, and relevant Repairs. Repeated writes are not a substitute for fresh readback.

## Recover an overdue System Profile change

System Profile controls and progress belong to **IQ Gateway**, even though the request changes battery behaviour.

1. After ten minutes without confirmation, open **Settings -> System -> Repairs -> Energy Manager for Enphase battery profile update pending**.
2. Select **Check again** to fetch fresh status. Checks continue automatically if it is still pending.
3. If cancellation is appropriate, select **Cancel change** and review **Cancel pending profile change?** before submitting.
4. The flow checks that it still refers to the same pending request. If the request changes, close the flow and reopen the current Repair.

Cancellation does not restore a profile that has already taken effect. If the integration is unloaded, load it before reopening the Repair. Connection and account-permission failures remain visible so you can retry after recovery.

There is no button action for automating profile cancellation. Use the Repair workflow above and the owning device’s **Update Status** to check progress.

## Recover disagreement between profile sources

**Battery profile sources disagree** is separate from an overdue pending-change Repair. It appears after recent Enphase configuration and live battery status readings disagree for more than ten minutes.

An active Storm Alert suppresses this mismatch warning. After opt-out, **Battery profile appears stuck after Storm Guard opt-out** is a separate Repair. Choose **Check again** to refresh both sources. This check does not write a profile.

1. Open **Settings -> System -> Repairs -> Battery profile sources disagree** and choose **Check again** to refresh both sources.
2. If the mismatch persists and the live battery profile is the intended one, choose **Retry profile from battery status**.
3. Review the displayed profile and reserve, then explicitly confirm. The flow rechecks current sources, alerts, and permissions before writing.

The integration does not retry or restore a profile automatically. A pending write, changed evidence, stale sources, or conflicting alert command invalidates the recovery context.

## Related pages

- [IQ Gateway](IQ-Gateway)
- [IQ Battery](IQ-Battery)
- [IQ EV Charger](IQ-EV-Charger)
- [Export Limit](Export-Limit)
