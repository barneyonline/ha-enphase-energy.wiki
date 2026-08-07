<img src="images/banners/development-environment.svg" alt="Development Environment banner" width="100%">

Use this page to set up and run the repository development and validation environment.

The repository includes a ready-to-use Docker setup under devtools/docker/ for reproducible testing.
The minimum supported release is Home Assistant `2026.6.0` with Python `3.14`. On Home Assistant 2026.7 and newer the integration uses the typed percentage unit; it retains the compatible string unit on 2026.6. CI also includes a Home Assistant `2026.8` compatibility lane for per-config-entry device-registry behavior.

```bash
# Build the dev image
docker compose -f devtools/docker/docker-compose.yml build ha-dev

# Run the full test suite
docker compose -f devtools/docker/docker-compose.yml run --rm ha-dev bash -lc "pytest tests/components/enphase_ev"

# Run strict type checking across the full integration package
docker compose -f devtools/docker/docker-compose.yml run --rm ha-dev bash -lc "mypy --strict --ignore-missing-imports --follow-imports=skip custom_components/enphase_ev"

# Run pre-commit hooks
docker compose -f devtools/docker/docker-compose.yml run --rm ha-dev bash -lc "pre-commit run --all-files"
```

The repository pre-commit configuration also runs this full-package strict mypy check, so local validation and CI use the same scope.

## Related pages

- [Architecture](Architecture)
- [Technical API Reference](Technical-API-Reference)
