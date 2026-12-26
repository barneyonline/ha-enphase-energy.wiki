<img src="images/banners/energy-manager/technical-research-notes.png" alt="Technical research notes" width="100%">

Use this page for exploratory findings and open questions that are not part of the stable API reference.

For measurement sources and validation evidence, see the v5.8.0 research notes on [Live Power and Live Status diagnostics](https://github.com/barneyonline/ha-energy-manager-for-enphase/blob/v5.8.0/docs/api/live_status_trial.md) and [directional battery power](https://github.com/barneyonline/ha-energy-manager-for-enphase/blob/v5.8.0/docs/api/directional_battery_power.md).

For stable cloud endpoint behavior, see [Technical API Reference](Technical-API-Reference).

## Contents

- [OCPP message responses](#ocpp-message-responses)
- [Local endpoints](#local-endpoints)
- [Base](#base)
- [Primary EV paths](#primary-ev-paths)
- [Managed load and scheduler](#managed-load-and-scheduler)
- [/ivp/peb namespace observations](#ivppeb-namespace-observations)
- [Discovery checklist](#discovery-checklist)
- [Observed network footprint](#observed-network-footprint)
- [Open questions](#open-questions)
- [Additional namespaces](#additional-namespaces)
- [Local investigation notes](#local-investigation-notes)
- [Embedded Zigbee module](#embedded-zigbee-module)
- [OCPP support](#ocpp-support)
- [Bluetooth control](#bluetooth-control)
- [Next steps](#next-steps)
- [Future local path](#future-local-path)
- [Related pages](#related-pages)

## OCPP message responses

Last verified: February 28, 2026.

Observed `enphase_ev.trigger_message` outcomes:

- `Heartbeat`: success
- `BootNotification`: success
- `StatusNotification`: success
- `FirmwareStatusNotification`: success
- `MeterValues`: success
- `LogStatusNotification`: fail
- `TransactionEvent`: fail
- `DisplayMessages`: fail

Sample successful response shape:

```yaml
results:
  - device_id: <deviceID>
    serial: "<serial>"
    site_id: "<siteID>"
    response:
      meta:
        serverTimeStamp: 1759038020185
      data:
        status: accepted
      error: {}
```

## Local endpoints

Last verified: February 28, 2026.

The endpoints below were observed on IQ Gateway firmware 7.6.175 while inspecting EV and managed-load services. They currently require installer-level permissions; owner sessions return `401 Unauthorized`.

## Base

- Local gateway origin (HTTPS): `https://envoy.local` or `https://<gateway_ip>`
- Certificates are self-signed. Clients must trust the gateway certificate or disable verification during discovery.
- Authentication uses Enlighten session cookies with installer role. Owner cookies fail.

## Primary EV paths

| Method | Path | Purpose | Notes |
| --- | --- | --- | --- |
| `GET` | `/ivp/pdm/charger/<sn>/status` | Assumed: mirrors cloud `status` API (plugged, charging, session stats). | `401` for owner tokens; expected JSON with installer token. |
| `GET` | `/ivp/pdm/charger/<sn>/summary` | Assumed: charger metadata (model, firmware, voltage), similar to cloud summary v2. | Observed in mobile app logs with installer credentials. |
| `POST` | `/ivp/pdm/charger/<sn>/start_charging` | Assumed: starts charging or sets amps with cloud-like payload. | Requires installer role; expected `status: accepted` on success. |
| `POST` | `/ivp/pdm/charger/<sn>/stop_charging` | Assumed: stops active charging session. | Same semantics as cloud stop endpoint. |
| `POST` | `/ivp/pdm/charger/<sn>/trigger_message` | Assumed: triggers OCPP messages like cloud API. | Mirrors cloud implementation. |

## Managed load and scheduler

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/ivp/peb/charger/<sn>/schedule` | Returns scheduler preferences (manual/green/scheduled). |
| `PUT` | `/ivp/peb/charger/<sn>/schedule` | Assumed: updates schedule or charge mode with cloud-like payload. |

## /ivp/peb namespace observations

- Local endpoints under `/ivp/peb/ev_charger`, `/ivp/peb/ev_chargers`, `/ivp/peb/evse`, `/ivp/peb/energy_router`, and `/ivp/peb/managed_loads` return `401 Unauthorized` for owner credentials.
- Example paths include `/ivp/peb/ev_charger/<sn>/status`, `/metrics`, `/power`, `/sessions`, `/start_live_stream`, `/stop_live_stream`, `/summary`.
- The presence of these endpoints (not `404`) suggests the charger exposes full EVSE surfaces locally, but access is role-gated.

## Discovery checklist

1. Query `/ivp/pdm/chargers` to enumerate chargers (requires elevated auth).
2. For each serial, probe `/ivp/pdm/charger/<sn>/status` to confirm role access.

Current integration behavior: local endpoints are not used today.

## Observed network footprint

Last verified: February 28, 2026.

### mDNS advertisement details

- Hostname: `iq-evse-<serial>.local`
- Service type: `_workstation._tcp.local` on discard port `9`
- SRV record resolves to charger LAN IP (example observed: `192.168.1.189`) with no user-facing HTTP service
- SSH (`22`) is reachable but secured
- No HTTP/HTTPS service was detected during port scans

### Mobile app connectivity notes

- Enphase mobile app has been observed controlling the charger on LAN even without a gateway.
- Likely transport is a private encrypted channel (possibly mutual-auth TCP/TLS or UDP on non-standard ports).
- These unpublished endpoints were not visible during standard port scans and need deeper capture/analysis.

## Open questions

- Are installer vs owner differences strictly role/cookie scope, or separate token classes?
- Does TLS client authentication gate some local EV endpoints?
- Can owner-scope local access tokens be obtained via Enlighten OAuth-like flows?

These endpoints remain informational until Enphase grants owner-level access.

## Additional namespaces

Last verified: February 28, 2026.

- `/ivp/ensemble/*`: returns empty arrays (for example `{"serial_nums":[]}`); inventory not exposed for owner accounts.
- `/ivp/ocpp/*`: endpoints exist but respond `{"error":"404 - Not Found"}` for owner tokens, likely role-gated.
- `/ivp/pdm/*`: charger namespace exists; `GET` returns `401`, `OPTIONS` responds `204`, indicating reachable but privileged endpoints.

## Local investigation notes

Last verified: February 28, 2026.

## Embedded Zigbee module

- Hardware inspection showed a Digi XBee3 Zigbee module inside the charger control board.
- XBee3 highlights (per datasheet):
  - IEEE 802.15.4 / Zigbee 3.0 radio (2.4 GHz)
  - UART interface to host MCU
  - Programmable Micropython support
  - OTA firmware update capability
- Behavior observed: module advertises/listens immediately after AC power-up or reboot.
- Action item: sniff local Zigbee traffic during boot to confirm frame structure and potential control endpoints.

## OCPP support

- Enphase documentation and mobile app logs indicate charger support for OCPP 2.0.1.
- Current integration triggers OCPP messages via cloud APIs.
- Local initiation may be possible if direct LAN or serial connectivity is exposed.
- TODO: enumerate supported OCPP operations and evaluate whether a local WebSocket or serial bridge exists.

## Bluetooth control

- When the EV charger is disconnected from internet, the Enphase app exposes basic local Bluetooth controls.
- Observed controls appear limited to Start/Stop commands.
- TODO: verify whether BLE control can be re-established while charger remains internet-connected and enumerate extra exposed functions.

## Next steps

1. Capture Zigbee traffic during charger boot to identify command topics.
2. Investigate whether the gateway proxies OCPP over LAN (for example WebSocket) or only via cloud relay.
3. Catalogue accepted OCPP request/response message set.
4. Attempt BLE packet capture.

## Future local path

Last verified: February 28, 2026.

Local-only EV endpoint access is role-gated on IQ Gateway firmware 7.6.175. Charger surfaces under `/ivp/pdm/*` and `/ivp/peb/*` are currently installer-scope only, so this integration continues to use cloud APIs.

When Enphase exposes owner-scope local EV endpoints, the integration can add a local client and prefer local control automatically.

## Related pages

- [Technical API Reference](Technical-API-Reference)
- [Architecture](Architecture)
