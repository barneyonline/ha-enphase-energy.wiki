<img src="images/banners/enphase-style/glossary.png" alt="Glossary banner" width="100%">

Use this page to decode Home Assistant, Enphase, API, and integration terms used across the wiki and codebase.

This glossary explains project and Enphase terms used in code, diagnostics, issues, and tests.

## Contents

- [Home Assistant Terms](#home-assistant-terms)
- [Enphase Product Terms](#enphase-product-terms)
- [API And Data Terms](#api-and-data-terms)
- [Integration Terms](#integration-terms)
- [Related pages](#related-pages)
- [v5 control and array terms](#v5-control-and-array-terms)

## Home Assistant Terms

**Config entry**
The Home Assistant record created when a user adds the integration. It stores setup data, options, and runtime objects while loaded.

**Coordinator**
The `EnphaseCoordinator` instance for one config entry. It owns refreshes, normalized state, endpoint health, runtime managers, and diagnostic state.

**Entity**
A Home Assistant object exposed by the integration, such as a sensor, switch, button, select, number, time, calendar, binary sensor, or update entity.

**Entity registry**
Home Assistant's persistent registry for entity IDs, unique IDs, disabled state, and user customizations.

**Device registry**
Home Assistant's persistent registry for physical or logical devices. This integration creates type devices, charger devices, and site-related device groupings.

**Reauth**
Home Assistant's flow for asking the user to authenticate again when stored credentials or tokens stop working.

**Repair issue**
A Home Assistant issue registry entry shown to users when the integration detects actionable problems such as auth blocks, optional service outages, or persistent cloud failures.

**Runtime data**
Objects attached to a loaded config entry. This integration stores the coordinator and editor managers there so platforms can share one runtime state.

## Enphase Product Terms

**Enlighten**
The Enphase cloud application used by the integration for authentication, site discovery, telemetry, and controls.

**Site**
An Enphase system associated with an account. The site ID is the primary integration identity and should be treated as sensitive in diagnostics and logs.

**IQ Gateway / Envoy**
The gateway device that reports site telemetry and bridges many Enphase system components to Enlighten.

**System Controller / Enpower**
The Enphase controller used for backup and grid-control capabilities on supported battery sites. Some older payloads expose it as `enpower`.

**IQ Battery / Encharge**
The current Enphase battery family. Code often uses the legacy product key `encharge` because that is how many cloud payloads identify battery devices.

**AC Battery**
An older Enphase battery family that is no longer supported by this integration from v5. IQ Battery support is separate.

**IQ EV Charger / EVSE**
The Enphase EV charger family. EVSE means electric vehicle supply equipment and is the common API term for charger devices.

**Microinverter**
An Enphase inverter attached to solar panels. The integration exposes inventory, connectivity, and lifetime production data when available.

**Grid profile**
A country/region-specific Gateway compliance and operating profile managed through Enphase Activation. Owner accounts may be able to read the current Settings label; browsing and applying profiles remains installer-only and safety-sensitive.

**PowerMatch**
An Enphase IQ Battery optimization control exposed only when BatteryConfig reports the feature as visible, unlocked, and writable for the site/account.

**VPP / ELRP**
Virtual Power Plant / Emergency Load Reduction Program. The integration can optionally expose read-only enrolled-program events as a calendar and next-event sensors; it does not enroll a site or control event participation.

**HEMS**
Home Energy Management System. In this integration, HEMS endpoints provide extra inventory and energy channels such as heat-pump runtime and consumption data.

**Heat pump**
A HEMS-supported load type. Heat-pump entities may come from dedicated HEMS inventory and runtime endpoints rather than generic site inventory alone.

**Dry contact**
Relay-style auxiliary contacts exposed by some Enphase systems. These are treated as concrete child devices rather than aggregate inventory type devices.

## API And Data Terms

**BatteryConfig**
The Enphase battery profile web application and its backing API. It controls battery profile, reserve, schedule, Storm Guard, and grid-related settings on supported sites.

**Scheduler**
The Enphase EVSE schedule service. It controls charger schedule slots and charge-mode behavior.

**Auth settings**
EVSE configuration data that controls charger authentication features such as app authorization and RFID support.

**Bearer token**
A JWT-like token sent in an `Authorization: Bearer ...` header. Some Enphase endpoints derive this from cookies, while others use the stored access token.

**e-auth token**
An Enlighten auth token header or value used by several Enphase cloud endpoints.

**Cookie auth**
Requests authenticated with the browser session cookie captured during login. Some BatteryConfig paths require cookie and XSRF values that match the original browser session.

**XSRF token**
A cross-site request forgery token required by BatteryConfig writes. It may be delivered through headers, cookies, or an existing stored cookie depending on site and endpoint.

**Login wall**
An HTML login page returned by Enlighten where JSON was expected. The integration treats this as an auth failure instead of a normal payload parse error.

**Optional endpoint**
An Enphase endpoint family that enhances the integration but should not break the whole config entry when unavailable. Examples include scheduler details, HEMS runtime payloads, system-dashboard details, and some diagnostics-only payloads.

**Activation**
The Enphase cloud service used for commissioning metadata and Grid Profile Control. The integration can read the current Settings-page profile label for owner accounts, while catalog browsing and apply operations require installer-level Activation access.

**Standing alarm**
An authoritative active alarm returned by the installer System Dashboard. Standing alarms can drive the Active System Events entity and optional System Event Repairs; ordinary historical event rows do not automatically indicate a problem.

**Endpoint family**
A group of related cloud calls tracked together for cache, stale data, diagnostics, and backoff decisions.

**Payload shape**
The structure of a JSON or HTML response, such as wrapper keys, field names, nested lists, and status fields. Shape summaries are used for diagnostics without logging raw identifiers.

**Stale data**
Previously fetched data reused after an optional endpoint fails. Stale data is used only where it is safer than removing entities or hiding recent context during a cloud blip.

**Backoff**
A delay before retrying a failing endpoint family. Backoff protects Enphase services and prevents repeated user-facing failures during outages or rate limiting.

## Integration Terms

**[Live Power](Live-Power)**

A gateway switch that streams instantaneous site readings for up to 15 minutes.

**MQTT readings**

Optional snapshots delivered through Enphase’s messaging service at the active polling interval between live sessions.

**Directional battery energy**

Lifetime kWh attributed to each of four [battery flows](Energy-Dashboard), from grid or solar into the battery and from battery to home or grid.

**Directional battery power**

Estimated watts for those four paths, calculated from changes in verified cloud energy reports.

**Rolling power average**

An optional calculation using up to 15 minutes of energy changes and elapsed time to smooth cloud watts. Instantaneous MQTT samples are unaffected.

**Type key**
A canonical inventory category such as `envoy`, `encharge`, `iqevse`, `heatpump`, `microinverter`, or `dry_contact`.

**Type bucket**
The normalized inventory group for one type key. It contains count, label, member devices, and selected metadata.

**Inventory view**
The `InventoryView` helper used by entity platforms to decide whether a device type should be created or available.

**Runtime manager**
A class that owns one endpoint family or feature area, such as battery runtime, EVSE runtime, inventory runtime, heat-pump runtime, or auth-refresh runtime.

**Optimistic cache**
A short-lived local value used after a successful write when Enphase read endpoints lag behind write acknowledgements.

**Selected type keys**
The device categories the user enabled during onboarding or reconfigure. They gate which entity groups are created.

**Site-only mode**
A configuration where no EV charger serials are selected, but site-level telemetry and selected device-category entities can still be used.

**Schedule slot**
An EVSE scheduler record with an ID, start/end time, days, charge limit, enabled flag, and scheduler-owned metadata.

**Battery schedule family**
One BatteryConfig schedule group: `cfg` for charge from grid, `dtg` for discharge to grid, or `rbd` for restricted battery discharge.

**Storm Guard**
An Enphase battery feature that changes behavior for storm preparation. The integration exposes controls only when the site reports support.

**Grid control**
Battery settings that control charge from grid, discharge to grid, and related schedule behavior.

**Grid Mode controls**
The safety-sensitive guided workflow under **Configure -> Advanced -> Grid Mode**, plus admin-only advanced actions for OTP request and mode submission. Eligibility is checked on demand rather than exposed through persistent control entities. These controls are distinct from the read-only Grid Mode sensor that observes the physical result.

**Diagnostics-safe**
Data that has been redacted enough to share in GitHub issues or support discussions without exposing credentials, account identifiers, site IDs, serials, network details, or opaque private links.

## Related pages

- [Architecture](Architecture)
- [Technical API Reference](Technical-API-Reference)

## v5 control and array terms

**Export Limit / PEL**
Installer-managed power export limiting on a supported current gateway. Zero export uses 0 W; disabling removes the configured limit. Grid-profile PEL metadata is separate from the site’s confirmed Export Limit setting.

**Slew rate**
The rate of change of the power limit in watts per second. Export Limit accepts a positive rate with up to two decimal places and preserves current gateway settings when the installer form returns a zero default.

**Update Status**
Diagnostic request progress for controls on the owning device. Pending/unconfirmed requests are separate from confirmed device state.

**Array capacity**
Static nameplate ratings: Total Array Size is DC panel capacity in kW; Total Inverter Capacity is AC apparent-power capacity in kVA. Per-array production energy and current power are separate measurements.

**Descriptive Activity**
Optional localized messages accompanying ordinary Activity state changes. Disabled by default and independent of Repair notification settings.
