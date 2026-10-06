<img src="images/banners/envoy-history-migration.svg" alt="Envoy History Migration banner" width="100%">

The integration includes an optional **Migrate Envoy history** assistant in the Options flow.

Use it when you want Enphase Energy site totals to reuse existing Energy dashboard `entity_id` values so long-term Home Assistant statistics continue under this integration.

The flow is anchored to an Enphase Envoy source entry, but the mapping step can also include other compatible cumulative energy sensors, such as template sensors, when they already exist in Home Assistant.

## Contents

- [Before you start](#before-you-start)
- [Run the migration assistant](#run-the-migration-assistant)
- [How it works](#how-it-works)
- [When to use it](#when-to-use-it)
- [Recommended checks after migration](#recommended-checks-after-migration)
- [Rollback](#rollback)
- [Related pages](#related-pages)

## Before you start

- Create a full Home Assistant backup.
- Confirm the Enphase Energy integration is already set up and its site energy sensors are available.
- Keep the old Enphase Envoy entities in the entity registry.
- If the Envoy integration is already unloaded, the assistant can still discover compatible Envoy sensors from existing recorder statistics.

## Run the migration assistant

| Step | Screenshot |
| --- | --- |
| 1. In Home Assistant, go to Settings -> Devices and Services -> Integrations and open the **Enphase Energy** integration entry. | <a href="images/integration-entry-v5.png" target="_blank" rel="noopener"><img src="images/integration-entry-v5.png" alt="Enphase Energy b6 integration entry with site identifier redacted." width="840"></a> |
| 2. Open **Options**, then choose **Migrate Envoy history**. | <a href="images/options-v5-menu.png" target="_blank" rel="noopener"><img src="images/options-v5-menu.png" alt="Enphase Energy Options menu with Polling, Devices, Features, Notifications, Authentication, Advanced, and Migrate Envoy history." width="420"></a> |
| 3. If more than one Envoy source is available, choose the Enphase Envoy entry to migrate from. | - |
| 4. Confirm that you have a recent Home Assistant backup. | — |
| 5. Review the suggested mappings and keep only sensors that represent the same cumulative energy total. Blank fields are skipped. | — |
| 6. Confirm the selected entity ID reassignment and choose whether to disable archived source sensors after migration. | <a href="images/envoy-migration-confirm.png" target="_blank" rel="noopener"><img src="images/envoy-migration-confirm.png" alt="Envoy migration final confirmation" width="420"></a> |
| 7. After the assistant completes, verify the Energy dashboard and Developer Tools -> Statistics after the next refresh. | <a href="images/enphase-cloud-sensors-v5.png" target="_blank" rel="noopener"><img src="images/enphase-cloud-sensors-v5.png" alt="Enphase Cloud Sensors card with Battery Power, Grid Power, Consumption Power, Production Power and cumulative site energy totals. Used for Energy dashboard/migration examples too." width="420"></a> |

## How it works

Intermediate migration forms use **Next**; the final reassignment still requires explicit confirmation. In b6, restored site totals retain the last accepted energy through missing/invalid cloud data and hold lower cloud corrections until they catch up. Confirmed resets still clear migration offsets, with grid-export reset detection comparing the original export composition. These safeguards preserve continuity; they do not change which source/target mappings are compatible.

The assistant:

1. Lets you pick an Envoy source entry when more than one is present.
2. Suggests likely source-to-Enphase mappings for compatible cumulative energy totals.
3. Validates that the selected sensors are compatible energy totals and warns for confirmation if the Enphase Energy value is lower than the Envoy value.
4. Temporarily unloads the selected Envoy integration entry while the migration runs if one or more selected mappings use Envoy entities.
5. Renames the selected source entities to archived legacy `entity_id` values.
6. Renames the Enphase Energy entities to the original source `entity_id` values.
7. Reloads Enphase Energy and restores the Envoy integration so non-migrated Envoy entities remain available.

Archived source sensors are disabled by default when the selected mappings use Envoy entities so they do not conflict with the migrated Enphase Energy sensors. For external-only migrations, archived source sensors are left enabled by default. The migration remains explicit and optional. Blank mapping fields are skipped.

Lower Enphase totals no longer hard-block the migration by themselves. The assistant now shows a detailed warning and asks for confirmation so you can proceed when the lower total is expected.

## When to use it

Use this assistant if you are moving from the core Enphase Envoy integration and want to preserve long-running Energy dashboard statistics without rebuilding dashboard history.

If you do not need to preserve existing Envoy-based Energy dashboard `entity_id` values, you can skip this migration and map the Enphase Energy sensors directly in Home Assistant.

## Recommended checks after migration

- Open the Home Assistant Energy dashboard and confirm the expected entities are still selected.
- Check Developer Tools -> Statistics for any statistics warnings.
- Verify the Enphase Energy entities now own the migrated `entity_id` values.
- Confirm any remaining non-migrated Envoy entities are available again after the reload.

## Rollback

Restoring the Home Assistant backup taken before migration is the safest rollback path.

## Related pages

- [Getting Started](Getting-Started)
- [Using the Integration](Using-the-Integration)
