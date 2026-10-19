# Upgrade and rollback

Read the target release's notes and retain the current checkout, deployment configuration and image identities before upgrading. Create and rehearse an encrypted recovery set first.

## Apply an upgrade

Use the documented supported source version and migration path. Preserve data volumes and keys, allow the migration-owner service to finish, then verify service health, sign-in, exact-client access, retained publications and relevant operational records. Never grant the runtime database role owner or bypass-RLS privileges to make a migration pass.

The maintained early-version matrix rehearses retained baselines 0.1.3, 0.2.9, 0.3.12, 0.4.9, 0.5.9, 0.6.9, 0.7.13 and 0.8.0. This does not authorize arbitrary skipped-version upgrades.

Do not start an older application against a database already migrated forward. Recovery uses the retained producing version and backup, followed by a supported forward upgrade. Keep failed-upgrade evidence and do not delete volumes as a repair step.

See [Backup and recovery](Backup-and-recovery) and [Release record](Release-record).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/README.md).
