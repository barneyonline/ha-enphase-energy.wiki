<img src="images/banners/energy-manager/live-power.png" alt="Live power" width="100%">

Use **Live Power** on the [IQ Gateway](IQ-Gateway) to watch power flows for up to 15 minutes. The same sensors can also take periodic MQTT readings between sessions. Both work through Enphase.

## Start a session

1. Open **Settings → Devices & services → Energy Manager for Enphase → IQ Gateway**.
2. Check that **Production Power** is enabled. On a battery-free site, also enable **Consumption Power** and **Grid Power** where metered. Battery sites need all three plus **Battery Power** and **Battery Overall Charge**.
3. Turn on **Live Power**. Turn it off to stop early. The switch turns itself off when the session expires or the stream is lost.

## Add the dashboard card

1. Open **Settings → Dashboards → Menu → Resources**. Check for an existing Enphase Live Power resource first.
2. Add `/enphase_energy/live-power-card.js` as a **JavaScript module**. Reload the dashboard.
3. Edit the dashboard, select **Add card → Enphase Live Power**, choose the site's **Live Power** switch and save.

<img src="images/live-power-v58.jpg" width="364" alt="Enphase Live Power card showing MQTT readings, simultaneous grid and solar flows, battery charge, profile and charger status">

The card shows the current source even when the session is stopped. In this example, solar and grid power are both flowing into the site while the battery charges. The arrows show active paths. The meters report totals, so you cannot tell exactly how much each source contributes to each destination.

Use **Start** or **Stop** to control the stream. **Profile** can change the site's System Profile even when streaming is off. The card shows the requested profile while waiting for confirmation and blocks further selections. If only the profile sensor is available, the display is read-only.

PowerMatch, active battery microinverter counts and vehicle connection states appear when available. Charger watts can have a different timestamp from site readings.

## Choose how readings update

| Card source | When it applies | What the values mean |
| --- | --- | --- |
| Live | During a session | One complete frame updates the available site readings together. |
| MQTT readings | Between sessions, with **Configure → Polling → Enable MQTT Readings** on | An instantaneous sample at the active fast or slow interval. Off by default. |
| Polling | Without a fresh stream or sample | [Cloud power estimates](Enphase-Cloud) over reporting intervals. Optional 15-minute averaging applies here. |

The display source leaves cumulative [Energy dashboard](Energy-Dashboard) totals and control inputs unchanged. A usable relay reading can update Grid Mode. Grid changes still require their own confirmation.

## If readings stop

- **Switch unavailable** — Check gateway discovery and the required sensors above. A session needs a complete first frame within 25 seconds.
- **Card returns to polling** — A scheduled snapshot lasts at most two polling intervals. After a rate limit, wait for Enphase's retry delay or two minutes if none was supplied. Site readings can continue while charger requests pause.
- **Card missing or outdated** — Check the resource path and module type. If the browser retained an older bundle, update the existing URL to `/enphase_energy/live-power-card.js?v=5.8.0` and reload. Avoid duplicate resources.
- **Need a diagnostic sample?** An administrator can run **Live Status Trial** in **capture** mode from Developer Tools → Actions. See [action details](Using-the-Integration#entities-and-services).
