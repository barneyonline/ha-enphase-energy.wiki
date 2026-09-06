<img src="images/banners/enphase-cloud.svg" alt="Enphase Cloud Device banner" width="100%">

The **Enphase Cloud** device is always created. It hosts cloud connectivity diagnostics, site-level energy-flow and live power sensors, and supported optional weather, homeowner event-history, and VPP/ELRP event entities.

## Contents

- [Where to find it](#where-to-find-it)
- [Device views](#device-views)
- [Controls](#controls)
- [Weather](#weather)
- [System Event History calendar](#system-event-history-calendar)
- [VPP Events calendar and sensors](#vpp-events-calendar-and-sensors)
- [Sensors](#sensors)
- [Current Power Consumption](#current-power-consumption)
- [Diagnostic sensors](#diagnostic-sensors)
- [Attributes](#attributes)
- [Notes](#notes)
- [Related pages](#related-pages)

## Where to find it

Home Assistant -> Settings -> Devices and Services -> Enphase Energy -> Devices -> **Enphase Cloud**.

## Device views

| View | Screenshot |
| --- | --- |
| **Sensors** show site energy totals and current power values. | <a href="images/enphase-cloud-sensors.png" target="_blank" rel="noopener"><img src="images/enphase-cloud-sensors.png" alt="Enphase Cloud v4 sensors" width="360"></a> |
| **Diagnostic** shows Cloud Reachable, optional Active System Events, polling health, latency, error, and backoff status. | <a href="images/enphase-cloud-diagnostic.png" target="_blank" rel="noopener"><img src="images/enphase-cloud-diagnostic.png" alt="Enphase Cloud v4 diagnostic entities" width="360"></a> |

## Controls

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| None | - | No controls are exposed on this device. | - | - |

## Weather

Weather is disabled by default. Enable it under **Options -> Devices -> Device Features -> Enable weather**. The integration then fetches current site conditions from an authenticated Enphase endpoint and creates `weather.<site_name>_weather` only after that endpoint returns a valid current temperature. Enabling the option does not guarantee that the account/site supports the entity. Turning the option off stops weather discovery and polling and removes any weather entity previously created by this integration.

Weather polls independently every 15 minutes. Temporary endpoint failures are treated as an optional-service problem: unaffected integration entities continue operating and the entire integration is not marked failed.

![Enphase site weather](images/enphase-cloud-weather.png)

## System Event History calendar

`System Event History` is a site-level `Calendar` entity on the Enphase Cloud device. It exposes the localized Enphase homeowner event feed for the date range requested by a Home Assistant calendar card, dashboard, or automation. The entity is created only after the homeowner-events endpoint succeeds; an account or site for which Enphase confirms the endpoint is unsupported does not retain a permanently unavailable calendar entity.

This calendar uses the ordinary authenticated homeowner event feed. It does not require the installer-only System Dashboard access used by `Active System Events`. Event summaries prefer Enphase's localized description, with the event type or event key as a fallback. Site IDs, serial numbers, and other device identifiers are removed before summaries and recommended-action descriptions are exposed to Home Assistant.

The integration follows Enphase's cursor pagination only as far as needed for the requested range and applies bounded page and row limits. Identical range and locale requests are cached for 15 minutes. If an event does not include a later clear time, Home Assistant represents it as a one-minute calendar event.

- **Registry unique ID:** `enphase_ev_site_<site_id>_system_event_history`
- **Availability:** after the first successful homeowner event-history response
- **Current-event state:** none; events are retrieved on demand for the requested calendar range

## VPP Events calendar and sensors

VPP/ELRP monitoring is read-only and disabled by default. Enable **Options -> Devices -> Device Features -> Enable VPP events**. While disabled, the integration makes no requests to Enphase's VPP service.

On an enrolled site, the first valid event response creates six entities on the Enphase Cloud device:

| Name | Type | Description | Entity |
| --- | --- | --- | --- |
| VPP Events | `Calendar` | Cached Enphase VPP/ELRP events. Calendar summaries show the subtype (or type) and status; descriptions include normalized type, subtype, and status only. | <code>calendar.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>vpp_<wbr>events</code> |
| Next VPP Event Start | `Timestamp sensor` | Start of the current or next non-terminal event. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>vpp_<wbr>next_<wbr>event_<wbr>start</code> |
| Next VPP Event End | `Timestamp sensor` | End of the current or next non-terminal event. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>vpp_<wbr>next_<wbr>event_<wbr>end</code> |
| Next VPP Event Type | `Sensor` | Event type returned by Enphase, preserving unknown strings. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>vpp_<wbr>next_<wbr>event_<wbr>type</code> |
| Next VPP Event Subtype | `Sensor` | Event subtype returned by Enphase. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>vpp_<wbr>next_<wbr>event_<wbr>subtype</code> |
| Next VPP Event Status | `Sensor` | Event status returned by Enphase. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>vpp_<wbr>next_<wbr>event_<wbr>status</code> |

A confirmed unenrolled response removes these entities. Ambiguous enrollment keeps existing registry entities unavailable and does not guess from eligible-program lists. Event data refreshes every five minutes, can retain the last successful cache for up to one hour after a transient failure, and is capped at 500 normalized records. Diagnostics expose only aggregate enrollment/event health and never include site, enrollment, program, event, Gateway, or request identifiers.

## Sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Current Power Consumption | `Sensor` | Non-negative site consumption power in watts, averaged from consecutive Enphase consumption-energy buckets (normally five minutes). Enabled by default since v4.2.2. | <code>sensor.<wbr>enphase_<wbr>cloud_<wbr>current_<wbr>power_<wbr>consumption</code> (name may vary) | <code>sampled_at_utc</code><br><code>last_window_seconds</code><br><code>method</code> |
| Current Production Power | `Sensor` | Current live site production power in watts from the cloud `get_latest_power` path. Keeps the last good sample and attributes across restart restore and temporary malformed payloads. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>current_<wbr>production_<wbr>power</code> | <code>sampled_at_utc</code><br><code>cached_at_utc</code><br><code>source</code><br><code>reported_units</code><br><code>reported_precision</code><br><code>using_stale</code> |
| Site Solar Production | `Sensor` | Cumulative solar production in `kWh` from lifetime-energy flow data. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>solar_<wbr>production</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Site Consumption | `Sensor` | Cumulative total site load or consumption in `kWh`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>consumption</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Site Grid Import | `Sensor` | Cumulative imported grid energy in `kWh`. Sparse direct import buckets can fall back to fuller component totals so the lifetime value does not remain stale when Enphase omits some direct samples. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>grid_<wbr>import</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Grid Power | `Sensor` | Optional signed live grid power in watts. Positive means import and negative means export. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>grid_<wbr>power</code> | <code>sampled_at_utc</code><br><code>last_flow_kwh</code><br><code>last_window_seconds</code><br><code>method</code><br><code>source_flows</code> |
| Site Grid Export | `Sensor` | Cumulative energy delivered to the grid in `kWh`, including solar-to-grid, battery-to-grid, and generator-to-grid channels when present. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>grid_<wbr>export</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Site Battery Charge | `Sensor` | Cumulative battery charge energy in `kWh`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>battery_<wbr>charge</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Site Battery Discharge | `Sensor` | Cumulative battery discharge energy in `kWh`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>battery_<wbr>discharge</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Battery Power | `Sensor` | Optional signed live battery power in watts. Positive means discharge and negative means charge. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>battery_<wbr>power</code> | <code>sampled_at_utc</code><br><code>last_flow_kwh</code><br><code>last_window_seconds</code><br><code>method</code><br><code>source_flows</code> |
| Site EVSE Charging | `Sensor` | Cumulative EV charging energy in `kWh` when the site-energy payload includes an EVSE lifetime channel. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>evse_<wbr>charging</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |
| Site Heat Pump Consumption | `Sensor` | Optional cumulative heat-pump consumption in `kWh`; may attach to the [Heat Pump Device](Heat-Pump) when heat-pump inventory exists. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>heat_<wbr>pump_<wbr>consumption</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code><br><code>heat_pump_power_w</code><br><code>daily_source</code> |
| Site Water Heater Consumption | `Sensor` | Optional cumulative water-heater consumption in `kWh` when a supported lifetime channel is available. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>site_<wbr>water_<wbr>heater_<wbr>consumption</code> | <code>sampled_at_utc</code><br><code>last_reset_at</code> |

## Diagnostic sensors

| Name | Type | Description | Entity | Attributes |
| --- | --- | --- | --- | --- |
| Cloud Reachable | `Binary sensor` | Reachability to Enphase cloud. `on` means recent successful updates are within threshold. | <code>binary_<wbr>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>cloud_<wbr>reachable</code> | - |
| Active System Events | `Problem binary sensor` | Installer-only System Dashboard monitoring. Turns on only for active standing alarms or explicitly high-impact events. Rows explicitly classified as informational are excluded, even if otherwise stateful. Created only after the installer endpoint succeeds. | <code>binary_<wbr>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>active_<wbr>system_<wbr>events</code> | <code>active_count</code><br><code>high_impact_count</code><br><code>standing_alarm_count</code><br><code>severity_counts</code><br><code>device_type_counts</code><br><code>active_events</code><br><code>last_success_utc</code><br><code>using_cached_data</code> |
| Last Successful Update | `Timestamp sensor` | Last successful cloud update time from the coordinator. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>last_<wbr>successful_<wbr>update</code> | <code>last_failure_utc</code><br><code>last_failure_status</code><br><code>code_description</code><br><code>backoff_ends_utc</code> |
| Cloud Latency | `Sensor` | End-to-end cloud polling latency in milliseconds. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>cloud_<wbr>latency</code> | - |
| Cloud Error Code | `Sensor` | Last active cloud or network error code, such as `none`, `dns_error`, `network_error`, or an HTTP status like `401`, `429`, or `500`. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>cloud_<wbr>error_<wbr>code</code> | - |
| Cloud Backoff Ends | `Timestamp sensor` | Backoff window end time, or `none` when no active backoff exists. | <code>sensor.<wbr>enphase_<wbr>site_<wbr>&lt;site_<wbr>id&gt;_<wbr>cloud_<wbr>backoff_<wbr>ends</code> | - |

![Active System Events details](images/active-system-events.png)

## Attributes

| Attribute(s) | Applies to | Description |
| --- | --- | --- |
| `sampled_at_utc`, `last_reset_at` | Site lifetime energy sensors | Source sample time and reset boundary used for long-term statistics. |
| `sampled_at_utc`, `cached_at_utc`, `source`, `reported_units`, `reported_precision`, `using_stale` | Current Production Power | Live-power sample metadata, unit normalization, and cache state. |
| `sampled_at_utc`, `last_window_seconds`, `method` | Current Power Consumption | Source timestamp, averaging window, and bucket calculation/reseeding method; excluded from Recorder history. |
| `last_flow_kwh`, `last_window_seconds`, `method`, `source_flows` | Grid Power, Battery Power | Calculation context for derived live power from lifetime-energy deltas. |
| `last_failure_utc`, `last_failure_status`, `code_description`, `backoff_ends_utc` | Last Successful Update | Sanitized cloud failure and retry context retained for troubleshooting. |
| `active_count`, `high_impact_count`, `standing_alarm_count`, `severity_counts`, `device_type_counts`, `active_events` | Active System Events | Bounded, identifier-free active alarm/event summary. `active_events` is excluded from Recorder history. |

## Notes

### Cloud resilience

- Historical site-energy totals can restore cached values during a cloud outage. Instantaneous site measurements have a 15-minute grace period after core polling fails; battery and heat-pump measurements expire after 30 minutes without a successful family update. Current-power and VPP data have separate freshness policies.
- `Current Production Power` keeps the last good value and metadata within its cache freshness policy when `get_latest_power` returns a malformed payload. v4.3.0 restores its native power value correctly when a user has selected a different display unit.
- When cloud or site-energy endpoints are unavailable, polling backs off and unaffected entities keep working. Optional-service Repairs are raised only when enabled under **Options -> Notifications**. See [Degraded Enphase subservices](Troubleshooting-and-Support#degraded-enphase-subservices).
- Startup prioritizes cloud power acquisition and publishes each completed warmup stage without waiting for all optional endpoints. Current-power and site-energy reads run in parallel under a bounded startup deadline.

### Current Power Consumption

The registry unique ID is `enphase_ev_site_<site_id>_site_consumption_power`; the entity ID follows Home Assistant naming and can be customized.

This sensor measures consumption independently of **Current Production Power**, which measures solar generation. It uses source timestamps and consumption-energy deltas instead of adding independently updated production, grid, and battery power values. It is an average, so it will not follow immediate load changes like a local meter.

It needs consecutive comparable samples before publishing power. Day/bucket resets, changed intervals, invalid data, or a gap longer than three source intervals reseed the baseline. Values never go negative, and a sample expires after three source intervals (normally 15 minutes). A restored baseline must be validated against current cloud data before the sensor becomes available.

<a href="images/current-power-consumption-details.png" target="_blank" rel="noopener"><img src="images/current-power-consumption-details.png" alt="Current Power Consumption details showing the current reading and recent consumption history" width="420"></a>

### Energy sensors

- Lifetime-energy flow sensors expose `sampled_at_utc` and `last_reset_at` when those values are available from the current payload or restored state.
- Since v4.2.3, a zero-only consumption response cannot reset an established **Site Consumption** lifetime total or start a false statistics cycle.
- `Site Grid Import` prefers direct lifetime-energy channels when they are complete enough, and can fall back to richer component totals when the direct channel is sparse.
- `Site Grid Export` combines solar, battery, and generator export. On first upgrade from the former solar-only composition, a persisted offset preserves total-increasing Energy Dashboard statistics; that offset clears when Enphase reports a real source reset.
- `Current Grid Power` replaced the old split `grid_import_power` and `grid_export_power` entities. Import is positive and export is negative.
- Derived grid and battery power sensors stay unavailable until the first real lifetime-energy interval arrives after startup or restore.
- Device lifetime channels (`evse`, `heatpump`, `water_heater`) can be backfilled from the HEMS lifetime endpoint when missing from the primary lifetime-energy payload.
- Derived power rejects implausible startup spikes until a newer comparable sample confirms them and reseeds its baseline when the lifetime-flow source changes.

### Device placement

- Optional lifetime entities are skipped when unsupported, and stale optional entities are pruned on refresh.
- Heat-pump lifetime consumption attaches to the **Heat Pump** device when heat-pump inventory exists.
- Site tariff sensors and editable tariff-rate numbers normally attach to the **IQ Gateway** device. On site-only entries without a gateway type device, the same tariff entities can attach here instead; see [IQ Gateway Device](IQ-Gateway#tariff-entities).

### Diagnostics

- **Cloud Reachable** now appears under Diagnostic rather than Sensors; its entity identity and behavior did not change.
- Downloaded diagnostics include setup, entity-forwarding, power-ready, and warmup milestones plus rolling successful, failed, and cancelled refresh timing. Request queue, network, and parsing totals appear when available.
- Downloaded diagnostics retain a bounded, redacted `endpoint_failure_history`, including recovered failures and retry timing. Repeated diagnostic details and timestamps remain available as live attributes but are excluded from Recorder where they duplicate telemetry.
- Attribute details are summarized in the entity table and expanded in [Attributes](#attributes).

### System events and Repairs

- System Event History uses the homeowner feed and is independent of installer-only active-event monitoring and Repair creation.
- Active System Events is read-only and requires installer access. Owner-only accounts do not receive an unavailable entity.
- Rows explicitly labelled `Info` or `Informational` in their event metadata are excluded from Active System Events. Standing alarms and active high-impact events continue to drive its Problem state.
- Optional System Event Repairs are default off under **Options -> Notifications**. When enabled, only authoritative standing alarms create Repairs; matching explicitly resolved events clear them.
- Event reads are paginated, and diagnostics expose when a bounded result was truncated. Missing prior-day Repairs use a persisted six-hour grace period before expiry.

### VPP/ELRP monitoring

- VPP event monitoring is independent of System Event History and Active System Events; it does not create Repairs or provide battery control.
- Only the authoritative enrolled program is used. A valid empty enrollment means the site is unenrolled; a valid empty event list means it is enrolled with no events.
- Turning the feature off clears its runtime cache, removes its entities, and stops VPP endpoint traffic.

## Related pages

- [Using the Integration](Using-the-Integration)
- [Troubleshooting and Support](Troubleshooting-and-Support)
- [Service Status History](Service-Status-History)
