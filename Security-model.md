# Security model

TekDocs combines application policy checks with database isolation. Tenant and organization boundaries apply to records, relationships, search, files and supported integrations. The runtime database role is constrained; schema changes use the migration owner.

## Principal boundaries

Browser sessions use CSRF protection. API tokens have separate scope and route rules. Client portal users receive exact-client access to authorized retained material, not general staff access. Markdown and diagrams are treated as untrusted content; managed files and external requests pass dedicated intake and egress controls.

Deployment keys and provider credentials require protected custody. TekDocs stores customer credential references rather than customer secret values. A host or database administrator remains trusted; application isolation is not protection against that administrator.

The published v0.9.19 candidate retained an inline-style CSP compatibility allowance and omitted COEP under a release-bounded risk decision. Post-release phase 1 removes TekDocs-owned inline styling and raw diagram DOM injection, and adds `Cross-Origin-Embedder-Policy: require-corp`. Sanitized Mermaid diagrams render as image resources. The header-level CSP allowance remains temporarily because Mermaid, Milkdown and Cytoscape create runtime styles; those paths must be isolated before `unsafe-inline` can be removed. Exact-source hosted browser, routing and passive security checks must pass before COEP becomes a release claim. TekDocs still does not claim full cross-origin isolation because COOP is not part of this slice.

Offline HTML exports use a separate sandbox policy and may retain inline export styling; that policy does not apply to the interactive application. No independent human assessment, penetration test or compliance certification is claimed.

See [Account security](Account-security), [Roles and permissions](Roles-and-permissions) and [Release record](Release-record).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/README.md).
