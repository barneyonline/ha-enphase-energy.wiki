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
