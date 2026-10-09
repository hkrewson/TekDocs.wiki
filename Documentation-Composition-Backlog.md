# Documentation Composition

## Current state

TekDocs stores stable blocks, immutable block revisions, and ordered document placements. The authoring surface supports multiple independently addressable blocks in one document, mixed block types, local blocks, and reusable blocks discovered from an authorized library.

## Block-native documents

A document is an ordered composition of independently addressable blocks. A block may contain Markdown text or represent a typed object such as:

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

MSP documents and blocks use an explicit library classification:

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

The client documentation page can discover explicitly findable MSP library material without changing its ownership.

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

TekDocs can ingest a public HTTPS URL as a managed remote source. Markdown responses remain Markdown; HTML responses are converted through a strict, deterministic HTML-to-Markdown pipeline.

Remote source records should retain:

- canonical URL and source type;
- ETag and Last-Modified values when available;
- retrieval time, response media type, checksum, and sanitized source snapshot;
- latest accepted TekDocs revision;
- polling schedule and failure state.

Change detection should create a proposed revision and diff, then notify an authorized reviewer. It should not silently replace authored content or alter an immutable STATIC publication.

Remote fetching must use the approved egress boundary with HTTPS-only public destinations, redirect limits, DNS-rebinding protection, private-address rejection, response size and time limits, allowed media types, safe decompression, and value-free logs. Authenticated sources require a later integration provider rather than embedding credentials in document records.

For GitHub Wiki content, prefer the public raw Markdown source when available instead of converting the rendered GitHub page chrome from HTML.

## ADR 0089: indirect document keys

Document keys are document-local bindings, not a global namespace. Live rendering may resolve an authorized field or exact current block revision without rewriting canonical Markdown. Output that leaves the live authorization boundary must instead freeze one locked, bounded snapshot and retain deterministic provenance.

The boundary is fail-closed: audience authorization is evaluated for the intended output, every distinct key must resolve, content transclusion must be standalone and acyclic, and no acknowledgement bypass can publish a marker or withheld value. STATIC v4 signatures bind the filtered output, placement profiles, resolution records, and retained artifacts. Editable portable v3 output retains the complete authoring composition and remains explicitly unsigned and editable.

Risk dispositions for this decision:

- executable Markdown and renderer drift are constrained by inert field escaping and the maintained sanitizer pipeline;
- publication audience is not authority, so client output repeats entity and field authorization for the client boundary;
- immutable completeness is represented by exact revisions, source fingerprints, dependency chains, and artifact checksums;
- evidence describes the inputs that produced it through one canonical, signed resolution section;
- sequential row locks over composition, bindings, sources, revisions, references, files, and generated artifacts prevent mixed concurrent output.

## ADR 0090: placement-level audience profiles

Audience policy belongs to a document placement, not to a reusable block. The same block may be shared in one document, MSP-internal in another, and client-visible-only in a third without changing the block or its immutable revisions.

Every placement has one bounded profile:

- `shared` participates in both MSP-internal and client-visible compositions;
- `msp_internal` participates only in MSP-internal compositions;
- `client_visible` participates only in client-visible compositions.

Existing placements and every primary root placement are `shared`. A child may narrow its parent's audience set but may not widen it: a restricted parent can therefore contain only children with the same restricted profile. Authoring retains the complete composition and makes every profile explicit. Audience preview and STATIC publication derive filtered compositions without rewriting canonical Markdown.

Filtering happens before keys, entity mentions, attachments, diagrams, relationship projections, and signatures are resolved. Excluded placement content and metadata never enter an audience artifact or its provenance. Included placement records bind their profile into the signed manifest. Profile edits use the existing document-edit permission, record value-free audit metadata, and serialize with publication through the composition row locks.

Risk dispositions for this decision:

- audience profile is a rendering boundary, not a substitute for workspace, entity, field, or portal authorization;
- direct database guards enforce valid profiles, a shared primary placement, and parent/child audience subset rules;
- an empty, invalid, or concurrently changed audience composition fails closed before artifacts or approval events exist;
- editable internal exports retain all placements and their profiles but are not approved client-distribution artifacts;
- client-visible exclusion tests cover Markdown, identifiers, keys, references, files, diagrams, manifests, signatures, logs, and portal responses.

## Repository publication attachment identity

Repository Markdown links to managed attachments use the public attachment
Entity ID shown by TekDocs. Internal publication evidence retains and verifies
the exact file bytes under that ID; historical evidence using a database record
ID remains readable. Missing, foreign, archived, unclean, or changed files
block new retention. This does not put attachments in Git or make an editable
source ZIP a backup.

## Repository publication notifications

An independently authorized client-delivery decision makes a signed repository publication eligible for the client portal and queues a publication notice for that exact organization. The notice opens the publication in **New publications**. An internal release alone does not notify clients.

If a delivered publication is superseded or withdrawn, TekDocs queues a generic access-change notice with no link or withdrawn title. Inbox and email delivery recheck current access before showing an availability notice, so a queued notice cannot reopen a revoked publication. Notification payloads contain only the audience and identifiers; Markdown, retained files, and document keys are not copied into the outbox. These internal topics are not outbound webhook subscriptions.
