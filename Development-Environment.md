<img src="images/banners/enphase-style/development-environment.png" alt="Development Environment banner" width="100%">

Use the repository's pinned Docker environment for reproducible development and validation. The minimum supported Home Assistant version is **2026.10.0**, with Python **3.14**. The `ha-dev` lane pairs that version with `pytest-homeassistant-custom-component==0.13.371` and runs the full integration suite. The separate `ha-minimum` environment and obsolete compatibility paths have been removed.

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

### Supported-version validation

The full integration suite covers the supported minimum Home Assistant version in Docker and CI. HACS validation copies pinned validator source into an immutable Home Assistant **2026.10.0** image; hassfest uses a pinned **2026.10.2** image and verifies its version before validation.

The quality-scale validator checks bundled `brand/` PNG images. Its legacy `--validate-remote-brands` flag remains accepted and performs the same local checks without requesting retired brands CDN assets.

See [CONTRIBUTING.md](https://github.com/barneyonline/ha-enphase-energy/blob/main/CONTRIBUTING.md) for the complete validation commands and dependency maintenance procedure.

## Manual Home Assistant UI

```bash
mkdir -p .ha-config
docker compose -f devtools/docker/docker-compose.yml up -d ha-runtime
```

`ha-runtime` mounts `.ha-config/` at `/config` and the checkout's integration under `custom_components/enphase_ev`. It inherits `TZ` from your shell, defaulting to UTC. Use it for manual UI verification; run linting and tests in `ha-dev`.

## Dependency maintenance

Upgrade each Home Assistant version and matching test plugin together with its constraints. Routine Python Dependabot version PRs are disabled for these pinned stacks, and standalone updates to `cryptography`, `PyJWT`, `aiohttp`, and `Pillow` are ignored because Home Assistant requires exact versions. Review alerts and resolve applicable advisories through compatible Home Assistant stack upgrades. GitHub Actions updates and other Python security updates remain enabled.

Dependencies whose allowed ranges include patched versions can be updated independently after rebuilding and validating the environment. The 25 October update pins `certifi==2026.10.19`, `filelock==4.2.1`, and `virtualenv==21.14.9`, and aligns Black at `26.10.1` across requirements, constraints, and pre-commit. Home Assistant 2026.10.0 still requires `uv==0.12.23` and `Pillow==12.3.0`; their documented advisories await a compatible Home Assistant upgrade. CI uses `astral-sh/setup-uv` v10.3.0.

## Firmware catalog maintenance

The public firmware catalog is generated by `scripts/firmware_catalog.py` and the [firmware catalog workflow](https://github.com/barneyonline/ha-enphase-energy/blob/47e90e4492c3ba75ecb1145280b01a0e76506df3/.github/workflows/firmware-catalog.yml). It supplies advisory release/version metadata; firmware installation remains controlled by Enphase.

[PR #913](https://github.com/barneyonline/ha-enphase-energy/pull/913) restores release-note discovery after Enphase moved its documentation to `docCenterV1`. It reads the public widget mappings and published-only search feed, retains legacy HTML and filtering, and rejects missing topics or incomplete required results. Validate this path with the maintenance-script tests. A missing optional charger-software product is not evidence of no charger firmware updates. Check generated metadata and successful catalog publication before claiming newer release notes are available in Home Assistant; merging this PR alone does not publish them.

## Service-status maintenance

The scheduled service-status workflow generates [Service Status History](Service-Status-History) from synthetic Enphase endpoint checks. Remote disconnects without a response are recorded as probe failures, allowing the remaining checks and report generation to continue. The generated history is maintained by that workflow.

## Related pages

- [Architecture](Architecture)
- [Technical API Reference](Technical-API-Reference)
- [Contributor guide](https://github.com/barneyonline/ha-enphase-energy/blob/main/CONTRIBUTING.md)
