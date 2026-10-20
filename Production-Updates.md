# Production Updates

## Create a recovery key

Create this once and retain a separate protected copy:

```bash
scripts/generate-recovery-key.sh /separate/path/tekdocs-recovery.key
```

Do not store the recovery key inside the deployment-secret directory or backup directory.

## Update to the approved release

Install the reviewed updater revision as described in [Upgrade and rollback](Upgrade-and-rollback) before using `--release`. The frozen v0.9.8 application tag contains an older updater.

```bash
scripts/update-production.sh --release v0.9.8 \
  --backup-root /absolute/path/to/tekdocs-backups \
  --recovery-key /separate/path/tekdocs-recovery.key
```

The paths are saved in the ignored `.tekdocs-update.env` file after the first complete configuration. Later updates can use:

```bash
scripts/update-production.sh --release v0.9.8
```

The update script:

1. refuses a dirty Git working tree;
2. creates an encrypted backup;
3. checks the release tag against its reviewed receipt and selects the tagged Compose files;
4. pulls the three GHCR images for the approved application commit;
5. verifies their source-revision labels and resolves immutable digests;
6. stops application services at the migration boundary;
7. applies migrations;
8. starts the updated stack and verifies readiness and running image identities;
9. stores the deployed application commit and image digests only after the update passes.

The tooling checkout stays unchanged. Omitting `--release` follows the configured
upstream branch instead; it does not select the published release automatically.

The encrypted backup includes PostgreSQL, managed files, deployment secrets,
and complete local Git repository bundles. TekDocs checks the repository's
Git objects before making a bundle, validates each bundle before destructive
restore, and checks the restored repository against the database afterward.
A missing file object can therefore stop backup or restore even when the Git
commit itself still exists. Keep the recovery key separately and rehearse a
network-isolated restore before relying on a backup; optional GitHub copies
are not a substitute for this recovery set.

Backup also refuses a managed Git head that differs from PostgreSQL's accepted
commit. A failed attempt does not produce a usable partial recovery set. Treat
this as a repository-authority fault: inspect and reconcile the affected
Workspace before retrying, and confirm the application is healthy afterward.
Do not replace a valid earlier backup with the failed attempt.

If repository bundle creation or archive writing runs out of space, TekDocs
does not publish that repository recovery artifact. Free space safely, confirm
the accepted repository heads still match PostgreSQL, and retry the backup.
This safeguard does not replace a full-disk recovery rehearsal for the host.

The supported-backup rehearsal also covers a size-limited encrypted artifact
write: the failed attempt leaves no final or partial set, the source backend
returns to health, and a normal backup can be retried and restored offline.
This is not evidence from a host whose filesystem actually filled. On a real
capacity failure, preserve the last valid recovery set, free space safely,
confirm service health, and rerun the backup and restore verification.

The local restore rehearsal includes a Markdown document, a revised reusable
fragment, and a document pin to the fragment's earlier Git revision. It checks
both current and historical content after restoring without external network
access. Operators should still rehearse recovery with their own retained data
and protected off-host recovery set before relying on it in production.
The rehearsal also checks that the MSP repository retains the client's
portable directory entry while the client's Markdown restores in its own
repository, with neither Workspace's document appearing in the other. This
does not replace permission or production cutover validation.

Use `--skip-backup` only after creating and verifying a separate VM or volume snapshot.
