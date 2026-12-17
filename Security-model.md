# Security model

TekDocs combines application policy checks with database isolation. Tenant and organization boundaries apply to records, relationships, search, files and supported integrations. The runtime database role is constrained; schema changes use the migration owner.

## Principal boundaries

Post-quantum signing is in staged development. A dormant pyHanko CMS adapter
requires both Ed25519 and ML-DSA-65 signatures against explicitly trusted
certificates and rejects malformed or incomplete signer sets. Local tests cover
historical-signature and encrypted-key recovery compatibility. Exact production
AMD64 validation and full upgrade/recovery assurance passed in
[run 49213292690](https://github.com/hkrewson/TekDocs/actions/runs/49213292690);
slice 1 is complete. Django 5.2.20 fixes all nine recorded Django advisories, and
all four production image scans pass. Current application publications keep
their existing Ed25519 format, and backup formats are unchanged. This is not a
claim that the application, transports or deployments are post-quantum ready.
See the [adapter evidence and remaining gates](https://github.com/hkrewson/TekDocs/blob/main/planning/post-quantum-cms-adapter.md).

[Slice 2](https://github.com/hkrewson/TekDocs/blob/main/planning/post-quantum-slice-2.md)
centralizes legacy cryptographic verification while retaining separate custody
and access checks. Frozen public-only fixtures cover all 21 historical profiles.
Compliance v1 still proves embedded-key integrity, not issuer trust; invoice v1
still lacks a persisted issuance manifest for full custody verification. Local Docker
validation and all 49 executed jobs in [run 49996551415](https://github.com/hkrewson/TekDocs/actions/runs/49996551415) pass on
`b19bdcc9`, including exact AMD64 production, all four image scans, supported
upgrades and backup recovery. Slice 2 is complete. The Mailpit scan blocker was
reproduced and fixed with Go 1.27.5 and x/net 0.64.0. Existing signatures and
recovery formats are preserved; new post-quantum issuance remains disabled.
[Retained closeout evidence](https://github.com/hkrewson/TekDocs/blob/main/planning/post-quantum-slice-2-hosted-evidence.json)
records the results and six separate open frontend development-dependency alerts.

Browser sessions use CSRF protection. API tokens have separate scope and route rules. Client portal users receive exact-client access to authorized retained material, not general staff access. Markdown and diagrams are treated as untrusted content; managed files and external requests pass dedicated intake and egress controls.

Deployment keys and provider credentials require protected custody. TekDocs stores customer credential references rather than customer secret values. A host or database administrator remains trusted; application isolation is not protection against that administrator.

## Provider observation minimization

Supported integration providers convert remote records into an explicit, allowlisted safe projection before TekDocs retains them. Observation schema v2 derives its deterministic fingerprint only from that projection; excluded provider fields such as credentials, private notes and unsupported metadata cannot influence the retained digest. The shared provider-page validator rejects a fingerprint that does not match the supplied projection before persistence. Stable identity keys used for Microsoft Graph permission scopes and NinjaOne software records remain separate from observation fingerprints so this change does not relink existing provider objects. Historical schema v1 observations remain readable, while new and retired observations follow the v2 projection-only contract.

CodeQL continues to analyze shipped Python and JavaScript/TypeScript with the extended security and quality suites. Test modules, browser rehearsals and isolated operator fixtures are excluded from product alert inventory. This source scoping does not dismiss shipped-code findings: the remaining stack-trace-exposure queue requires a separate API error-contract review before 1.0.

The published v0.9.19 candidate retained an inline-style CSP compatibility allowance and omitted COEP under a release-bounded risk decision. Post-release phase 1 removed TekDocs-owned inline styling and raw diagram DOM injection, and added `Cross-Origin-Embedder-Policy: require-corp`. Phase 2 moves Mermaid previews behind the isolated renderer boundary, replaces Cytoscape's injected container rule with checked application CSS, disables Milkdown's optional inline-style cursor helpers, and enforces `style-src 'self'` without `unsafe-inline`. Sanitized Mermaid diagrams render only as image resources in the browser. CSP diagnostics identify WebKit's blocked transient `text-overflow:inherit` editor attempts without permitting them or leaving inline styles in the document. Exact-source Build, CodeQL, all five browser configurations, upgrades, recovery and passive DAST passed for `286e84a3`; the inline-style CSP and missing-COEP findings were retired on November 8, 2026. TekDocs still does not claim full cross-origin isolation because COOP is not part of this slice, and ZAP continues to report that distinct missing-COOP warning.

Offline HTML exports use a separate sandbox policy and may retain inline export styling; that policy does not apply to the interactive application. No independent human assessment, penetration test or compliance certification is claimed.

API exception boundaries do not use caught implementation exceptions as public
message text. Fixed operation-specific details preserve established validation
and conflict statuses while keeping database diagnostics, model-validation
internals and service errors on the server side. The first pre-1.0 hardening
slice covers data flows, network and asset records, content indexing, invoices,
service rates, stock, and repository publication evidence. Exact-source CodeQL
closed all 19 selected paths. The follow-up gives invoice and stock domain errors
an explicit public-detail contract while translating framework validation to
fixed text; established invoice-state and on-hand-quantity explanations remain
available. Exact-source CodeQL closed all fifteen follow-up paths, leaving 97
stack-trace results for handler-by-handler review. The next slice covers all
twelve document-view paths: document operations, composition, export and static
publication errors carry an explicit public detail through reviewed taxonomy,
content-key and diagram-renderer wrappers. Unexpected renderer exceptions are
not translated into client-visible conflict text. Exact-source CodeQL closed all
twelve paths, leaving 85. The inventory-handler follow-up covers the next nine:
inventory, asset-CSV and software-inventory exceptions carry explicit public
details, framework model diagnostics receive fixed explanations, and CSV row
wrappers propagate only nested public details. Exact-source CodeQL closed all
nine paths, leaving 76. The catalog-handler follow-up covers the next eight:
catalog errors carry explicit public details, stale revision conflicts retain
their fixed 409 response and current-revision payload, and database conflicts
keep fixed text. Exact-source CodeQL closed all eight and reduced the current
queue from 76 to 68; the accompanying Build rerun remains incomplete because an
unrelated template-migration shard reached its runner time limit. The software
inventory follow-up covers the next seven paths: workspace ownership and
software installation/license handlers now use the existing explicit public
detail contract while preserving controlled seat and license refusals.
Exact-source Build and CodeQL passed and reduced the current queue from 68 to
61. The commercial follow-up covers the next seven paths: workspace ownership
and contract/cost mutation handlers use explicit public details, model
validation receives a fixed explanation, and controlled provider, circuit and
cost refusals retain their established messages. Exact-source CodeQL closed all
seven and reduced the current queue from 61 to 54; the accompanying Build remains
incomplete because an unrelated PostgreSQL shard was cancelled. The repository-
publication workflow follow-up covers the next five paths: package creation,
package approval, STATIC creation, release/withdrawal control, and delivery
authorization use explicit public details through a fixed-shape 409 translator.
Exact-source Build and CodeQL passed and reduced the current queue from 54 to
49. The content-authoring follow-up covers the next four paths: authoring input,
primary-file history and append, and repository export conflicts use explicit
public details through fixed 400/409 translators. Established authoring and
export messages plus structured compare-and-swap conflict payloads remain
unchanged. Exact-source Build and CodeQL passed and reduced the current queue
from 49 to 45. The network-endpoint follow-up covers the next four paths:
workspace ownership and interface, IP and MAC assignment conflicts use explicit
public details, preserving established 403/409 behavior and actionable reload
guidance. Private-diagnostic injection and network translation controls pass
locally; exact-source Build and CodeQL passed and reduced the current queue from
45 to 41. The network-inventory follow-up covers the next three paths: workspace
ownership, ordinary inventory validation and hardware-binding conflicts expose
only explicit public details while preserving established 403/400/409 behavior,
placement guidance and actionable reload text. Private-diagnostic injection and
the combined boundary suites pass locally; exact-source hosted confirmation
remains required. GitHub's larger open-alert total also includes other CodeQL
rules and 127 alerts retained from the retired Build analysis configuration.
This policy does not treat a domain exception as safe merely because it has a
custom type.

See [Account security](Account-security), [Roles and permissions](Roles-and-permissions) and [Release record](Release-record).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/51fb2cf9bc08a557f74fcf4a5ddc760451e993f4/planning/codeql-alert-triage.md).
