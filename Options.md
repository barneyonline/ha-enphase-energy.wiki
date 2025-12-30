# Options

- Polling intervals: Configure slow (idle) and fast (charging) intervals. The integration auto-switches and also uses a short fast window plus a brief live-stream burst after Start/Stop to reflect changes faster.
- API timeout: Default 15 seconds (Options -> API timeout).
- Nominal voltage: Default 240 V; used to estimate power from amps when the API omits power.
- Fast while streaming: On by default; prefers faster polling while an explicit cloud live stream is active.
- Site-only mode: Skip charger polling when your site has no chargers; keeps the site device and lifetime energy sensors active.
- Scheduler support: Toggle **Enable Scheduler Support** to sync Enphase schedules into Home Assistant ([Scheduler Support](Scheduler-Support)).
