# Field-key and record-reference migration

This historical record describes the bounded #105/#106 continuation completed
after 0.9.16. Runtime `6ce9519` passed source review, local browser checks and exact-source
[Build](https://github.com/hkrewson/TekDocs/actions/runs/41185521728),
[CodeQL](https://github.com/hkrewson/TekDocs/actions/runs/41185526785) and
[Extended validation](https://github.com/hkrewson/TekDocs/actions/runs/41185528840),
including fresh/0.8.46 migration and encrypted recovery. This page is not an
operator acceptance or production migration record.

Documents with portable field bindings and typed links to records in their own
Workspace can move through the existing reviewed Git migration path. Live reads
use current permitted values. Publishing retains frozen field values, record
cards, signatures, managed-file versions and PDFs. Existing publications remain
unchanged. Missing, denied or archived references block a new publication.

The Keys panel reads expressions from current Git and supports retry after a
failed request. Migrated binding configuration is read-only until rollback.
Rollback keeps the raw expressions, binding identities and immutable evidence.
Encrypted recovery needs the database, accepted repositories and private media
together. Content keys, foreign record references, diagrams and client delivery
were separate work at that checkpoint. No live deployment or migration is claimed.

See repository planning/migrations/key-entity-publication-migration.md and ADR 0117
for exact validation status and custody decisions.
