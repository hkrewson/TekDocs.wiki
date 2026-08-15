# Documentation Composition Backlog

## Current state

TekDocs already stores stable blocks, immutable block revisions, and ordered document placements. The current authoring surface creates one primary Markdown block for each document and reuses only another document’s primary block. This makes reuse appear document-sized even though the underlying placement model can support finer composition.

## Block-native documents

A document should be an ordered composition of independently addressable blocks. A block may contain Markdown text or represent a typed object such as:

- rich Markdown text;
- heading or section boundary;
- code;
- URL;
- managed file;
- document link;
- entity reference or projection;
- reusable block placement.

Inline formatting remains canonical Markdown. A separate style identifier is not required for bold, italic, links, lists, or other Markdown formatting.

The stable relationship is:

- `Block`: identity, owner scope, type, discoverability, and current revision;
- `BlockRevision`: immutable canonical Markdown or validated typed payload;
- `DocumentPlacement`: document, block, order, nesting, and resolution behavior;
- `EntityLink`: typed relationship between the document or block and another TekDocs entity.

The placement—not the reusable block—owns the document identifier because one block may appear in many documents.

## Placement behavior

Every insertion must make its behavior explicit:

- **Live reference:** follows the newest authorized block revision.
- **Pinned reference:** retains one source revision and its provenance.
- **Independent copy:** creates a new editable block initialized from the source.
- **Document link:** links to a document without rendering its body inline.
- **Entity reference:** displays a permission-aware card or inline reference for a TekDocs record.

Use “independent copy” rather than “static block” to avoid confusion with immutable STATIC publications.

## MSP library from client context

MSP documents and blocks need an explicit library classification:

- private to the MSP workspace;
- discoverable by authorized MSP staff while working in client contexts;
- available only to selected clients or collections;
- explicitly published to client users.

Discoverability does not grant edit or client-portal access. Searches must apply organization assignments, record permissions, classification, and field-level constraints before returning titles or snippets.

From a client document, authorized MSP staff should be able to search:

- client-owned blocks and documents;
- MSP library blocks and documents marked discoverable;
- documents already projected into the client listing;
- permitted TekDocs entities belonging to that client;
- permitted MSP reference entities intended for cross-workspace use.

The existing “add this MSP document to a client listing” operation should also be available from the client documentation page.

## Document relationships

Documents and supported entities should be mutually addressable. The editor search and contextual right rail should support Assets, Licenses, Files, Sites, People, Networks, Domains, Certificates, Credential References, Services, Vendors, and Products as those entity families become available.

The right rail should show permission-aware relationships and backlinks. A user must never learn the title, type, identifier, or existence of an entity they cannot view.

## Client templates

A versioned template may compose copied, live, and pinned blocks. Template instantiation records source template and placement provenance.

Template changes must never silently overwrite client edits. A controlled rollout should:

1. identify documents derived from the template;
2. preview additions, updates, removals, and conflicts per client;
3. leave independently modified blocks unchanged by default;
4. allow selected changes to be applied to selected clients;
5. retain audit events and prior revisions;
6. support rollback through new revisions rather than destructive replacement.

## Public remote sources

TekDocs may ingest a public HTTPS URL as a managed remote source. Markdown responses should remain Markdown; HTML responses should be converted through a strict, deterministic HTML-to-Markdown pipeline.

Remote source records should retain:

- canonical URL and source type;
- ETag and Last-Modified values when available;
- retrieval time, response media type, checksum, and sanitized source snapshot;
- latest accepted TekDocs revision;
- polling schedule and failure state.

Change detection should create a proposed revision and diff, then notify an authorized reviewer. It should not silently replace authored content or alter an immutable STATIC publication.

Remote fetching must use the approved egress boundary with HTTPS-only public destinations, redirect limits, DNS-rebinding protection, private-address rejection, response size and time limits, allowed media types, safe decompression, and value-free logs. Authenticated sources require a later integration provider rather than embedding credentials in document records.

For GitHub Wiki content, prefer the public raw Markdown source when available instead of converting the rendered GitHub page chrome from HTML.
