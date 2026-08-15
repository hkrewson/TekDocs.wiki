# Deployment Verification

## Containers

```bash
docker ps -a \
  --filter name=tekdocs \
  --format 'table {{.Names}}\t{{.Status}}'
```

Expected state:

- `db`, `valkey`, `mailpit`, `clamav`, `backend`, `frontend`, `worker`, and `scheduler` are running;
- `backend` and `frontend` are healthy;
- `migrate` exited with status `0`.

Review migration output:

```bash
docker logs tekdocs-migrate-1
```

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
