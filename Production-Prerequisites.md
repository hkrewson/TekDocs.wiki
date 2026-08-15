# Production Prerequisites

## Host

- Linux host
- Docker Engine
- Docker Compose v2
- Git
- OpenSSL
- `curl`
- Outbound access to GitHub and `ghcr.io`

## Domain and reverse proxy

- Create the DNS record for the TekDocs hostname.
- Configure Traefik to obtain and serve the TLS certificate.
- Confirm the external Docker network used by Traefik exists.

```bash
docker network inspect proxy
```

Use `--proxy-network NAME` during setup when the network is not named `proxy`.

## Checkout

```bash
git clone https://github.com/hkrewson/TekDocs.git
cd TekDocs
git status --short
```

The working tree must be clean. Production images are matched to the exact checked-out commit.

## Choose persistent paths

Choose an absolute directory outside the Git repository for deployment secrets. Do not regenerate its contents after TekDocs contains data.

Also choose:

- a separate backup directory;
- a recovery-key path stored separately from both the deployment and backups.

Continue to [Automated installation](Automated-Production-Setup).
