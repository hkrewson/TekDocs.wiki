# Backup and recovery

A complete recovery set includes PostgreSQL, managed files, managed local Git repositories and required deployment keys. Keep the recovery key separately from the backup and from the installation.

## Establish recovery

Use the supported `scripts/tekdocs-backup.sh` and `scripts/tekdocs-restore.sh` commands from the reviewed release. Review their arguments and the linked operator runbook before execution. Store complete encrypted sets off-host and test restoration into an independently named disposable installation.

Restore is destructive to the explicitly confirmed project. Authenticate and validate the recovery set before replacing data, restore with the producing version and compatible keys, and verify retained publications, managed files and repository heads before reopening access.

Run `make supported-recovery-rehearsal` and `make repository-foundation-acceptance` for the supported automated recovery boundaries. A successful backup command alone is not proof of recovery. Optional Git remotes are replicas, not backups.

See [Upgrade and rollback](Upgrade-and-rollback) and [Compatibility](Compatibility).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/README.md).
