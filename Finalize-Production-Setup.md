# Finalize Production Setup

Finalize only after the first owner exists, TOTP is enrolled, recovery codes are saved, and owner sign-in succeeds.

```bash
scripts/setup-production.sh --finalize --env-file .env
```

The script:

1. verifies bootstrap is complete;
2. restarts TekDocs without `compose.bootstrap-secret.yml`;
3. deletes the bootstrap-token file;
4. verifies public readiness.

Verify bootstrap remains disabled:

```bash
export TEKDOCS_DOMAIN="$(sed -n 's/^TEKDOCS_DOMAIN=//p' .env)"
curl -sS "https://${TEKDOCS_DOMAIN}/api/v1/bootstrap/status"
```

Expected response:

```json
{"bootstrap_required":false}
```

Continue to [Production updates](Production-Updates) to establish backup and update operations.
