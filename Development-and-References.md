# Development and References

## Development

The repository includes a ready-to-use Docker setup under devtools/docker/ for reproducible testing.
Current development and CI target Home Assistant `2026.3.0` or newer and Python `3.14`.

```bash
# Build the dev image
docker compose -f devtools/docker/docker-compose.yml build ha-dev

# Run the full test suite
docker compose -f devtools/docker/docker-compose.yml run --rm ha-dev bash -lc "pytest tests/components/enphase_ev"

# Run pre-commit hooks
docker compose -f devtools/docker/docker-compose.yml run --rm ha-dev bash -lc "pre-commit run --all-files"
```

## Documentation references

- Canonical API spec: <https://github.com/barneyonline/ha-enphase-energy/blob/main/docs/api/api_spec.md>
- Screenshot assets for the README: <https://github.com/barneyonline/ha-enphase-energy/tree/main/docs/images>
- Technical reference hub: [Technical Reference](Technical-Reference)
- Stable cloud endpoint reference: [Technical API Reference](Technical-API-Reference)
- Exploratory local-access notes: [Technical Research Notes](Technical-Research-Notes)
