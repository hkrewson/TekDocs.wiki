# Deployment Verification

## Containers

```bash
docker ps -a \
  --filter name=tekdocs \
  --format 'table {{.Names}}\t{{.Status}}'
```

Expected state:

- `db`, `valkey`, `mailpit`, `clamav`, `backend`, `frontend`, `diagram-renderer`, `worker`, and `scheduler` are running;
- `backend`, `frontend`, and `diagram-renderer` are healthy;
- `migrate` exited with status `0`.

Review migration output:

```bash
docker logs tekdocs-migrate-1
```

## Image identity

For a release-selected update, the updater must report that all running application
services match the reviewed immutable image references. Backend, worker and scheduler
share the approved backend image; frontend and diagram-renderer have separate images.
Compare with the release receipt in `scripts/releases/v0.9.8.images`. A version label
or healthy status alone does not establish image identity. See
[Upgrade and rollback](Upgrade-and-rollback) for tooling versus application revisions.

## Internal route

```bash
export TEKDOCS_DOMAIN="$(sed -n 's/^TEKDOCS_DOMAIN=//p' .env)"

docker exec tekdocs-frontend-1 \
  wget -S -O - \
  --header="Host: ${TEKDOCS_DOMAIN}" \
  --header='X-Forwarded-Proto: https' \
  http://tekdocs-backend:8000/api/v1/health/ready
```

Expected status: `HTTP/1.1 200 OK`.

## Public route

```bash
curl -i "https://${TEKDOCS_DOMAIN}/api/v1/health/ready"
curl -i "https://${TEKDOCS_DOMAIN}/api/v1/bootstrap/status"
```

Before first-owner creation, bootstrap status is:

```json
{"bootstrap_required":true}
```

After first-owner creation, it is:

```json
{"bootstrap_required":false}
```

If an existing browser profile shows `Failed to fetch` while a private window works, clear site data and any registered service worker for the TekDocs domain, then reload.


## Static asset delivery (0.9.8)

The 0.9.8 frontend negotiates gzip for public JavaScript and CSS build files
when the browser accepts it. These responses retain the long-lived hashed-file
cache policy and security headers, and include `Vary: Accept-Encoding`. The entry
HTML and API/authentication routes keep their existing delivery policy. This is
an image-level improvement; no operator configuration change is required.

Confirm against the deployed release images. The constrained
browser gate still requires shell readiness below eight seconds and editor
readiness below twelve seconds; compression does not raise those limits.


## Release validation scope

The current `make release-gate` retains the supported minor-version upgrade
matrix, file/diagram upgrade, encrypted recovery, repository-foundation acceptance,
recurring-invoice restore, and the existing current feature/browser/security/image
checks. Historical checkpoint rehearsals restricted to destinations 0.5.1, 0.5.2,
0.5.4, 0.5.7, 0.7.13 or 0.9.0 remain standalone targets with their guards intact;
they are not current-candidate acceptance gates. See the repository's
`planning/releases/README.md` for the exact target inventory and runtime results.
A successful command-plan check alone does not establish release readiness.
