# Security model

TekDocs combines application policy checks with database isolation. Tenant and organization boundaries apply to records, relationships, search, files and supported integrations. The runtime database role is constrained; schema changes use the migration owner.

## Principal boundaries

Browser sessions use CSRF protection. API tokens have separate scope and route rules. Client portal users receive exact-client access to authorized retained material, not general staff access. Markdown and diagrams are treated as untrusted content; managed files and external requests pass dedicated intake and egress controls.

Deployment keys and provider credentials require protected custody. TekDocs stores customer credential references rather than customer secret values. A host or database administrator remains trusted; application isolation is not protection against that administrator.

The candidate retains an inline-style CSP compatibility allowance and does not claim cross-origin isolation through COEP. Their release-specific risk disposition must be reviewed; historical acceptance is not a permanent waiver. No independent human assessment, penetration test or compliance certification is claimed.

See [Account security](Account-security), [Roles and permissions](Roles-and-permissions) and [Release record](Release-record).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/README.md).
