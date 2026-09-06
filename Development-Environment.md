<img src="images/banners/development-environment.svg" alt="Development Environment banner" width="100%">

Use the repository's pinned Docker environments for reproducible development and validation. As of v4.3.0, the minimum supported Home Assistant version is **2026.8.0**, with Python **3.14**. The current stable development lane pins Home Assistant **2026.9.0**; `ha-minimum` tests the exact minimum version. The old separate August compatibility lane and pre-August fallbacks have been retired.

## Start the development environment

Run these commands from the integration repository, which contains `devtools/docker/`:

```bash
docker compose -f devtools/docker/docker-compose.yml build ha-dev
docker compose -f devtools/docker/docker-compose.yml up -d ha-dev
```

Reuse the running container with `exec` for subsequent checks. Rebuild after requirements change. Home Assistant, its matching test plugin, and Linux/Python 3.14 transitive dependencies are pinned together in the requirements and constraints files under `devtools/docker/`.

## Validate changes

```bash
docker compose -f devtools/docker/docker-compose.yml exec ha-dev ruff check .
docker compose -f devtools/docker/docker-compose.yml exec ha-dev black custom_components/enphase_ev tests/components/enphase_ev
docker compose -f devtools/docker/docker-compose.yml exec ha-dev python scripts/validate_quality_scale.py
docker compose -f devtools/docker/docker-compose.yml exec ha-dev mypy --strict --ignore-missing-imports --follow-imports=skip custom_components/enphase_ev
docker compose -f devtools/docker/docker-compose.yml exec ha-dev pre-commit run --all-files
docker compose -f devtools/docker/docker-compose.yml exec ha-dev pytest -q tests/components/enphase_ev
```

The pre-commit configuration also runs full-package strict mypy. CI scopes pull-request hooks to changed files unless shared Ruff/pre-commit configuration changes. Maintenance-script tests can run separately with `pytest -q tests/scripts` inside `ha-dev`.

### Coverage

Collect coverage once in place of the plain integration pytest run, then reuse the data. The changed-module gate requires 100% **statement** coverage; branch data is also collected for review. Replace the example `--include` paths with the modules you changed.

```bash
docker compose -f devtools/docker/docker-compose.yml exec -e COVERAGE_FILE=/tmp/enphase_ev.coverage ha-dev python -m coverage run --branch --source=custom_components.enphase_ev -m pytest -q tests/components/enphase_ev
docker compose -f devtools/docker/docker-compose.yml exec -e COVERAGE_FILE=/tmp/enphase_ev.coverage ha-dev python -m coverage report -m --fail-under=95
docker compose -f devtools/docker/docker-compose.yml exec -e COVERAGE_FILE=/tmp/enphase_ev.coverage ha-dev python -m coverage json -o /tmp/enphase_ev.coverage.json
docker compose -f devtools/docker/docker-compose.yml exec ha-dev python scripts/check_statement_coverage.py --report /tmp/enphase_ev.coverage.json --include="custom_components/enphase_ev/api.py,custom_components/enphase_ev/coordinator.py"
```

### Minimum-version compatibility

```bash
docker compose -f devtools/docker/docker-compose.yml build ha-minimum
docker compose -f devtools/docker/docker-compose.yml run --rm ha-minimum bash -lc "python -m pip check && pytest -q tests/components/enphase_ev/test_manifest.py tests/components/enphase_ev/test_device_registry_compat.py tests/components/enphase_ev/test_entry_lifecycle.py tests/components/enphase_ev/test_integration_lifecycle.py tests/components/enphase_ev/test_reload_snapshot.py tests/components/enphase_ev/test_services.py"
```

The minimum lane pairs Home Assistant `2026.8.0` with `pytest-homeassistant-custom-component==0.13.354`. See [CONTRIBUTING.md](https://github.com/barneyonline/ha-enphase-energy/blob/v4.3.0/CONTRIBUTING.md) for the complete compatibility command, additional validation gates, and current dependency maintenance procedure.

## Manual Home Assistant UI

```bash
mkdir -p .ha-config
docker compose -f devtools/docker/docker-compose.yml up -d ha-runtime
```

`ha-runtime` mounts `.ha-config/` at `/config` and the checkout's integration under `custom_components/enphase_ev`. It inherits `TZ` from your shell, defaulting to UTC. Use it for manual UI verification; run linting and tests in `ha-dev`.

## Dependency maintenance

Upgrade each Home Assistant version and matching test plugin together with its constraints. Routine Python Dependabot version PRs are disabled for these pinned stacks, and standalone updates to `cryptography`, `PyJWT`, `aiohttp`, and `Pillow` are ignored because Home Assistant requires exact versions. Review alerts and resolve applicable advisories through compatible Home Assistant stack upgrades. GitHub Actions updates and other Python security updates remain enabled.

## Related pages

- [Architecture](Architecture)
- [Technical API Reference](Technical-API-Reference)
- [Contributor guide](https://github.com/barneyonline/ha-enphase-energy/blob/main/CONTRIBUTING.md)
