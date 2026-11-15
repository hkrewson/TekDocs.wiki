# Content-key migration development

This is the historical development record for the content-key continuation of
#105/#106, completed during 0.9.16 and published with the 1.0 manual. Both source-review axes, 496 combined backend
cases and three browser journeys passed. Exact runtime `781f1ad` passed Build,
CodeQL and Extended validation, including fresh/0.8.46 migration and independent
encrypted recovery of retained signed publications, PDFs and file versions.
The bounded development slice is complete; this page does not claim that a live
production migration was performed.

A content key substitutes the permitted body of a reusable block. Nested keys
resolve using the consuming document's bindings and permissions. Content keys
continue to use the current source body; existing pinned placements retain their
selected revisions. Migrating a source requires its complete live consumer group,
including configured block bindings that are currently unused.

Git-backed readers use current accepted and indexed fragment bytes. They show
an explicit unavailable marker when a source cannot be used. Publishing refuses
missing, stale, denied or invalid dependencies. It freezes permitted substitutions,
record cards, owned files and a PDF into a signed snapshot. Later source edits
affect live readers and future publications while earlier signed output remains
unchanged.
Current editable exports use the same Git substitution bytes. Existing signed
publication downloads keep their retained bytes. An unsupported older evidence
format cannot silently create an unverifiable content snapshot.

Bindings stay read-only under Git authority. Grouped rollback restores current
Git body edits to their original owners before checking consumers. Existing signed
publications, PDFs and file versions remain in custody. The acceptance journey
also requires independent fresh/upgraded migration and encrypted backup/recovery
verification, with exact retained-byte comparison.

General cross-Workspace content-key reuse, client delivery and diagrams remain
separate work. See [Documentation](Documentation) and
[Field-key migration](Field-key-migration) for the earlier boundary.
