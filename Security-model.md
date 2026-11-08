# Security model

TekDocs combines application policy checks with database isolation. Tenant and organization boundaries apply to records, relationships, search, files and supported integrations. The runtime database role is constrained; schema changes use the migration owner.

## Principal boundaries

Browser sessions use CSRF protection. API tokens have separate scope and route rules. Client portal users receive exact-client access to authorized retained material, not general staff access. Markdown and diagrams are treated as untrusted content; managed files and external requests pass dedicated intake and egress controls.

Deployment keys and provider credentials require protected custody. TekDocs stores customer credential references rather than customer secret values. A host or database administrator remains trusted; application isolation is not protection against that administrator.

The published v0.9.19 candidate retained an inline-style CSP compatibility allowance and omitted COEP under a release-bounded risk decision. Post-release phase 1 removed TekDocs-owned inline styling and raw diagram DOM injection, and added `Cross-Origin-Embedder-Policy: require-corp`. Phase 2 moves Mermaid previews behind the isolated renderer boundary, replaces Cytoscape's injected container rule with checked application CSS, disables Milkdown's optional inline-style cursor helpers, and enforces `style-src 'self'` without `unsafe-inline`. Sanitized Mermaid diagrams render only as image resources in the browser. CSP diagnostics identify WebKit's blocked transient `text-overflow:inherit` editor attempts without permitting them or leaving inline styles in the document. Exact-source Build, CodeQL, all five browser configurations, upgrades, recovery and passive DAST passed for `286e84a3`; the inline-style CSP and missing-COEP findings were retired on November 8, 2026. TekDocs still does not claim full cross-origin isolation because COOP is not part of this slice, and ZAP continues to report that distinct missing-COOP warning.

Offline HTML exports use a separate sandbox policy and may retain inline export styling; that policy does not apply to the interactive application. No independent human assessment, penetration test or compliance certification is claimed.

See [Account security](Account-security), [Roles and permissions](Roles-and-permissions) and [Release record](Release-record).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/286e84a309098dae19c50fc45511dcf3bf39678b/README.md).
