# Privacy and Rate Limits

- Credentials are stored in Home Assistant config entries and redacted from diagnostics.
- The integration polls `/status` every 30 seconds by default (configurable).
- Uses the Enlighten login flow to obtain session headers and refreshes them automatically when the password is stored.
