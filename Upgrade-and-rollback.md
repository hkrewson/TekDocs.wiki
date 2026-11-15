# Upgrade and rollback

Read the target release's notes and retain the current checkout, deployment configuration and image identities before upgrading. Create and rehearse an encrypted recovery set first.

## Select the published release

The published v0.9.12 tag includes the updater that retrieves CI-delivered
receipts. Install it once from a clean existing checkout:

```bash
git fetch origin tag v0.9.12
git switch --detach v0.9.12
scripts/update-production.sh --release v0.9.12
```

Provide the usual backup-root and recovery-key options if they have not been
saved. CI publishes a companion receipt tag automatically after verifying all
four images and their signed provenance/SBOMs. The updater retrieves that receipt,
checks the application tag and source revision, rejects backward updates, creates
an encrypted backup and deploys immutable image digests. Backend, workers,
frontend, diagram renderer and Mailpit must pass the applicable identity and
readiness checks before success is recorded. No manual receipt commit, upstream
branch repair or Compose edit is required.

After the updater is installed, inspect releases without changing services:

```bash
scripts/update-production.sh --check
scripts/update-production.sh --list-releases
```

Use explicit `--latest` for the newest published stable release, or retain
`--release vMAJOR.MINOR.PATCH` when you want a specific version. Calling the
script without arguments displays guidance and does not update TekDocs.

Release Compose files are read from a temporary snapshot with the existing Compose
project directory, preserving project volumes and deployment configuration. The
tooling checkout is unchanged. Use `.env`'s `TEKDOCS_DEPLOYED_COMMIT` and running
container image references to identify the deployment; `git rev-parse HEAD` identifies
tooling in this mode. The snapshot is removed at exit. Advanced branch updates use
explicit `--upstream`; older selector-free invocations with update options retain
that behavior temporarily with a deprecation warning.

## Apply an upgrade

Use the documented supported source version and migration path. Preserve data volumes and keys, allow the migration-owner service to finish, then verify service health, sign-in, exact-client access, retained publications and relevant operational records. Never grant the runtime database role owner or bypass-RLS privileges to make a migration pass.

The maintained early-version matrix rehearses retained baselines 0.1.3, 0.2.9, 0.3.12, 0.4.9, 0.5.9, 0.6.9, 0.7.13 and 0.8.0. This does not authorize arbitrary skipped-version upgrades.

Do not start an older application against a database already migrated forward. Recovery uses the retained producing version and backup, followed by a supported forward upgrade. Keep failed-upgrade evidence and do not delete volumes as a repair step.

See [Backup and recovery](Backup-and-recovery) and [Release record](Release-record).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/v0.9.12/planning/releases/ci-release-delivery.md).
