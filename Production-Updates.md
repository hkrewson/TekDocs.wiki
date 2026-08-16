# Production Updates

## Create a recovery key

Create this once and retain a separate protected copy:

```bash
scripts/generate-recovery-key.sh /separate/path/tekdocs-recovery.key
```

Do not store the recovery key inside the deployment-secret directory or backup directory.

## First update

```bash
scripts/update-production.sh \
  --backup-root /absolute/path/to/tekdocs-backups \
  --recovery-key /separate/path/tekdocs-recovery.key
```

The paths are saved in the ignored `.tekdocs-update.env` file after the first complete configuration. Later updates can use:

```bash
scripts/update-production.sh
```

The update script:

1. refuses a dirty Git working tree;
2. creates an encrypted backup;
3. fast-forwards the checked-out branch from its configured upstream;
4. pulls the three GHCR images for the new commit;
5. verifies their source-revision labels and resolves immutable digests;
6. stops application services at the migration boundary;
7. applies migrations;
8. starts the updated stack and verifies readiness;
9. stores the deployed image digests only after the update passes.

Use `--skip-backup` only after creating and verifying a separate VM or volume snapshot.
