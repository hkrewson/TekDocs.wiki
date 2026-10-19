# Release record

A release record identifies the exact tested application commit, its validation runs, operator acceptance, image identities and remaining limitations. A later documentation commit does not automatically become a tested application candidate.

## Check readiness

Start with the repository's release-operations record and pinned candidate manifest. Confirm that evidence belongs to the intended candidate and that required checks actually completed successfully. Distinguish a rerun that passed from the original failed attempt.

The 0.9.8 access-fix candidate has separate validation history from the earlier pinned candidate. Green CI alone does not establish publication attestations, risk acceptance, deployment or release approval. Local browser reruns also do not imply an uninterrupted aggregate gate pass.

Before deployment, require complete recovery and upgrade evidence, current security dispositions, publication attestations and an explicit operator decision. TekDocs has not received an independent human security assessment or certification.

See [Security model](Security-model), [Backup and recovery](Backup-and-recovery) and [Upgrade and rollback](Upgrade-and-rollback).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/planning/releases/0.9.8-access-candidate-validation.md).
