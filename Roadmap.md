# TekDocs Roadmap

## 1.0 released — November 14, 2026

TekDocs 1.0.0 is published from exact application commit `8badd87d`. Its complete
hosted release lane, human accessibility walkthrough, risk decisions, source
reviews, production images, attestations, application tag and receipt are recorded
in the [release record](Release-record).

The 1.0 compatibility boundary is a clean Git-backed start. Selected existing
documents were copied and recreated manually; upgrade does not automatically
transfer their identities, history, references, permissions or publication
authority. All six remaining automatic legacy-migration shapes are optional
future work. Existing data, repositories, files, publications and volumes remain
preserved. Production deployment remains a separate operator decision.

## Next engineering priority — December 13, 2026

Post-quantum application signing is the next priority. The
[TD-PQ-001 implementation plan](https://github.com/hkrewson/TekDocs/blob/main/planning/post-quantum-signing.md)
sequences compatible historical verification, recoverable signing-key custody,
new signature issuance and mixed-history recovery before release acceptance.
Existing signatures and retained files remain unchanged; old backups must remain
restorable. This is planned work, not a completed post-quantum capability or a
claim about TLS, SSH or external-provider cryptography. Remaining maintenance
validation and interface acceptance stay open.

The [slice 1 evidence](https://github.com/hkrewson/TekDocs/blob/main/planning/post-quantum-slice-1.md)
records passing ML-DSA-65 probes in the existing local ARM64 services. The
[maintained CMS adapter](https://github.com/hkrewson/TekDocs/blob/main/planning/post-quantum-cms-adapter.md)
uses pyHanko with required Ed25519 and ML-DSA-65 signatures. Slice 1 is complete:
local compatibility/recovery checks and all 49 executed jobs in
[hosted run 49213292690](https://github.com/hkrewson/TekDocs/actions/runs/49213292690)
passed, including AMD64 production, image scans, upgrades and backup recovery.
Django 5.2.20 resolves the nine dependency advisories. Existing application signing
and backup formats remain unchanged; post-quantum issuance is not enabled.
Slice 2 is the historical verification boundary and compatibility-fixture matrix.
Its [implementation and evidence](https://github.com/hkrewson/TekDocs/blob/main/planning/post-quantum-slice-2.md)
centralize verification and freeze 21 historical signature profiles. Slice 2 is
complete: local Docker validation and all 49 executed jobs in
[run 49996551415](https://github.com/hkrewson/TekDocs/actions/runs/49996551415) pass on `b19bdcc9`, including exact production/AMD64,
supported upgrades and backup recovery. The reproduced Mailpit scan blocker is
fixed; all four image scans pass. No new issuance or backup format is introduced.
Key registry/custody and mixed-history recovery remain later gates; six separate
frontend development-dependency alerts remain maintenance work.

## Previous post-1.0 interface priority

The prior priority was the end-to-end interface rework: inventory routes and representative task
journeys, agree a simpler navigation model and interaction principles, then review
a small set of complete workflow prototypes before broad implementation. The goal
is less unnecessary prose, clearer controls and forms, fewer avoidable steps and a
distinct TekDocs visual identity while preserving authorization, accessibility,
deep links, conflict handling and recovery behavior.

The [engineering rework plan](https://github.com/hkrewson/TekDocs/blob/main/planning/post-1.0-interface-rework.md)
defines the delivery approach. No redesign implementation or production change is
authorized by this roadmap statement.

## Historical checkpoints

The dated entries below are historical implementation checkpoints. Their version
numbers, “next” steps and local/unpublished labels describe those checkpoints at
the time; they do not override the current 1.0 release record above.

## Current planning checkpoint — 2026-09-10

The live [1.0 milestone](https://github.com/hkrewson/TekDocs/milestone/1) includes work performed after the numbered milestones below while the application remains at `0.8.46`. Open issues describe remaining acceptance/closeout obligations; some already have substantial implementation. Use [the reconciled delivery plan](https://github.com/hkrewson/TekDocs/issues/75) for the dated issue inventory and the next recurring-invoice work.

Recurring invoicing now has an internal calendar, approved-term enrollment, and atomic draft/period-claim foundation under the current `0.8.46` version. Monthly, quarterly, and annual periods retain their original anchors; duplicate requests reuse the existing draft. Client sell terms are explicitly approved, source changes require review, and partial periods remain blocked. The operator API now supports source review, enrollment, schedule retrieval, signed period preview, and atomic apply with current authorization and retry protection. Paginated schedule and due-period discovery now support the localized operator review/apply screen for already enrolled schedules, including existing-invoice links, blocked periods, preview expiry, and safe retries. The enrollment form now supports searchable eligible sources, separate explicit client sell terms, source date bounds, tax selection, and renewed approval after stale/failed review. Shared invoice input validation now rejects non-object write bodies without a server error; recurring writes use the same guard. All recurring API routes are now included in the central permission-test inventory. The isolated live Chromium enrollment-to-draft journey now verifies explicit sell terms, reload and retained-invoice discovery through the real application, followed by independent PostgreSQL checks of the schedule, claim and unissued draft. The dedicated recurring backup/restore rehearsal now verifies exact retained billing records, forced RLS and client isolation, protected history, safe fresh-review retries, and month-end continuation in a separate restored stack. It is included in the release and extended recovery gates. An audited stop API now prevents future generation while retaining terms, drafts and period claims. Operator stop controls now require a reason and confirmation, clear old previews, reconcile uncertain responses through status checks or safe retries, and retain existing-invoice navigation. The real-backend stop/reload journey verifies retained invoices and the audit reason. Stop-specific backup/restore evidence is the next bounded slice; see [the lifecycle continuation](https://github.com/hkrewson/TekDocs/issues/76) for acceptance and the verified local checkpoint. Amendments and final release validation remain open. This is not yet a supported recurring-invoice feature.

A catalog bug fix at `0.8.46` keeps Add model usable when no matching specification template exists. The form explains the required template and offers Cancel instead of crashing; the operator can then create a template under Specification templates.

The following MSP documentation workflow candidates have detailed scenarios, dependencies, acceptance criteria, delivery splits, and open decisions. They are not automatically 1.0 requirements. Priority is the operational brief, executable procedures, then portfolio overview; technician pilots will inform promotion.

- [Client operational brief](https://github.com/hkrewson/TekDocs/issues/67)
- [Executable procedures and checklists](https://github.com/hkrewson/TekDocs/issues/68)
- [Authorized MSP portfolio overview](https://github.com/hkrewson/TekDocs/issues/69)
- [Business-service and recovery catalog](https://github.com/hkrewson/TekDocs/issues/70)
- [Documentation feedback and correction loop](https://github.com/hkrewson/TekDocs/issues/71)
- [Flexible structured record layouts](https://github.com/hkrewson/TekDocs/issues/72)
- [Client onboarding and offboarding lifecycle](https://github.com/hkrewson/TekDocs/issues/73)
- [Emergency operational documentation package](https://github.com/hkrewson/TekDocs/issues/74)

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

## Invoicing

TekDocs is bringing the invoice programme forward before public beta. It remains deliberately narrower than general accounting: no payment processing, automatic tax determination, currency conversion, ledger, expenses, trips, or quotes.

| Milestone | Scope |
|---|---|
| `0.8.43` | In progress — issuer billing identity, supported currencies and minor units, exact commercial rounding, immutable versioned tax rates, and property-based reconciliation. No invoices exist yet. |
| `0.8.44` | Draft invoices with snapshotted lines sourced from products, service rates, or contract costs. |
| `0.8.45` | One-way issue, transactional gapless numbering, database immutability, signatures, and retained PDFs. |
| `0.8.46` | Email/download delivery and own-organization client-portal access with cross-client disclosure protection. |
| `0.8.47` | Idempotent recurring draft generation from contract costs, including separate catch-up periods and operator review. |
| `0.8.48` | Void-before-delivery and immutable issued credit notes for corrections. |

## Public beta

`0.9.0` freezes the invoicing contract and begins public-beta stabilization: arithmetic recurrence, production install and update evidence, upgrade and recovery rehearsal, authorization, performance, accessibility, operator documentation, and resolution of release-blocking findings. Recording and allocating payments remains a later accounts-receivable extension. A human third-party security review remains required before 1.0.


## Required pre-1.0 responsive data layouts

[Responsive layouts and record navigation (#77)](https://github.com/hkrewson/TekDocs/issues/77) extends #60, with phased work in #78–#87 and coordination with #40/#39. The additive Assets summary collection is the first implementation slice; the visible Assets redesign, personal preferences and remaining surfaces are still pending. Version remains 0.8.46. Existing recurring-invoice, security, recovery and release obligations remain open. See the repository `planning/responsive-layouts` inventory and evidence records for actual completion; no deployment or publication is implied.

The responsive-layout navigation foundation implements the data router and shared unsaved-edit guard through Assets (#88), derives organization routes from the existing capability registry, and separates successful hardware saves from history-read failures. List/drawer/full-record layout replacement, personal collection preferences and later surface migrations remain open. Verified with `make check` (459 frontend tests), 27 focused browser checks across three engines and the live browser-to-PostgreSQL rehearsal. See `planning/responsive-layouts/navigation-foundation.md` for scope and evidence. Version remains 0.8.46; no deployment is implied.

Personal collection preferences now have an Assets API and browser-client foundation (#87): per-installation/user choices across workspaces, permission-filtered columns, 25/50/100 page sizes, reset, forced RLS, and migration/restore coverage. The column chooser and visible Assets list/drawer/record replacement remain open. See `planning/responsive-layouts/personal-preferences.md` and `progress.md` for verified scope. Version remains 0.8.46; this local Wiki update is not published.

Assets now has the first visible responsive reference layout (#79): bounded table/mobile rows, personal columns and paging, quick preview, URL-addressed record sections and deferred history. The old split list/detail and lifecycle panel below the collection are removed. Verified by `make check` (468 frontend tests), 60 browser checks across Chromium/Firefox/WebKit and the isolated live Django/PostgreSQL rehearsal. See `planning/responsive-layouts/assets-layout.md` for URLs, failure handling, reproduced regressions and remaining preview-assignment/site-picker/acceptance work. Phase 1/2 and the epic remain open; Contracts/Networks and later migrations are pending. Version remains 0.8.46. This Wiki checkpoint is local and unpublished.

The Assets preview now supports focused hardware assignment (#79), with mutually exclusive status/assignment editing, consistent site/location choices, preserved failed drafts and guarded navigation. Verified with `make check` (473 frontend tests), 78 browser checks across three engines and the isolated browser-to-Django-to-PostgreSQL assignment journey. See the preview-assignment checkpoint in `planning/responsive-layouts/assets-layout.md` and `progress.md`. Site filtering UI, software history, shared record-section extraction and broader acceptance remain open. Version remains 0.8.46; this scoped Wiki update is local and unpublished.

Assets now includes a searchable, paginated Site filter (#79/#86), named URL conditions and removable labels that wrap on narrow screens. Choices include only site identities already used by authorized active assets in the current workspace. This also corrects an existing query bug that silently applied Unassigned when no assignment filter was chosen. The Overview route is loaded on demand to retain the existing startup budget. See `planning/responsive-layouts/asset-site-filter.md` and `progress.md` for API boundaries, regression coverage and final verification evidence. Phase 1/2, software history, shared record sections, broader acceptance and later migrations remain open. Version remains 0.8.46; this scoped Wiki checkpoint is local and unpublished.

Site-filter verification passed: `make check` (475 frontend tests), 96 focused browser checks across three engines and six widths, eight collection API checks, the nine-case focused permission/query matrix, and the isolated live browser/database rehearsal. The full evidence and remaining acceptance work are recorded in the repository progress checkpoint.

Assets now consumes shared record headers and section navigation (#78/#79): URL links, the mobile Sections selector, heading focus and list-return navigation state are reusable for Contracts/Networks. The existing dirty-form guard remains authoritative. See `planning/responsive-layouts/record-navigation.md` and `progress.md` for the consumer contract and verification. Reuse validation through Contracts/Networks, software history, expanded accessibility/technician acceptance and later surface migrations remain open. Version remains 0.8.46; this scoped Wiki checkpoint is local and unpublished.

Shared-navigation verification passed: `make check`, focused navigation/Assets component checks, 96 maintained browser checks across three engines and six widths, and the isolated live browser/database rehearsal. Evidence and remaining phase acceptance are recorded in the repository progress checkpoint.

Software asset History now displays actual record-specific audit events (#79/#86), loaded on demand with 25-event pages and URL paging state. Activity permissions remain authoritative; denied/failed reads are distinct from empty history and can be retried explicitly. No historical installation values are invented or metadata exposed. Existing activity consumers retain their defaults; the additive entity filter and supported queries are documented in OpenAPI. See `planning/responsive-layouts/software-history.md` and `progress.md` for the boundaries and verification. Contracts/Networks and broader phase acceptance remain open. Version remains 0.8.46; this scoped Wiki update is local and unpublished.

Software-history verification passed: `make check` (480 frontend tests), final backend lint/type/schema and scoped activity API checks, 114 browser checks across three engines and six widths, and the isolated live browser/database rehearsal. The API also rejects an explicitly blank record filter instead of treating it as workspace-wide activity. The evidence and remaining acceptance work are recorded in the repository progress checkpoint.

Assets now uses a full record drawer (#79), following user validation that the former quick preview duplicated the row. This explicitly supersedes the short-preview/no-tabs rule: names open Overview, with Specifications, Network/Installation, authorized Related and History available in the same drawer. Section editing and unsaved-change protection are shared with the optional full page; the row-level Open record link is removed. Open in full page retains the selected section. See `planning/responsive-layouts/asset-record-drawer.md` and `progress.md` for the revised contract, evidence and remaining acceptance. Version stays 0.8.46. Local test-instance refresh is authorized; this Wiki update remains local and unpublished.

Full-record drawer project/browser verification passed: `make check` (480 frontend tests), final lint/type/build, and all 117 focused browser checks across three engines and six widths. The local Wiki clone predates several manifest pages, so full-checkout Wiki validation remains blocked by those pre-existing omissions; the repository Wiki manifest/contextual-topic contract passes. Live and local-refresh evidence are recorded in the repository progress checkpoint.

The full-record drawer checkpoint is committed as `11fd606`. The isolated live browser/database rehearsal passed, including drawer edits and independent persistence checks. The authorized local instance was rebuilt and verified healthy on port 3200, serving the new frontend at version 0.8.46; existing volumes were retained. No production deployment or Wiki publication was performed.

A reproduced Assets refresh defect is corrected at 0.8.46: the `/assets` application route collided with the physical bundle directory, generating an absolute redirect to internal port 8080. Both route spellings now serve the app directly, and Nginx-generated redirects retain the public origin through relative locations. A real frontend-image regression gate covers local/proxy headers, caching and missing chunks. See `planning/responsive-layouts/frontend-routing.md` and the repository progress record for verification, cached-redirect recovery and production rollout boundaries. This Wiki note remains unpublished.

The asset drawer now dismisses through backdrop clicks or Escape, with unsaved-edit protection retained. The Close button is removed; the full-screen mobile header uses a Back to assets link, and initial focus moves to the heading. Internal clicks and drag-out gestures do not dismiss the drawer. See the repository drawer contract and progress checkpoint for verification. Version remains 0.8.46; this Wiki note is local and unpublished.

Backdrop dismissal is committed as `56c5579`: `make check`, all 120 focused browser checks, and the isolated live browser/database rehearsal pass. The authorized local frontend rebuild completed and readiness reports healthy services at 0.8.46. Existing data volumes were retained. Production and Wiki publication remain unchanged.

## Pre-1.0 Contracts responsive migration — 2026-09-13

Phase 3 (#80) is now in progress: Contracts replaces its split collection/detail panels with bounded responsive rows and a full record drawer. Overview, Costs, permitted Related links and actual History have direct URL state; outside dismissal and failed edits use the shared guard. Personal contract columns and paging reuse the existing preferences model. Summary requests omit all costs, while legacy API consumers retain their existing projection. Cost visibility and the existing financial relationship permission remain authoritative. See `planning/responsive-layouts/contracts-layout.md` and `progress.md` for architecture, test evidence and follow-up. Networks is next and remains unmigrated; broader phase/technician/release gates remain open. Version remains 0.8.46. This Wiki checkpoint is local and unpublished.

Contracts verification is complete: `make check` (481 frontend tests and production build), the commercial/API/RLS/migration gate, 123 focused browser checks, and the real browser/database journey pass. The local app has been rebuilt with preserved volumes and reports healthy at version 0.8.46. Networks and broader pre-1.0 acceptance remain open. Detailed evidence and reproduced test synchronization issues are retained in `planning/responsive-layouts/progress.md`.

## Pre-1.0 simplified Networks migration — 2026-09-13

The supported Networks collection now follows the full drawer pattern: bounded server search/filter/order, personal columns and paging, Overview/History, protected inline edits and optional topology. The server continues to calculate gateways and validate ranges/overlaps. Selected detail reads and summary queries are additive and reflected in permission inventory/OpenAPI. See `planning/responsive-layouts/networks-layout.md` and `progress.md` for verification and the remaining network object-surface inventory. Phase 3 remains open; the currently unmounted legacy network object interfaces still need explicit disposition and child-record layouts. Version stays 0.8.46. This Wiki checkpoint is local and unpublished.

The visible Networks checkpoint passes `make check` (481 component tests and production bundle checks), 27 focused browser scenarios, and the real browser/database journey. The local app is refreshed, retains existing volumes and reports healthy on 0.8.46. Detailed network regression completion and test-harness reproductions are recorded in the repository progress notes.

The full `make test-network-validation` gate also passed, including network stabilization, authorization/IDOR, runtime RLS, migration checks and a second 481-test frontend pass. This completes the bounded simplified Networks checkpoint; advanced network object layouts and overall Phase 3 acceptance remain open.

## Pre-1.0 network child addresses — 2026-09-13

The supported Networks drawer/page now includes an Addresses section with a bounded
parent-scoped collection, search/status filters, personal columns and paging, direct
child selection and focused create/edit forms. It stays inside the current record
surface and preserves existing assignment/interface links during ordinary edits.
See `planning/responsive-layouts/network-addresses.md` and `progress.md` for query
compatibility, permission boundaries, verification and follow-up. Other network
object layouts and Phase 3 acceptance remain open. Version remains 0.8.46; this
Wiki checkpoint is local and unpublished.

Address checkpoint verification is complete: general checks, 485 component tests,
54 layout browser checks plus 27 repeated child checks after the cancellation fix,
the full network validation gate, and the isolated live browser/database journey
pass. The local app is rebuilt and healthy at 0.8.46 with existing data retained.
The live rehearsal also fixed an existing PostgreSQL address-update lock failure;
regression coverage preserves parent and hardware assignment during edits. Detailed
reproductions and final evidence are retained in the repository progress record.

## Pre-1.0 parent Wireless records — 2026-09-13

Networks now includes a Wireless section for parent-associated SSIDs, with bounded
search/status filtering, personal columns/paging, direct selected-record URLs and
focused editing inside the same drawer. Addresses and Wireless share the child-list
foundation. Ordinary edits preserve existing site, VLAN and subnet associations.
See `planning/responsive-layouts/network-wireless.md` and `progress.md` for contracts,
verification and the reproduced PostgreSQL lock fix. Workspace-wide/unassigned
wireless discovery and other network object surfaces remain open in Phase 3.
Version stays 0.8.46; this Wiki checkpoint is local and unpublished.

Wireless checkpoint verification is complete: `make check`, all 490 component tests,
78 maintained-browser checks, the complete network validation gate and the live
browser-to-Django-to-PostgreSQL creation/update/refresh journey pass. The local app
is rebuilt and healthy at 0.8.46 with existing data preserved. This completes only
the parent Wireless slice; broader Phase 3 and pre-1.0 acceptance remain open.

### Pre-1.0 workspace Wireless register follow-up (2026-09-13)

Phase 3 #80 adds Networks → Wireless for all authorized workspace SSIDs, including
unassigned records. The complete record opens over the list with Overview/History,
optional full-page URLs, shared dirty-form protection, association filtering, network
columns and personal preferences. The parent network's Wireless section remains
available. Implementation and verification are tracked in the main repository at
`planning/responsive-layouts/wireless-register.md` and `progress.md`. Association
editing, other network object surfaces and technician/release acceptance remain open.
Version remains 0.8.46; this local Wiki update does not publish or close #60/#75.

### Pre-1.0 Wireless parent assignment follow-up (2026-09-13)

Wireless records now have a focused Change parent network section with bounded
search, paging, explicit removal and guarded edits. Moves out of a parent collection
return to that collection, while the workspace register keeps its drawer and explains
changed filter matches. Existing site/VLAN associations are preserved. Main repository
notes and final evidence: `planning/responsive-layouts/wireless-parent-assignment.md`
and `progress.md`. Site/VLAN editing, other network surfaces and Phase 3 acceptance
remain open. Version stays 0.8.46; this Wiki update remains local and unpublished.

Parent assignment verification is complete: make check (500 component tests), 126
maintained-browser checks, the full network validation gate and the live attach/
remove/refresh journey pass. Fixed a reproduced post-save drawer reopening race.
Local runtime is rebuilt and healthy at 0.8.46 with data preserved. This completes
only parent assignment; site/VLAN editing and broader Phase 3 acceptance remain open.

### Pre-1.0 VLAN and VRF registers (2026-09-13)

Phase 3 #80 adds Networks → VLANs / VRFs with bounded search/sorting, personal columns,
complete record drawers, Overview/History and guarded create/edit workflows. Existing
collection APIs gain compatible query/summary parameters; detail/domain rules remain
authoritative. Notes and executed evidence are tracked in the main repository at
`planning/responsive-layouts/addressing-registers.md` and `progress.md`. Related subnet
navigation, other network records and technician/release acceptance remain open.
Version stays 0.8.46; this Wiki checkpoint is local and unpublished.

VLAN/VRF verification: `make check` passes (506 component tests); live create/edit/refresh
and independent PostgreSQL assertions pass. Local rebuild reports 0.8.46 ready with
existing data retained. All new browser scenarios pass across three engines. An
existing WebKit wireless Escape-after-save case failed once and passed ten unchanged
focused repeats; its unconfirmed intermittent cause remains tracked in the main
completion inventory. Full network validation and WebKit confirmation results are
recorded there as they finish. This does not close Phase 3 or release acceptance.

Final checkpoint gates pass: `make test-network-validation`, `make check` and the live
PostgreSQL journey. All 60 WebKit confirmation cases pass; 180 distinct network and
addressing browser cases passed across executed runs, with the initial intermittent
wireless failure retained in the evidence. Local readiness remains 0.8.46.

### Pre-1.0 associated VLAN/VRF networks (2026-09-13)

Phase 3 #80 now includes lazy Networks sections within VLAN/VRF drawers and full pages.
Compact lists search and page over exact authorized associations. Network links use
the existing full record page; browser Back restores the parent section and query.
Additive API filters use parent entity identities, not matching VLAN numbers. Domain
rules and version 0.8.46 remain unchanged. Main-repository implementation notes and
progress inventory retain verification evidence. Other network surfaces, wireless
site/VLAN editing and technician/release acceptance remain open. Local/unpublished.

Associated-network checks pass: 509 components, 90 addressing browser scenarios plus
36 expanded long-name/zoom checks, and the complete live PostgreSQL journey. Local
runtime is rebuilt and ready at 0.8.46 with existing data retained. Initial test-image,
type/lint and browser-crash observations plus their corrected/repeated runs remain
recorded in the main progress inventory. Broad network gate status follows there.

Final associated-network checkpoint: the full network validation gate exits 0,
including permission/RLS, migrations, high-volume stabilization and 509 components.
Full check, browser and live PostgreSQL gates pass. This bounded checkpoint is
complete and locally available at 0.8.46; Phase 3 and release acceptance remain open.

### Pre-1.0 wireless site/VLAN assignment

Phase 3 #80 adds focused site/VLAN lookup, assignment and removal to both wireless
record surfaces. A new bounded network-choice API preserves legacy consumers; partial
updates keep unrelated settings. Shared guard cleanup is synchronized with rendered
editors after reproducing post-save dirty confirmation. Implementation notes and
executed verification are tracked in the main responsive-layout inventory. Version
remains 0.8.46; devices/racks/interfaces/DNS/circuits and Phase 3 acceptance remain open.

Wireless assignment verification: final make check passes (513 components), live
site/VLAN assignment/removal/refresh through PostgreSQL passes, and 30 unchanged
post-save dismissal repeats pass across three engines after the shared guard fix.
Broad browser/network gates and local rebuild results are retained in the main
progress inventory. No version or domain-data migration is introduced.

Final wireless-assignment verification passes: make check (513 components), 225
network/asset/contract browser cases, 30 dismissal repetitions and the live PostgreSQL
journey. Network validation completed in recorded segments after correcting the route
permission inventory: unaffected API/RLS/migration cases, full permission matrix rerun,
then high-volume and frontend stages. Local 0.8.46 is healthy with user data retained.
This closes only site/VLAN assignment and its reproduced guard issue; Phase 3 remains
open for other network surfaces and technician/release acceptance.

### Devices/racks collection prerequisite (local, unpublished)

Phase 3 (#80, extending #60/#75) now has full-collection device/rack search,
site/status/role/rack filters, deterministic ordering, and independent detail
clients. Rack lists compute occupant counts without loading device records.
Asset-name search respects asset visibility. Existing routes/defaults remain
compatible at 0.8.46. This checkpoint prepares the registers; the rack/device
drawer layouts, preferences and technician acceptance remain open. Verification
outcomes are recorded in the repository responsive-layout progress inventory.

Device/rack prerequisite verification is complete: make check and the full
network-validation gate pass, including 514 frontend tests, policy/isolation,
migration and high-volume checks. Local 0.8.46 was rebuilt successfully with
existing data retained. The visible rack/device migration is still pending.

### Rack register and complete drawer (local, unpublished)

Phase 3 (#80) now includes the Racks view, personal columns, server-wide search,
status filters and paging. Records open full Overview/Devices/History drawers,
with bounded site/location editing and protected drafts. Installed devices load
on demand and open within the same drawer. Existing placement/capacity rules
and permissions remain authoritative. Version remains 0.8.46. Execution evidence
is recorded in the repository responsive-layout progress inventory; standalone
devices/interfaces, DNS, circuits and technician/release acceptance stay open.

Rack checkpoint verification completed September 14: make check and full network
validation pass (519 frontend tests), all 120 rack/addressing browser scenarios
pass, and the 30 rack cases also pass after mobile-density refinement. The live
PostgreSQL workflow independently verifies rack site/location/status/audit retention.
Local 0.8.46 includes the final layout, with existing data/volumes preserved. Phase 3
and the remaining device/interface/network migrations remain open.

### Devices register and core editing (local, unpublished)

Phase 3 (#80) adds the Devices view with personal columns, server-wide search,
status/role filters and full Overview/Placement/History drawers. Creation selects
an authorized unlinked hardware asset; ordinary and placement edits use separate
partial writes and retain failed drafts. Rack child details link to the full device
record. Existing permissions, asset bindings and rack capacity/overlap rules remain
authoritative. Interfaces, relationship/binding workflows, DNS/circuits and phase
acceptance remain open. Version stays 0.8.46; verification is recorded in the
repository responsive-layout progress inventory.

Device checkpoint verification: main checks pass (524 frontend tests), all 60
device/rack browser cases pass across the three maintained browsers, and the live
PostgreSQL workflow verifies status, hardware identity, rack placement and audit
history. The local application is rebuilt and healthy at 0.8.46. The full network
gate outcome is recorded in the repository progress log. The repository Wiki
manifest/help contract passes; this separate checkout lacks older manifest pages,
so full-checkout validation remains outstanding. This update is unpublished.

### Device interfaces (local, unpublished)

Phase 3 (#80) adds searchable, paged Interfaces inside device drawers, with personal
columns, kind/status filters, direct child URLs and focused create/edit forms.
Parent identity is preserved in ordinary edits; failed writes retain drafts.
IP/MAC children, reassignment and device relationship/binding workflows remain open.
Version stays 0.8.46. Verification and next-step notes are in the repository
responsive-layout inventory and device-interfaces.md. The existing incomplete Wiki
checkout limitation is unchanged; this Roadmap update is unpublished.

Interface checkpoint verification: main checks pass with 529 frontend tests, and
the live PostgreSQL journey verifies exact device binding, status, description
and audit retention. The local 0.8.46 application is rebuilt and healthy. Final
maintained-browser and full network-gate evidence is recorded in the repository
progress log. IP/MAC children and wider phase acceptance remain open.

Final interface verification: all 87 interface/device/address browser cases pass
across Chromium/Firefox/WebKit, and full network validation passes including
migration, permission/isolation, high-volume and 529 frontend tests. Local rebuild
and live database persistence are verified. The bounded interface checkpoint is
complete; Phase 3 and the documented follow-ups remain open.

### Interface IP/MAC records (local, unpublished)

Phase 3 (#80) adds bounded IP/MAC collections inside selected interfaces, focused
record editing, assignment of existing unbound records and confirmed removal.
Expected-binding checks reject stale changes; hardware assignments are preserved.
Version remains 0.8.46. Verification and remaining creation/transfer/network work
are tracked in the repository interface-endpoints.md and progress inventory.
The existing incomplete Wiki checkout limitation remains; no publication is included.

Endpoint checkpoint verification: five focused PostgreSQL cases pass, including
concurrent claims and a waiting assignment during a subnet change. The live journey
passes with retained IP binding, MAC removal and audit history. The rebuilt local
application is healthy at 0.8.46 with existing data retained. Final broader checks
are recorded in the repository progress log; publication remains separate.

Final endpoint verification: all 153 maintained-browser cases pass, full network
validation passes including concurrency/migration/isolation checks, and all 536
frontend tests pass. Main checks, final live workflow and local 0.8.46 rebuild are
verified. Endpoint creation/transfers and wider Phase 3 acceptance remain open.


### DNS layout checkpoint — verified at 0.8.46

Networks → DNS now uses a paginated zone register and full record drawers with
Overview, Records and History. Parent-scoped records support search/type filters,
focused creation/editing, IP choices and on-demand record history without a second
drawer. Direct URLs, mobile Sections, backdrop/Escape dismissal, dirty-form guards,
read-only full-name access and return focus follow the shared layout contract.

Verification includes make check (547 frontend tests), network validation, all 15
network-service and 12 preference PostgreSQL cases, 36 DNS browser cases across
Chromium/Firefox/WebKit, and the isolated browser-to-Django-to-PostgreSQL journey.
The live rehearsal exposed and verified a fix for optional-IP locking during DNS
updates; retained ownership, TTL and audit events are independently asserted.

This closes the bounded DNS implementation checkpoint, not Phase 3 or the full
pre-1.0 layout plan. Circuits/handoffs, other network workflows, technician review
and release acceptance remain open. Version remains 0.8.46. Production deployment
and Wiki publication are separate steps.


### Circuit register and service-detail checkpoint — verified at 0.8.46

Networks → Circuits now uses a bounded searchable register and full
Overview/Handoffs/History drawers. Service-detail edits preserve provider, contract,
kind, status and placement. Handoffs use a paginated parent collection and focused
read-only details in the same drawer; legacy API arrays and full details remain
compatible. The new handoff GET uses existing network-view authorization.

All six focused component cases, 33 circuit browser cases, main checks with 553
frontend tests, full serial network validation and the isolated live browser/database
rehearsal pass. Final contract/static checks and the original bundle budgets pass. Circuit creation,
provider/contract changes, lifecycle status workflows, handoff creation/editing and
placement remain explicit next slices. This is not complete circuit management or
Phase 3 acceptance. Version remains 0.8.46; publication/deployment are separate.

### Circuit choice prerequisite — implementation at 0.8.46

The circuit creation/assignment API prerequisite supports paginated provider and
contract name search, provider-filtered contracts and an authorized retained
selection outside the current page/search. Legacy choice responses remain
compatible. Creation and assignment UI are still pending; this does not close
Phase 3. Verification evidence is recorded in the repository layout progress log.

Choice prerequisite verification: main checks pass with 554 frontend tests, and
new circuit-choice/isolation cases pass in Docker. The full network invocation had
one existing Hypothesis input-generation speed failure; its exact-seed retry and
separate downstream stabilization pass unchanged. A clean full release gate remains
required. This checkpoint enables the API, not the pending creation/assignment UI.

### Circuit creation and assignment drawer checkpoint — in verification

Networks → Circuits now offers New circuit in the existing record drawer. It
creates an Ordered service with searchable provider/contract choices, then opens
Overview. A separate provider/contract form preserves service details, clears
incompatible draft contract selection on provider changes and protects failed
drafts. Restricted contract projections do not offer assignment edits.
51 maintained-browser cases pass, including six widths and axe checks. Main
checks and isolated live creation are being verified. Handoff editing/placement,
status transitions and Phase 3 acceptance remain open. Version stays 0.8.46.

Circuit creation/assignment checkpoint verified: `make check` passes with 558
frontend tests, all 51 circuit browser cases pass, and the isolated browser-to-
Django-to-PostgreSQL rehearsal passes. Independent assertions confirm correct
ownership/provider, Ordered status and preserved service/update history. No
backend model/API mutation rules changed. Local rebuild is authorized; production
deployment and Wiki publication remain separate.

### Handoff creation and placement — in verification at 0.8.46

Circuit Handoffs now offers creation, separate detail editing and placement
editing inside the existing drawer. Bounded site/location/device/interface
choices preserve off-page selections and clear dependent drafts on parent changes.
Failed writes retain drafts; read-only viewers keep details without edit actions.
Existing server scope, placement and interface uniqueness rules remain authoritative.
Focused component tests pass; main/browser/live/database verification is running.
Handoff history, circuit status and broader Phase 3 acceptance remain open.

Handoff checkpoint verified: main checks pass with 564 frontend tests; all 72
maintained-browser cases and seven PostgreSQL circuit tests pass. The isolated
live browser-to-Django-to-PostgreSQL rehearsal creates, assigns and edits a handoff;
independent assertions verify exact placement, retained facts and creation/update
audit events. No backend mutation/schema change, new CSS or version bump. Local
rebuild is authorized; production deployment and Wiki publication are separate.
Handoff history, circuit lifecycle and broader Phase 3 acceptance remain open.


### Phase 3 selected handoff history (0.8.46)

Selected circuit handoffs now have a focused history reader in the same drawer,
with direct URLs, independent 25-event paging and return focus. The additive
activity API filter validates parent/child membership in the exact workspace and
requires both activity and network view permissions; existing parent-owned audit
events are retained unchanged. No migration or version bump. Circuit kind/status
workflows, technician acceptance and broader Phase 3/pre-1.0 release gates remain
open. Verification evidence is tracked in the repository layout progress inventory.

### Retained invoice document quality (0.8.46)

Newly issued invoices now use a clearer one-page-first PDF with friendly dates,
an explicit amount due, quantity/unit/rate columns, issuer contact details, project
notes, payment instructions and issue-time document metadata. Billing units remain
consistent across the MSP workspace, client portal, signed snapshot, CSV and
accounting exports. Organizations now keep a dedicated billing contact and postal
identity, separate from operational Sites. Issuing an invoice snapshots that
identity for the retained PDF, MSP record and client portal detail; later client
changes affect future invoices only. Existing issued PDFs remain immutable. Logo
branding and tagged-PDF accessibility remain open. Tax rules, version 0.8.46,
production deployment and Wiki publication are unchanged. Verification is tracked
in the repository invoice workspace and responsive-layout progress records.

### Phase 7 Reminders and Activity checkpoint (0.8.46)

Reminders now uses a bounded, searchable agenda with URL-addressed filters,
ordering and 25/50/100 row pages. Creation opens only when requested, protects
unfinished work and closes cleanly after a successful save. Activity now uses a
compact event stream with URL-addressed search, date range and paging instead of
a wide audit table. Existing permissions, calendar export, reminder writes and
audit retention remain authoritative; legacy reminder API callers keep their
existing array response.

All 24 focused browser cases pass across the six required widths in Chromium,
Firefox and WebKit. The real browser-to-Django-to-PostgreSQL journey creates and
reloads a reminder, verifies its exact source and finds the resulting Activity
event after refresh. Phase 7 remains in progress; search, overview, notifications,
recycle bin, metadata, account/access/setup/help/status and client portal remain
open. Version remains 0.8.46, and Wiki publication/deployment are separate.

### Phase 7 Search and focused overviews checkpoint (0.8.46)

MSP and organization Search now use URL-addressed 25/50/100 pages, a visible removable result-type condition and explicit read retry while retaining the existing authorized ranking, safe excerpts and direct record/provider links. The legacy API default and smaller explicit sizes remain compatible. The MSP Overview now presents focused entry points instead of duplicating every sidebar capability, and client Overview renders mapped HaloPSA observations as a compact feed instead of a wide ticket table. Organization profile and relationship management remain available. See `planning/responsive-layouts/search-and-overviews.md` and `progress.md` for the interface contract and verification evidence. Phase 7 remains in progress; notifications, recycle bin, metadata, account/access/setup/help/status and client portal are still open. Version remains 0.8.46; this Wiki update is local and unpublished.

### Phase 7 Notifications and recovery checkpoint (0.8.46)

The MSP/client notification inbox now uses one responsive overlay with background
scroll locking, a full-screen mobile layout, explicit read and loading failures,
and guarded email-preference edits. Staff email delivery is a compact privacy-safe
exception feed with URL-addressed status and retained reasoned dead-letter
retries. MSP and client recycle bins now use URL-addressed search, record type and
25/50/100 paging in a compact recovery list instead of a wide table. Existing
notification permissions, archive retention, recent MFA, workspace isolation and
cascade confirmation remain authoritative. See
`planning/responsive-layouts/notifications-and-recovery.md` and `progress.md` for
the interface contract and verification evidence. Phase 7 remains in progress;
metadata, account/access/setup/help/status and broader client-portal surfaces
remain open. Version remains 0.8.46; this Wiki update is local and unpublished.

### Phase 7 Help and System Status checkpoint (0.8.46)

Route-specific Help now opens as a focused responsive reader with full-screen
mobile behavior, background locking, keyboard dismissal and focus return. System
Status presents application, database and diagram-renderer health as compact
service rows and recent renderer exceptions as a readable list. Degraded and
failed refreshes retain the latest safe diagnostics and offer an explicit retry.
The existing diagnostic permission and value-minimized API remain unchanged.
See `planning/responsive-layouts/help-and-system-status.md` and `progress.md` for
the interface contract and verification evidence. Phase 7 remains in progress;
metadata, account/access/setup and broader client-portal surfaces remain open.
Version remains 0.8.46; this Wiki update is local and unpublished.

### Phase 7 Metadata administration checkpoint (0.8.46)

MSP and client Custom Fields plus MSP Taxonomies now use compact,
URL-addressed collections with search, primary filters and 25/50/100 paging.
Wide tables and permanently stacked editors are removed. Editors open in focused
background-locking overlays, protect unfinished work and close cleanly after a
successful save while failed saves retain input. Taxonomy legacy-tag matching is
an on-demand workspace. Existing versioning, archive retention, inheritance,
permissions and exact-match migration rules remain authoritative. The maintained
browser matrix and isolated browser-to-Django-to-PostgreSQL rehearsal pass. See
`planning/responsive-layouts/metadata-administration.md` and `progress.md` for
the contract and evidence. Phase 7 remains in progress; account/access/setup and
broader client-portal surfaces remain open. Version remains 0.8.46; this Wiki
update is local and unpublished.

## Monitored-source migration continuation — 2026-10-31

The [authorized continuation](Monitored-source-migration) preserves source settings,
observations, local edits, signed publications, PDFs and all file versions. It
adds reviewed Git apply and promoted-reader source controls. Source review and
five live browser/server journeys passed. Local validation and exact-source
Build, CodeQL and Extended validation passed at `6c3824c6`, including
fresh/0.8.46 migration and exact encrypted recovery. The bounded slice is complete;
the repository record retains the original infrastructure failure and unchanged
retry with their evidence attempt boundaries.
Version remains 0.9.16. This draft is local and unpublished.

## Published migration checkpoint 0.9.17 — local Wiki draft

The release consolidates the validated migration slices above. Exact application
`835c4ff4` passed Build 41275992112 attempt 2, including browser/server preservation,
upgrade and recovery checks, four image publications, eight attestation verifications
and automatic application/receipt tags. The updater receipt is delivered. The
unchanged performance retry passed four browser cases after an MCR retrieval
failure; successful source checks retain attempt-1 provenance.

Initial `524d1d75` live timeouts and their unknown causes remain recorded. The
bounded risk decision and separate tooling/browser-stability obligations remain
unchanged. Production deployment, live-data migration, client-published legacy-
document migration and final 1.0 acceptance remain separate. This Wiki draft is
local and unpublished.
