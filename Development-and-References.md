# Development and References

## Development

The repository includes a ready-to-use Docker setup under devtools/docker/ for reproducible testing.

```bash
# Build the dev image
docker compose -f devtools/docker/docker-compose.yml build ha-dev

# Run the full test suite
docker compose -f devtools/docker/docker-compose.yml run --rm ha-dev bash -lc "pytest tests/components/enphase_ev"

# Run pre-commit hooks
docker compose -f devtools/docker/docker-compose.yml run --rm ha-dev bash -lc "pre-commit run --all-files"
```

## Documentation references

- API reference notes: docs/api/
- Screenshot assets for the README: docs/images/
- Technical deep dives: [Technical Reference](Technical-Reference)
