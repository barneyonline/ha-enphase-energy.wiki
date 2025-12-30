# Troubleshooting

- 401 Unauthorized: Open the integration options and choose Start reauthentication to refresh credentials.
- No entities: Check that your serial is present in the `/status` response (`evChargerData`), and matches the configured serial.
- Rate limiting: Increase `scan_interval` to 30s or more.
- wrong_account: The reconfigure flow stays tied to the site that was originally configured. Remove and re-add the integration if you need to link a different site/account.
