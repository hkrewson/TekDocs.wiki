# Scripts Reference

The `scripts/` directory contains operator, maintenance, and validation commands. Regression fixtures and Docker/browser/upgrade rehearsals live separately in `tests/rehearsals/`.

## Production operations

| Script | Purpose |
|---|---|
| `setup-production.sh` | Creates a production environment and secret files, pins published images, starts TekDocs, prints the deployment token, and removes the bootstrap boundary during finalization. |
| `update-production.sh` | Lists and checks published releases, selects the newest stable release with explicit `--latest` or pins `--release`, creates a guarded backup, checks immutable images, applies migrations, and verifies the deployment. Advanced branch updates use `--upstream`. |
| `tekdocs-backup.sh` | Creates an authenticated encrypted recovery set containing PostgreSQL data, managed media, managed Git repository bundles, and required deployment keys. |
| `tekdocs-restore.sh` | Authenticates and restores an encrypted recovery set with explicit destructive confirmation. |
| `generate-recovery-key.sh` | Creates the key used to encrypt and authenticate TekDocs recovery sets. |

## Local development

| Script | Purpose |
|---|---|
| `bootstrap-env.sh` | Creates or completes a local-development `.env`. It refuses a production environment. Normally invoked through `make bootstrap`. |
| `frontend-gate.sh` | Runs frontend API drift, lint, type, test, coverage, and build gates using the supported Node runtime. |
| `update-python-locks.sh` | Regenerates hashed Python lock files in the controlled dependency-update workflow. |

## Repository validation

| Script | Purpose |
|---|---|
| `check-compose-config.sh` | Validates production Compose, Traefik, bootstrap, and setup-script contracts. |
| `check-compose-provenance.sh` | Verifies Compose image and build provenance expectations. |
| `check-browser-artifacts.sh` | Rejects unsafe browser artifacts before retention or upload. |
| `check-external-security-review.py` | Validates the recorded review registry and required dispositions. |
| `check-openapi.sh` | Detects OpenAPI schema and generated-client drift. |
| `check-python-licenses.py` | Enforces the Python dependency license policy. |
| `check-supply-chain-pins.sh` | Verifies dependency hashes, container digests, and GitHub Action commit pins. |
| `check-version.sh` | Confirms version metadata agrees across the project. |
| `check-wiki.py` | Verifies the application help-topic contract that links to public Wiki pages. |
| `combine-postgres-coverage.sh` | Combines coverage artifacts from concurrent PostgreSQL test shards. |

Prefer the documented `make` targets over invoking validation scripts directly. Run `make check` for the normal local gate and `make release-gate` for the complete validation set.

## Rehearsals

`tests/rehearsals/` contains:

- PostgreSQL authorization shards;
- Playwright browser journeys;
- production-image and clean-install rehearsals;
- upgrade and backup/restore rehearsals;
- retained-state fixture builders;
- browser artifact hygiene and production setup contract tests.

These files belong in the public repository because they are executable evidence for the project’s runtime, security, migration, isolation, and recovery claims. Their stable interfaces remain the corresponding `make` targets.
