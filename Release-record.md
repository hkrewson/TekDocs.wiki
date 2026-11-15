# Release record

A release record identifies the exact tested application commit, its validation
runs, operator acceptance, image identities and remaining limitations. A later
documentation commit does not automatically become a tested application candidate.

## Published 1.0.0

Application tag `v1.0.0` identifies
`8badd87d849a7514d32e0f136194e0b05f3f1a36`;
`receipts/v1.0.0` identifies receipt commit
`a5260e0fb6499225c54acf568971620d5d44effb`, whose sole parent is the application
commit and whose only change is the four-image receipt.
[Release CI 43663469095](https://github.com/hkrewson/TekDocs/actions/runs/43663469095)
passed all 51 jobs on attempt 1. The run covered every PostgreSQL shard, combined
coverage, the complete browser matrix, the real browser-to-PostgreSQL journey,
supported upgrade and encrypted recovery, DAST, performance, both CodeQL
languages, production images, SBOMs, vulnerability scanning, attestations and
final validation.

TekDocs 1.0 establishes Git-backed Markdown as the authority for new documents
and supports the reviewed clean-start authoring, reuse, files, publication,
client-access, monitored-source and recovery workflows. Upgrading does not
automatically promote, delete or change authority for legacy documents. Selected
existing documents were copied and recreated manually; copied text does not
inherit legacy identities, history, permissions, references or publication
authority. The six remaining automatic legacy-migration shapes are deferred.

The maintained keyboard, touch/mobile, VoiceOver and native 200% zoom walkthrough
passed. Commit-matched automated and AI-assisted source reviews completed with no
remaining findings after the bounded diagram-preview capacity correction. The
maintainer accepted the approximately five-second recurring-template latency as a
monitored 1.0 risk; the hosted performance and live browser gates passed without
wider timeouts or retries. TekDocs has not received an independent human security
assessment, penetration test, compliance audit, certification or independent
assurance.

Four tested production images were published, their SBOMs and eight attestations
were verified, and application/receipt tags were delivered atomically. The durable
receipt is
[scripts/releases/v1.0.0.images](https://github.com/hkrewson/TekDocs/blob/a5260e0fb6499225c54acf568971620d5d44effb/scripts/releases/v1.0.0.images).
Production deployment remains a separate operator decision.

## Published 0.9.18

Application tag `v0.9.18` identifies
`81fed48fd2d4810542af43e703f5842589ed0ff4`;
`receipts/v0.9.18` identifies `b36334b1b8fa860dead425461eb4517188a4b36c`.
[Release CI 41362859970](https://github.com/hkrewson/TekDocs/actions/runs/41362859970)
passed on attempt 1, including eighteen database groups, 89% backend coverage,
795 frontend cases, all five browser configurations, seven real publication
journeys with retained-byte and authority checks, supported upgrades and
independent encrypted recovery. Fresh and 0.8.46 cohorts verified client
publications, portal access, audience isolation, files, PDFs and rollback.
The recovery cohort recovered those retained records exactly.

This release packages client-publication migration and audience-specific sections,
independent approval, correction/withdrawal and portal isolation. Preparation also
fixes a reproduced one-microsecond collision in retention fingerprints, preserving
all timestamp precision without changing application storage or signed artifacts.
Both source-review axes have zero remaining actionable findings.

Four tested production images were published, eight attestations verified and
application/receipt tags delivered atomically. Read-only reconciliation confirmed
both tags, the receipt's sole application parent and sole changed path, exact
receipt artifact bytes, all eight verification identities and all four registry
version/commit aliases. The durable receipt is
[scripts/releases/v0.9.18.images](https://github.com/hkrewson/TekDocs/blob/b36334b1b8fa860dead425461eb4517188a4b36c/scripts/releases/v0.9.18.images).

The maintainer explicitly accepted the existing medium inline-style CSP allowance,
low missing COEP header and low KaTeX findings for 0.9.18 until the next runtime
candidate after 0.9.18 or November 12, 2026, whichever comes first. Separate fourteen
development/build-tool advisories retain their existing remediation plan. This is
not final 1.0 security or human acceptance. Its production deployment and
live-data migration remained separate.

## Post-0.9.19 development assurance

Exact development source `03abebfe9653349bd3f2f2ce7aa14da83cc15ec4`
passed [Build 43139510245](https://github.com/hkrewson/TekDocs/actions/runs/43139510245)
on November 11, 2026 (America/Chicago). The manually selected full release lane
passed every PostgreSQL shard, the combined clean-start browser/server journey,
all five browser configurations, supported upgrades, independent backup/restore,
production containers, SBOM and vulnerability checks, DAST, performance, both
CodeQL languages and final validation.

This closes the bounded Git-native monitored-source and exception-response
engineering work and verifies the digest-pinned Syft delivery correction. It is
not a 1.0 candidate freeze, release publication, production deployment, completed
document copy, human acceptance or compatibility decision. Those were completed
later by the 1.0.0 release record above.

## Published 0.9.17

This checkpoint consolidates the completed file, shared-block, enrolled-template,
field/content-key, diagram and monitored-source migration slices. Supported
migration preserves signed publications, PDFs, file versions and retained workflow
history, with reviewed rollback and independent recovery. Copy/promotion remains
explicit rather than automatic on upgrade.

Application tag `v0.9.17` names `835c4ff4df7074ff4acec635a770f94bcde2100b`;
`receipts/v0.9.17` names `63225d49132d429cdac7c848279f66eadf2c362b`.
[Build 41275992112](https://github.com/hkrewson/TekDocs/actions/runs/41275992112)
passed on attempt 2, including all seventeen database groups, 89% backend coverage,
793 frontend cases, the browser matrix, five live publication journeys with server
custody checks, supported upgrades and encrypted recovery. Four images were
published, all eight attestations verified and tags/receipt delivered atomically.
Read-only checks reconciled both tags, receipt contents and four registry aliases.

Initial source `524d1d75` failed two live publication journeys twice; their causes
remain unknown. The reviewed diagnostic follow-up adds bounded failure-only timing
evidence without weakening checks. The current-source performance retry passed
four constrained-browser cases without retries after an MCR retrieval failure
before benchmark execution. Original failures and attempt identities are retained
in the repository's 0.9.17 publication closeout and failure ledger.

The maintainer explicitly accepted the existing CSP/COEP/KaTeX findings for 0.9.17
until the next runtime candidate after 0.9.17 or November 12, 2026, whichever comes
first. Separate tooling findings and recurring browser stability remain 1.0
obligations. Its production deployment and live migration remained separate.
Client-published legacy-document migration was not part of that release.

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
