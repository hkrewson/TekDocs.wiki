# API v1

The public API is under `/api/v1/`. A running installation provides generated OpenAPI documentation at `/api/v1/docs/`; use that installation's schema for exact operations, fields and supported replay behavior.

## Build an API client

Use a personal or service token with the minimum required scope. Keep it in protected secret storage, send it only to the intended installation, and never place it in a URL or a log. Handle pagination, validation, conflict and authorization errors explicitly.

Bearer API tokens are accepted only under `/api/v1/`. Browser account, authenticator and administration routes require their own session security. A token does not bypass organization scope or grant the account permissions it does not otherwise possess.

Use idempotency only for operations whose contract advertises it. Retain stable external identifiers for supported integration/import reconciliation and respect bounded request and response limits.

See [Integrations and API](Integrations-and-API), [Imports and migration](Imports-and-migration) and [Security model](Security-model).

## Git-native document discovery

Ordinary document list/search includes exact-Workspace native Git documents as
well as older/promoted documents. `repository_native: true` identifies a discovery
summary whose `id`/`content_id` are the native content UUID. Open it through the
repository editor/reader. Legacy lifecycle fields are unpopulated in that summary;
use repository APIs for actual files and publication evidence. Native reads do
not imply portal publication. Stale accepted/indexed state fails visibly.

Repository document-list items also expose `repository_native`; a false value
includes retained archived legacy rows. A cross-checked exporter can therefore
avoid treating an archived/shadow copy omitted by ordinary search as a new native
document. Native-only enumeration with unknown ownership must be reported as
incomplete rather than guessed. See [Markdown copies](Markdown-document-copy).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/README.md).
