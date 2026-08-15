# First-Owner Setup

The production setup script prints the deployment token after TekDocs becomes ready.

If it must be read again before setup is finalized:

```bash
docker compose \
  --env-file .env \
  -f compose.yml \
  -f compose.production.yml \
  -f compose.secret-files.yml \
  -f compose.images.yml \
  -f compose.bootstrap-secret.yml \
  -f compose.traefik.yml \
  exec -T backend cat /run/secrets/bootstrap_token
```

Open the configured TekDocs URL and complete these steps in order:

1. enter the deployment token;
2. create the MSP workspace and first owner account;
3. enroll a TOTP authenticator using the displayed QR code;
4. verify a current TOTP code;
5. save and acknowledge the recovery codes;
6. confirm the owner can sign in and open staff administration.

Do not share or retain the deployment token after bootstrap is complete.

Continue to [Deployment verification](Deployment-Verification), then [finalize the installation](Finalize-Production-Setup).
