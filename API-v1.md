# API v1

The public API is under `/api/v1/`. A running installation provides generated OpenAPI documentation at `/api/v1/docs/`; use that installation's schema for exact operations, fields and supported replay behavior.

## Build an API client

Use a personal or service token with the minimum required scope. Keep it in protected secret storage, send it only to the intended installation, and never place it in a URL or a log. Handle pagination, validation, conflict and authorization errors explicitly.

Bearer API tokens are accepted only under `/api/v1/`. Browser account, authenticator and administration routes require their own session security. A token does not bypass organization scope or grant the account permissions it does not otherwise possess.

Use idempotency only for operations whose contract advertises it. Retain stable external identifiers for supported integration/import reconciliation and respect bounded request and response limits.

See [Integrations and API](Integrations-and-API), [Imports and migration](Imports-and-migration) and [Security model](Security-model).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/README.md).
