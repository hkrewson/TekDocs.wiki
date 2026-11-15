# Diagram migration development

This historical record describes the bounded diagram-bearing migration slice
completed after content-key migration during 0.9.16. Local validation and
both source reviews passed, including all 33 diagram cases, 781 frontend tests
and four real-browser/server journeys. Runtime `5b7a9314` passed Build, CodeQL
and Extended validation, including fresh/0.8.46 migration and independent
encrypted recovery of diagram revisions, signed graphics, file versions and PDFs.
The bounded development slice is complete. This page does not claim that a live
production migration was performed.

Canonical Mermaid source remains editable and retains its earlier revisions.
Migrating supported documents preserves signed publications, retained SVG/PNG,
PDFs and every managed-file version. Current accepted Git source, including
supported reused content, can produce a new internal signed publication with
source, renderer and graphic checksum evidence. Downloads includes retained
SVG/PNG through the existing authorized file links.

Missing or altered retained graphics block migration and rollback. Missing or
failed required rendering blocks a new publication before it creates retained
rows or files. Older signed output keeps its original bytes even after source
edits, corrections, withdrawal or renderer unavailability. Group and Workspace
boundaries continue to apply to reused sections.

Rollback appends accepted Git source to the original block while keeping earlier
revisions and publications. Fresh/upgraded migration and independent encrypted
recovery must compare actual revisions, signed graphics, file versions, control
events, Git objects and PDFs. The development record owns those results.

General cross-Workspace reuse, portal delivery and final 1.0 acceptance remain
separate. See [Documentation](Documentation) and [Content-key migration](Content-key-migration).
