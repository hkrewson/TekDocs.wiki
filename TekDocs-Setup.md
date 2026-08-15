# TekDocs Production Setup

Use the automated setup path for a new production installation. Each step below links to the exact task and identifies the supporting script.

| Step | Task | Automation |
|---:|---|---|
| 1 | [Prepare the host, DNS, and reverse proxy](Production-Prerequisites) | Manual prerequisite checks |
| 2 | [Generate the environment and secrets, pin images, and start TekDocs](Automated-Production-Setup) | `scripts/setup-production.sh` |
| 3 | [Create the first owner, enroll MFA, and save recovery codes](First-Owner-Setup) | Browser workflow; setup script prints the deployment token |
| 4 | [Verify internal routing, public HTTPS, containers, and bootstrap state](Deployment-Verification) | Setup script performs initial readiness checks; commands are provided for independent verification |
| 5 | [Remove the bootstrap boundary](Finalize-Production-Setup) | `scripts/setup-production.sh --finalize` |
| 6 | [Create a recovery key and establish the update workflow](Production-Updates) | `scripts/generate-recovery-key.sh` and `scripts/update-production.sh` |

## Initial command

From a clean TekDocs checkout:

```bash
scripts/setup-production.sh \
  --domain docs.example.com \
  --secret-directory /absolute/path/to/tekdocs-secrets \
  --timezone America/Chicago
```

Replace the domain, secret directory, and time zone for the installation.

Do not use `scripts/bootstrap-env.sh` for production. It creates and completes local-development environments only.
