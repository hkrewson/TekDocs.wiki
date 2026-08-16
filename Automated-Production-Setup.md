# Automated Production Installation

Run from the root of a clean TekDocs checkout:

```bash
scripts/setup-production.sh \
  --domain docs.example.com \
  --secret-directory /absolute/path/to/tekdocs-secrets \
  --timezone America/Chicago
```

The script:

1. creates `.env` with production security settings;
2. creates file-backed Django, PostgreSQL, encryption, publication-signing, and bootstrap secrets;
3. applies the required secret ownership and permissions;
4. pulls the backend, frontend, and isolated diagram-renderer GHCR images for the checked-out commit;
5. verifies the embedded source revision and records immutable image digests;
6. validates the Traefik network and Compose configuration;
7. starts the production stack with the temporary bootstrap boundary;
8. verifies internal routing and public HTTPS readiness;
9. prints the one-time deployment token.

## Non-default Traefik settings

```bash
scripts/setup-production.sh \
  --domain docs.example.com \
  --secret-directory /absolute/path/to/tekdocs-secrets \
  --proxy-network edge \
  --traefik-entrypoint web
```

Use `--without-traefik` when another deployment layer publishes the frontend port. Use `--skip-public-check` only when external DNS or TLS is intentionally not ready yet.

## Resume safely

If setup stops after creating `.env` or the secret files, retain them and resume:

```bash
scripts/setup-production.sh --resume --env-file .env
```

The script refuses to replace an existing production environment or secret set.

Continue to [First-owner setup](First-Owner-Setup).
