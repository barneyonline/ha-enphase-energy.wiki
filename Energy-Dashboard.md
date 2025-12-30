# Energy Dashboard

Site-level energy sensors (disabled by default) map directly to Energy Dashboard slots:

- Grid Consumption -> Site Grid Import
- Return to Grid -> Site Grid Export
- Solar Production -> Site Solar Production
- Battery Charge / Discharge -> Site Battery Charge and Site Battery Discharge

Site Consumption is available for total usage tracking and custom dashboards, but it is not required by the Energy Dashboard.

These sensors live on the Site device with `device_class: energy`, `state_class: total_increasing`, and kWh units, and they track lifetime totals with reset guards.

The charger Lifetime Energy sensor remains available for per-charger consumption tracking if you prefer.
