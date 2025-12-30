# System Health and Diagnostics

## System Health

Settings -> System -> Repairs -> System Health:

- Site ID: your configured site identifier
- Can reach server: live reachability to Enlighten cloud
- Last successful update: timestamp of most recent poll
- Cloud latency: round-trip time for the last status request

## Diagnostics

Downloaded JSON excludes sensitive headers (`e-auth-token`, `Cookie`) and other secrets.
