# TekDocs Production Startup

## Requirements

- Docker Engine
- Docker Compose
- OpenSSL
- A running Traefik installation
- An existing Docker network named `proxy`
- DNS for the TekDocs domain directed to Traefik

## 1. Clone TekDocs

```bash
git clone https://github.com/hkrewson/TekDocs.git
cd TekDocs
```

## 2. Create `.env`

Set `TEKDOCS_DOMAIN` to the hostname that will serve TekDocs. Do not include `https://`, a path, or a trailing slash.

```dotenv
COMPOSE_PROJECT_NAME=tekdocs

TEKDOCS_DOMAIN=docs.example.com
TEKDOCS_PUBLIC_URL=https://${TEKDOCS_DOMAIN}
TEKDOCS_SECRET_DIRECTORY=/absolute/path/to/TekDocs/secrets
TEKDOCS_ALLOW_INSECURE_PUBLIC_URL=false

POSTGRES_DB=tekdocs
POSTGRES_OWNER_USER=tekdocs_owner
POSTGRES_RUNTIME_USER=tekdocs_runtime

DJANGO_ALLOWED_HOSTS=${TEKDOCS_DOMAIN},localhost,127.0.0.1,backend,frontend
DJANGO_CSRF_TRUSTED_ORIGINS=https://${TEKDOCS_DOMAIN}

INVITATION_TTL_HOURS=168
PASSWORD_RESET_TIMEOUT_SECONDS=3600

MAILPIT_UI_PORT=8025
EMAIL_HOST=mailpit
EMAIL_PORT=1025
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
EMAIL_USE_TLS=false
EMAIL_USE_SSL=false
EMAIL_TIMEOUT=10
DEFAULT_FROM_EMAIL=TekDocs <noreply@tekdocs.local>
TEKDOCS_ALLOW_INSECURE_SMTP=true

SECURE_SSL_REDIRECT=true
TZ=America/Chicago
```

Update these values:

```dotenv
TEKDOCS_DOMAIN=docs.example.com
TEKDOCS_SECRET_DIRECTORY=/absolute/path/to/TekDocs/secrets
TZ=America/Chicago
```

Do not place database passwords, Django keys, publication keys, or bootstrap tokens directly in `.env`.

For commands outside Docker Compose, load the domain into the current shell:

```bash
export TEKDOCS_DOMAIN="$(sed -n 's/^TEKDOCS_DOMAIN=//p' .env)"
```

## 3. Generate production secrets

Run these commands once for a new installation:

```bash
mkdir -p secrets
chmod 700 secrets
umask 077

openssl rand -base64 48 > secrets/django_secret_key
openssl rand -hex 32 > secrets/postgres_owner_password
openssl rand -hex 32 > secrets/postgres_runtime_password
openssl rand -base64 32 > secrets/tekdocs_master_key
openssl rand -base64 32 | tr '+/' '-_' > secrets/publication_signing_key
openssl rand -base64 32 > secrets/bootstrap_token

sudo chown root:root secrets/*
sudo chmod 444 secrets/*
```

Verify the files:

```bash
ls -ln secrets
```

Each file must be owned by UID/GID `0 0` with permissions `-r--r--r--`.

Do not regenerate these files after TekDocs contains data.

## 4. Configure the backend network alias

In `compose.yml`, change the `backend` service from:

```yaml
networks: [internal]
```

to:

```yaml
networks:
  internal:
    aliases:
      - tekdocs-backend
```

Leave these services attached only to `internal`:

- `db`
- `valkey`
- `mailpit`
- `migrate`
- `backend`
- `worker`
- `scheduler`

## 5. Configure the frontend for Traefik

In the `frontend` service, replace the published `ports` entry with:

```yaml
expose:
  - "8080"
```

Configure its networks and Traefik labels:

```yaml
networks:
  - internal
  - proxy

labels:
  - "traefik.enable=true"
  - "traefik.docker.network=proxy"
  - "traefik.http.middlewares.tekdocs-headers.headers.customrequestheaders.X-Forwarded-Proto=https"
  - "traefik.http.routers.tekdocs.entrypoints=http"
  - "traefik.http.routers.tekdocs.middlewares=tekdocs-headers"
  - "traefik.http.routers.tekdocs.rule=Host(`${TEKDOCS_DOMAIN}`)"
  - "traefik.http.routers.tekdocs.service=tekdocs"
  - "traefik.http.services.tekdocs.loadbalancer.server.port=8080"
```

Declare the external proxy network at the bottom of `compose.yml`:

```yaml
networks:
  internal:
    driver: bridge

  proxy:
    external: true
```

If the Traefik network has a different Docker name, specify it explicitly:

```yaml
networks:
  proxy:
    external: true
    name: actual_proxy_network_name
```

## 6. Configure the frontend upstream

In `frontend/docker/nginx.conf`, change:

