# Imports and migration

Use **Integrations → Imports** in the workspace that will own the records. Supported formats include TekDocs bundles/CSV and mapped ITFlow, IT Glue and Hudu CSV exports.

## Import safely

1. Download the template for the destination record family.
2. Preserve stable source identifiers in `external_key` and map columns to the template.
3. Upload and choose **Preview import**; review all rows before applying.
4. Resolve rejected rows and conflicts. Confirm exact existing-record matches explicitly.
5. Apply the accepted batch and review the result. Stable external keys support repeat imports without creating unrelated duplicates.

Do not combine record families in one CSV or submit credentials. Unsupported attachments use the normal scanned file intake. Cross-workspace relationships and malformed or unsafe archives are rejected.

Copying legacy documents into managed Git is a separate, guarded migration workflow; a copy does not automatically transfer read/write authority.

For a manual move of a small installation, the local
[Markdown copy tool](Markdown-document-copy)
exports current accessible document text to a new private folder with an index of
saved files, empty documents and failures. Review every copy before retiring the
originals. This excludes historical revisions, independent fragments,
publication records, PDFs and file bytes; download wanted files separately.
Native Git-only copies can retain TekDocs-specific references requiring manual
review. The tool does not delete documents or reset an installation.

See [Documentation](Documentation) and [Files and attachments](Files-and-attachments).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/docs/IMPORTS.md).

## Historical 0.9.6 copy procedure

The following retained procedure describes the 0.9.6 checkpoint only. For the
released 0.9.8 status, see [Release record](Release-record) and
[Documentation](Documentation). This historical procedure is not authorization
to change production document authority.

TekDocs `0.9.6` is a tested **local development checkpoint** for copying a bounded first wave of legacy documents into each exact workspace's managed local Git repository. It is not a production deployment, a hosted GitHub integration, or a transfer of document authority. The existing database editor, reads, revisions, review workflow, and publications remain authoritative.

This procedure applies only to a TekDocs installation running the `0.9.6` code. Do not use these commands against an earlier version.

### Before copying

1. Rehearse on a controlled copy. Before any production import, verify an encrypted recovery point containing PostgreSQL, managed files, **and** workspace repositories. A database-only backup cannot restore an accepted Git copy.
2. Confirm the exact target Workspace UUID and that its repository is healthy, with accepted and indexed commits in agreement. Do not substitute a tenant or organization UUID.
3. Run the read-only inventory twice and compare its sorted output. Keep the IDs, counts, and reason codes as operator evidence. It does not include document bodies.

```sh
docker compose run --rm migrate python manage.py inventory_document_migration --workspace <workspace-uuid>
```

An inventory `simple_candidate` is a shape classification, not import approval. Deferred documents stay in the legacy store. Import a referenced source before a target that reuses its fragments.

### Preview and copy one eligible document

```sh
docker compose run --rm migrate python manage.py preview_document_migration --workspace <workspace-uuid> --document <document-uuid>
docker compose run --rm migrate python manage.py import_document_migration --workspace <workspace-uuid> --document <document-uuid> --base-commit <preview-base-commit> --plan-sha256 <preview-plan-sha256> --actor <tenant-operator-uuid> --apply
```

Review `eligible`, `blockers`, paths and SHA-256 digests, source revision IDs, referenced fragments, and attachment and key counts. Preview does not write Git or return document bodies. Import binds to that exact source plan and repository base; if either changes, preview again. Record the accepted commit and import result.

`imported` or `already_present` with `indexed: true` confirms a verified copy, **not** authority handoff. An interrupted index can be completed by retrying the same still-valid plan without making a second content commit. Investigate `index_pending`, `verification_pending`, `source_changed`, or `blocked` before proceeding. The authorized migration-status route reports copy and reader-scoped shadow-rendering parity plus explicit handoff blockers; `in_sync` alone is not cutover approval.

### Guarded rollback

```sh
docker compose run --rm migrate python manage.py rollback_document_migration --workspace <workspace-uuid> --document <document-uuid> --expected-commit <current-accepted-commit> --actor <tenant-operator-uuid> --apply
```

Rollback makes a new audited commit removing only unchanged copied files. It preserves Git history, legacy revisions, managed files, and publications. Roll back dependent targets before their reused sources. A changed file, stale accepted commit, or incoming link/include blocks rollback; stop and reconcile rather than resetting managed Git history.

### What remains in the legacy store

The first wave supports eligible ordered sections, bounded same-workspace live or pinned leaf reuse, valid structured topics, portable taxonomy selections, supported same-workspace entity mentions, ordinary attachment references, and reader-scoped field-key bindings. Stable document and block IDs are preserved. Managed-file bytes and resolved or secret key values do not enter Git.

Templates and enrollments, publication-bearing documents, primary-file chains, cross-workspace reuse, pinned owned sections, non-leaf reuse, content-expanding keys, unsupported relationships, and invalid or archived records are explicit deferrals. `0.9.7` is planned for file, publication, export, portal, and repository-inclusive recovery parity. Any authority transition or legacy-write retirement needs separate evidence across all dependent paths.

See the [Roadmap](Roadmap) for milestone status. No GitHub organization or hosted repository is required for this local managed-Git copy.
