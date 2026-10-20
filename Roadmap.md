# TekDocs Roadmap

## Current release checkpoint — October 19, 2026

The released application is **0.9.8**, commit
`05abb130625ae875c58253e309ba6821ee89ed66`. Release images and signed provenance
were verified, and the operator completed production deployment and document/asset
smoke checks. See [Release record](Release-record) for scope and remaining limits.
The legacy-to-Git authority handoff remains a separate decision.

The dated entries below are historical implementation checkpoints. Their version
numbers, “next” steps and local/unpublished labels describe those checkpoints, not
the current release status. Use the repository's release-operations record for
current validation and the engineering roadmap for subsequent work.

TekDocs remains in active pre-1.0 development. Milestones are intentionally narrow; implementation, authorization, migration, browser, Docker, backup, and upgrade evidence must agree before a slice closes.

## Documentation composition

| Milestone | Scope |
|---|---|
| `0.8.11` | Complete — block-native document schema and API, including migration of existing one-primary-block documents without changing rendered content. |
| `0.8.12` | Complete — block-first document editor with ordered insertion, editing, copy, live reuse, pinned reuse, detach, and mixed block types. |
| `0.8.13` | Complete — permission-aware MSP/client block and document library, client-context discovery, entity search, document relationships, and the contextual right rail. |
| `0.8.14` | Complete — versioned client templates with copy/live/pinned placement rules, provenance, rollout previews, conflict handling, and controlled backfill. |
| `0.8.15` | Complete — public remote document sources with Markdown/HTML ingestion, monitored changes, diffs, approval, SSRF controls, and retained source evidence. |

See [Documentation composition backlog](Documentation-Composition-Backlog) for the target behavior and security boundaries.

## File and rendering work

| Milestone | Scope |
|---|---|
| `0.8.16` | Complete — document files and PDF.js inline viewing with quarantine, permission, accessibility, and hostile-file boundaries. |
| `0.8.17` | Complete — Markdown, sanitized HTML, PDF, and DOCX exports with deterministic STATIC behavior and audit events. |
| `0.8.18` | Complete — local, strict Mermaid rendering with sanitized SVG, deterministic source retention, bundle limits, and accessible source fallbacks. |
| `0.8.19` | Complete — document-first reading and authoring correction, invisible content identity, contextual insertion and editing, responsive accessibility, and production-image closeout. |
| `0.8.20` | Complete — previewed, transactional restructuring of legacy single-region documents into semantic sections with dependency refusal, immutable history, authorization, and recovery evidence. |
| `0.8.21` | Complete — file-backed document creation, immutable primary-file versions, and local PDF.js navigation, zoom, search, accessible text, and download fallback. |
| `0.8.22` | Complete — exact-revision portable export bundles, authorized attachment inclusion, export manifests, and DOCX/Google Docs fidelity guidance. |
| `0.8.23` | Complete — hostile-input, authorization, accessibility, browser, scale, upgrade, backup/restore, and production-image stabilization for files and exports. |
| `0.8.24` | Complete — deterministic, sanitized graphical Mermaid artifacts for exact-revision HTML, PDF, DOCX, portable ZIP, and immutable STATIC output, with accessible source fallback. |

## Indirect document keys

| Milestone | Scope |
|---|---|
| `0.8.37` | Complete — permission-aware live field-key resolution with explicit unresolved and withheld markers. |
| `0.8.38` | Complete — document-local binding declaration, authoring insertion, resolution reports, where-used discovery, and Workspace isolation. |
| `0.8.39` | Complete — atomic publish/export field freeze, canonical provenance records, and exact-revision content keys. |
| `0.8.40` | Complete — placement-level audience profiles under ADR 0090, with authoring previews, publication-time isolation, and a production-image upgrade rehearsal from `0.8.39`. |
| `0.8.41` | Complete — truthful Overview and navigation, Workspace file and certificate views, supplier-catalog discovery, document deep links, and permission-filtered global search. |
| `0.8.42` | Complete — document ownership and health, reminders and activity, full-content faceted search, collections and tags, and assigned review decisions. |

## Version 1 transition

`0.9.0` closed the prior database-first milestone and established the migration baseline. The `0.9.x` series is moving authored Markdown and portable metadata into managed local Git repositories while PostgreSQL retains permissions, workflows, publications, audit, and operational records.

| Checkpoint | Scope |
|---|---|
| `0.9.1`–`0.9.5` | Local workspace repositories, portable content profile and index, reusable fragments, operational context, and managed repository authoring. The legacy database editor remains separate. |
| `0.9.6` | Local acceptance passed for read-only legacy inventory, deterministic first-wave copy with explicit deferrals, reader-scoped shadow parity, retry, and guarded rollback. Legacy reads and writes remain authoritative. See [Imports and migration](Imports-and-migration). This checkpoint is not a production deployment or authority handoff. |
| `0.9.7` | Planned: publication and file parity, exports and portal behavior, repository-inclusive encrypted recovery, and authority-transition readiness after dependent paths pass. |
| `0.9.8` | Planned: interface, technician, security, browser, accessibility, performance, image, upgrade, and recovery acceptance. |
| `1.0.0` | Planned: freeze supported repository/frontmatter and Git revision contracts, migration path, and compatibility boundary. |

TekDocs has not had an independent human security assessment. The final candidate still requires its stated automated security and operational acceptance; this roadmap does not claim deployment or independent certification.
