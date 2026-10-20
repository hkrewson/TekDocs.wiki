# Upgrade and rollback

Read the target release's notes and retain the current checkout, deployment configuration and image identities before upgrading. Create and rehearse an encrypted recovery set first.

## Select the published release

First install a tooling revision that supports release selection. An older updater
reports `unknown argument: --release`; do not retry until the tooling is updated.
The release tag contains the frozen application, so checking out that tag alone
may also select an older updater.

The reviewed updater revision for this release is
`b0fbced852e94f234610ffe13e5412e58be3a368`. From a clean existing checkout:

```bash
git fetch origin codex/assigned-organization-candidate &&
git switch --detach b0fbced852e94f234610ffe13e5412e58be3a368
```

With that tooling installed and existing backup paths configured, use
`scripts/update-production.sh --release v0.9.8`. Provide the usual backup-root and
recovery-key options if they have not been saved. The updater creates its encrypted
backup, fetches the exact tag, checks the reviewed release receipt, rejects a
backward update, and pulls all three commit-addressed images. Tag/source/version,
image labels or digest mismatches stop before migration. After migration and public
readiness, backend, worker, scheduler, frontend and diagram-renderer must use the
expected immutable references before success is recorded.

Release Compose files are read from a temporary snapshot with the existing Compose
project directory, preserving project volumes and deployment configuration. The
tooling checkout is unchanged. Use `.env`'s `TEKDOCS_DEPLOYED_COMMIT` and running
container image references to identify the deployment; `git rev-parse HEAD` identifies
tooling in this mode. The snapshot is removed at exit. Without `--release`, updates
continue to follow the tooling branch's upstream and do not automatically select a
published version.

## Apply an upgrade

Use the documented supported source version and migration path. Preserve data volumes and keys, allow the migration-owner service to finish, then verify service health, sign-in, exact-client access, retained publications and relevant operational records. Never grant the runtime database role owner or bypass-RLS privileges to make a migration pass.

The maintained early-version matrix rehearses retained baselines 0.1.3, 0.2.9, 0.3.12, 0.4.9, 0.5.9, 0.6.9, 0.7.13 and 0.8.0. This does not authorize arbitrary skipped-version upgrades.

Do not start an older application against a database already migrated forward. Recovery uses the retained producing version and backup, followed by a supported forward upgrade. Keep failed-upgrade evidence and do not delete volumes as a repair step.

See [Backup and recovery](Backup-and-recovery) and [Release record](Release-record).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/b0fbced852e94f234610ffe13e5412e58be3a368/planning/releases/0.9.8-production-update.md).
