# Production Updates

## Create a recovery key

Create this once and retain a separate protected copy:

```bash
scripts/generate-recovery-key.sh /separate/path/tekdocs-recovery.key
```

Do not store the recovery key inside the deployment-secret directory or backup directory.

## Find and select a release

Install the reviewed updater revision as described in [Upgrade and rollback](Upgrade-and-rollback). Check the recorded deployment and newest published stable release without changing services:

```bash
scripts/update-production.sh --check
scripts/update-production.sh --list-releases
```

Choose the newest listed release explicitly with `--latest`, or pin a version with `--release`:

```bash
scripts/update-production.sh --latest \
  --backup-root /absolute/path/to/tekdocs-backups \
  --recovery-key /separate/path/tekdocs-recovery.key
```

The paths are saved in the ignored `.tekdocs-update.env` file after the first complete configuration. Later updates can use:

```bash
scripts/update-production.sh --latest
# Or retain an exact version:
scripts/update-production.sh --release vMAJOR.MINOR.PATCH
```

The update script:

1. refuses a dirty Git working tree;
2. creates an encrypted backup;
3. checks the release tag against its reviewed receipt and selects the tagged Compose files;
4. pulls the four GHCR images (backend, frontend, renderer and patched Mailpit) for the approved application commit;
5. verifies their source-revision labels and resolves immutable digests;
6. stops application services at the migration boundary;
7. applies migrations;
8. starts the updated stack and verifies readiness and running image identities;
9. stores the deployed application commit and image digests only after the update passes.

The tooling checkout stays unchanged. `--latest` is explicit; invoking the script
without arguments only shows the common commands. The advanced legacy branch path
uses `--upstream`. Older invocations that supply update options without a selector
still follow upstream with a deprecation warning.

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

## Automatic receipts for future releases

After installing the updater described in the
[single-push delivery contract](https://github.com/hkrewson/TekDocs/blob/v0.9.12/planning/releases/ci-release-delivery.md),
new-version releases on main include their update receipt automatically. CI must
pass validation, build and scan four images, verify their signed provenance and
SBOMs, and publish the application and receipt tags together. A failed pipeline
is not a completed release. The v0.9.12 release completed this workflow successfully.

Select the newest published stable version with explicit `--latest`, or select a
specific version with `--release vMAJOR.MINOR.PATCH`. The updater fetches its
receipt without changing your checkout, including when the checkout is detached.
Saved backup settings still apply. No manual receipt
commit, upstream-branch repair or Compose edit is part of this update path.
Historical local receipts remain supported. Production deployment is still an
operator action.

For releases after v0.9.19, the application tag also carries a short reviewed
summary and an explicit `Breaking changes:` line. This is a catalog aid only.
The updater peels the tag to the exact application commit and continues to trust
the companion receipt and immutable image digests for deployment. Historical
lightweight tags remain valid and are never rewritten merely to add a summary.

## Scheduled production window

Production checks for the newest verified release each Sunday at 03:30 in the
host's `America/Chicago` timezone. The user crontab runs the same reviewed
`--latest` command under `flock` with
`TEKDOCS_MINIMUM_RELEASE_AGE_HOURS=48`, so a second update cannot overlap a run
that is still active and a newly published release receives at least 48 hours of
soak time. Output is retained in `.tekdocs-production-update.log` in the
production checkout. A release that is still too new is skipped without backup
or Docker activity; the updater never falls back to an older version.

The scheduled check does not build images and does not follow the moving head of
`main`. CI builds and publishes immutable release images first. The updater then
validates the newest application tag and receipt. If its application commit is
already recorded in `.env`, it exits successfully before backup or Docker
activity. If no newer release has been published, production is unchanged.

Inspect or temporarily disable the window with:

```bash
crontab -l
crontab -e
```

Do not replace the release selector with a branch pull. A failed scheduled run
must remain failed for operator review; it must not fall back to an older or
unverified image.
