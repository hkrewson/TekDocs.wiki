# TekDocs Roadmap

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
