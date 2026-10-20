# Release record

A release record identifies the exact tested application commit, its validation runs, operator acceptance, image identities and remaining limitations. A later documentation commit does not automatically become a tested application candidate.

## Published 0.9.8

Tag `v0.9.8` identifies application commit
`05abb130625ae875c58253e309ba6821ee89ed66`. All three release images and their
signed provenance/SBOMs were verified. Exact-candidate hosted validation passed,
and the operator subsequently completed deployment with matching running image
digests and successful document/asset smoke checks. Production restricted-reader
and diagram smoke checks were not separately performed/reported; earlier acceptance
evidence is not relabeled as production testing.

The inline-style CSP allowance and missing COEP header were accepted only for this
candidate, with review before the next runtime candidate or November 12, 2026,
whichever is earlier. The separate Mailpit-only exception expires October 24, 2026.
These are bounded risk decisions, not independent security assurance.

## Check readiness

Start with the repository's release-operations record and pinned candidate manifest. Confirm that evidence belongs to the intended candidate and that required checks actually completed successfully. Distinguish a rerun that passed from the original failed attempt.

The 0.9.8 access-fix candidate has separate validation history from the earlier pinned candidate. Green CI alone does not establish publication attestations, risk acceptance, deployment or release approval. Local browser reruns also do not imply an uninterrupted aggregate gate pass.

Before deployment, require complete recovery and upgrade evidence, current security dispositions, publication attestations and an explicit operator decision. TekDocs has not received an independent human security assessment or certification.

See [Security model](Security-model), [Backup and recovery](Backup-and-recovery) and [Upgrade and rollback](Upgrade-and-rollback).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/8dda582755793145cae37475214bca848d8d3470/planning/releases/0.9.8-operational-closeout.md).
