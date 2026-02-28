# IQ System Controller Device

The **IQ System Controller** device is created when Enphase exposes system-controller capability for the site.  
Grid control entities can fall back to the **IQ Gateway** device if a dedicated System Controller device is not available.

## Controls

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `button.enphase_site_<site_id>_request_grid_toggle_otp` | Button | Request OTP for grid mode change flow. | Stateless action (press only). | Triggers OTP delivery (email/SMS) for subsequent grid mode change. |
| `enphase_ev.request_grid_toggle_otp` | Service | Service equivalent of the OTP button. | Stateless action call. | Requests OTP for selected site. |
| `enphase_ev.set_grid_mode` | Service | Change site grid mode with OTP validation. | `mode`: `on_grid` or `off_grid`; `otp`: 4-digit numeric code | Validated mode switch request using OTP. |

## Sensors

| Entity | Type | What it is | States/options | Meaning |
| --- | --- | --- | --- | --- |
| `sensor.enphase_site_<site_id>_grid_mode` | Sensor | Effective site grid mode. | `on_grid`, `off_grid`, `unknown` | `on_grid`: connected to grid. `off_grid`: islanded/off-grid mode. `unknown`: mixed/ambiguous/unsupported raw state set. |
| `sensor.enphase_site_<site_id>_grid_control_status` | Sensor | Grid toggle readiness status. | `ready`, `blocked`, `pending`, or `unknown`/`unavailable`; `blocked_reasons`: `disable_grid_control`, `active_download`, `sunlight_backup_system_check`, `grid_outage_check` | `ready`: toggle allowed. `blocked`: blocked by one or more guard flags. `pending`: user-initiated toggle in progress. |

## Diagnostic sensors

No dedicated extra diagnostic sensor is guaranteed on this device.  
System-controller inventory diagnostics are exposed via `sensor.enphase_site_<site_id>_system_controller` (documented under [IQ Gateway Device](Device-IQ-Gateway)).

## Notes

- `sensor.enphase_site_<site_id>_grid_control_status` exposes guard attributes such as `blocked_reasons`, `active_download`, `sunlight_backup_system_check`, and `grid_outage_check`.
- If grid-control capability is stale or unsupported, related entities become unavailable.