```nginx
proxy_pass http://backend:8000;
```

to:

```nginx
proxy_pass http://tekdocs-backend:8000;
```

Change:

```nginx
proxy_set_header X-Forwarded-Proto $scheme;
```

to:

```nginx
proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
```

## 7. Start TekDocs

Use the bootstrap overlay only during initial owner creation:

```bash
docker compose \
  --env-file .env \
  -f compose.yml \
  -f compose.production.yml \
  -f compose.secret-files.yml \
  -f compose.bootstrap-secret.yml \
  up -d --build
```

## 8. Verify the containers

```bash
docker ps -a \
  --filter name=tekdocs \
  --format 'table {{.Names}}\t{{.Status}}'
```

Expected state:

- `db`, `valkey`, `mailpit`, `backend`, `frontend`, `worker`, and `scheduler` are running.
- `backend` and `frontend` are healthy.
- `migrate` has exited with status `0`.

Review migration output:

```bash
docker logs tekdocs-migrate-1
```

A successful migration includes:

```text
PostgreSQL runtime role provisioned without exposing its credential.
```

## 9. Verify the internal API

Load the configured domain:

```bash
export TEKDOCS_DOMAIN="$(sed -n 's/^TEKDOCS_DOMAIN=//p' .env)"
```

Test the frontend-to-backend connection:

```bash
docker exec tekdocs-frontend-1 \
  wget -S -O - \
  --header="Host: ${TEKDOCS_DOMAIN}" \
  --header='X-Forwarded-Proto: https' \
  http://tekdocs-backend:8000/api/v1/health/ready
```

Expected status:

```text
HTTP/1.1 200 OK
```

## 10. Verify the public API

```bash
curl -i "https://${TEKDOCS_DOMAIN}/api/v1/bootstrap/status"
```

Before initial setup, the expected response is:

```json
{"bootstrap_required":true}
```

Open:

```text
https://${TEKDOCS_DOMAIN}
```

Replace `${TEKDOCS_DOMAIN}` with the value configured in `.env` when entering the address manually.

## 11. Create the first owner

Read the deployment token:

```bash
sudo cat secrets/bootstrap_token
```

Enter the complete value in the **Deployment token** field and create the MSP workspace and first owner account.

## 12. Disable owner bootstrap

After confirming that the owner can sign in, restart without `compose.bootstrap-secret.yml`:

```bash
docker compose \
  --env-file .env \
  -f compose.yml \
  -f compose.production.yml \
  -f compose.secret-files.yml \
  up -d --force-recreate
```

Remove the bootstrap token:

```bash
sudo rm -f secrets/bootstrap_token
```

Verify that setup is disabled:

```bash
curl -sS "https://${TEKDOCS_DOMAIN}/api/v1/bootstrap/status"
```

Expected response:

```json
{"bootstrap_required":false}
```

## 13. Email delivery

The default configuration uses Mailpit:

```dotenv
EMAIL_HOST=mailpit
EMAIL_PORT=1025
TEKDOCS_ALLOW_INSECURE_SMTP=true
```

Mailpit captures messages locally. It does not deliver invitations, password resets, or notifications to external recipients.

Configure authenticated SMTP and include `compose.smtp-secret.yml` before enabling external email delivery.

## Troubleshooting

### Migration container cannot read secrets

Verify ownership and permissions:

```bash
ls -ln secrets
```

Correct them if necessary:

```bash
sudo chown root:root secrets/*
sudo chmod 444 secrets/*
chmod 700 secrets
```

Recreate the stack:

```bash
docker compose \
  --env-file .env \
  -f compose.yml \
  -f compose.production.yml \
  -f compose.secret-files.yml \
  -f compose.bootstrap-secret.yml \
  up -d --force-recreate
```

### Frontend reports that TekDocs is unavailable

Load the configured domain:

```bash
export TEKDOCS_DOMAIN="$(sed -n 's/^TEKDOCS_DOMAIN=//p' .env)"
```

Test the internal API:

```bash
docker exec tekdocs-frontend-1 \
  wget -S -O - \
  --header="Host: ${TEKDOCS_DOMAIN}" \
  --header='X-Forwarded-Proto: https' \
  http://tekdocs-backend:8000/api/v1/health/ready
```

Check logs:

```bash
docker logs --tail 200 tekdocs-backend-1
docker logs --tail 200 tekdocs-frontend-1
```

### The setup page works in incognito only

In the regular browser window:

1. Open Developer Tools.
2. Select **Network**.
3. Enable **Disable cache**.
4. Select **Empty Cache and Hard Reload**.
5. Open **Application → Storage**.
6. Select **Clear site data**.
7. Disable privacy, antivirus, ad-blocking, or script-blocking extensions for the domain.
8. Close all TekDocs tabs and reopen the site.

A Console error containing `ERR_BLOCKED_BY_CLIENT` indicates an extension blocked the request.