# Documentation

TekDocs opens documents as readable pages. Markdown is the canonical source; editor HTML and rendered diagrams are derived views.

For older database-authored documents copied into a Workspace repository, the
staff migration status is a shadow check, not an authority switch. It verifies
the retained bytes of each ordinary document attachment before reporting the
copy in sync and its repository read matched. A missing or changed file blocks
that match until repaired. Status also requires the copied Markdown to match
the accepted Git revision byte-for-byte; legacy document reads and writes
remain authoritative. The same status separately flags template/enrollment,
primary-file, field-key, and review-workflow state that still needs handoff
parity, even if the Markdown copy is in sync.

The separate staff-only **Repository content** editor works with canonical
Git-backed Markdown documents and reusable fragments in the selected Workspace.
Its **Download loaded Markdown file** control saves the exact source and portable
frontmatter from the Git revision shown in the editor. Unsaved browser edits
are not included. This is one editable source file, not a complete bundle of
included fragments or attachments, Git history, or a backup.

**Download editable bundle with referenced files** saves the same accepted
Markdown snapshot plus every managed file linked from its current or reachable
historical Markdown. The ZIP is bounded and refuses missing, archived, unclean,
altered, or foreign-Workspace files. Its v2 manifest distinguishes files owned
by legacy documents from files owned by Git-backed documents, with stable
owner IDs, sizes, and checksums. Older v1 bundles remain verifiable. The ZIP
is unsanitized and may contain sensitive content. It excludes unsaved edits,
database records, Git history, and unreferenced files; it is not a backup.

An operator can check this ZIP offline with
`python manage.py verify_repository_editable_bundle /path/to/editable.zip`.
That checks internal Markdown/file completeness and byte integrity, not the
original Git repository or live database custody.

**Download Markdown source snapshot** saves a bounded ZIP of the current Markdown
files in the selected Workspace at one accepted, indexed Git revision, plus
reachable historical include, template-source, and copy-provenance Markdown.
Nested dependencies use each historical file's revision. The ZIP preserves source
bytes and includes a commit/path/hash/role manifest. It is unsanitized; review it
before sharing. Attachment bytes, database records, and Git history are not
included, so it is not a complete dependency bundle or backup.

An operator can check a downloaded ZIP offline with
`python manage.py verify_repository_source_snapshot /path/to/source.zip` in a
TekDocs backend environment. The check rejects missing, altered, duplicate, or
unlisted files and reports whether the manifest and Markdown agree. It does not
authenticate the ZIP against the original Git repository, restore anything, or
verify attachments or database records.
It also checks that every historical Markdown file required by includes,
template sources or copy provenance is present, and that no unrelated historical
file is claimed as a dependency.

The `0.9.6` legacy-document [copy procedure](Imports-and-migration) creates a managed-Git copy only for eligible documents. It does not switch the existing editor, reads, review workflow, or publications to Git authority.

## Create and edit

1. Open **Documentation** in the MSP or client workspace.
2. Select **New document**, enter a title and begin writing.
3. Use the **+** control between sections to add text, headings, lists, tables, code, files, existing content, or a TekDocs record.
4. Select existing content to edit it with **Editor**, **Markdown**, **Preview**, and **Formatting help**.

Document settings, files, export, publication, history, sharing, and relationships remain available from the document toolbar without interrupting the reading view.

## Find and organize content

Documentation search examines both document titles and resolved Markdown. Results show a matching excerpt and can be narrowed by category, collection, tag, health, or document/template type. Collections provide a stable browsing group; tags are short lower-case labels and can be shared across collections.

Select **Content health** to focus on documents that need attention. The health state is derived from ownership, due date, and review workflow:

- **unowned** has no responsible owner;
- **stale** has reached its review date;
- **unreviewed** has not received a current approval;
- **pending** is assigned to a reviewer;
- **changes requested** needs author action; and
- **current** has an owner and a current approval without an overdue date.

Open **Document settings** to set the owner, review date, collection, and tags. Saving these fields does not revise the document body.

## Request and decide a review

1. Open **Document settings** and choose an authorized reviewer.
2. Add an optional request note, then select **Send for review**.
3. The assigned reviewer opens the same panel, records either **Approve** or **Request changes**, and supplies a decision note.

Only the assigned reviewer can decide the request. Editing document content after approval returns it to **unreviewed**; workflow approval is not a substitute for an immutable STATIC publication approval.

### Create a document from a file

1. Select **New document**, then **Upload file**.
2. Enter the document title, choose a category, and select the primary file.
3. Add optional Markdown notes.
4. Select **Create file-backed document**.

The file is not available until it passes the configured scanning boundary. To replace it, open the document and select **Replace file**. Replacement creates a new retained primary-file version; it does not overwrite the prior version. Open **Files** to download any retained version.

### Restructure an older document

Older documents may contain all Markdown in one content region. Conversion is optional; the document remains readable and editable without it.

1. Open the document and select **Document settings**.
2. Select **Review section conversion**.
3. Review the proposed section boundaries, retained dependencies, warnings, and any reason the conversion cannot proceed.
4. Select **Create sections** only when the preview is correct.

The conversion retains the document's ownership, category, relationships, files, rendered order, and immutable revision history. Existing STATIC publications remain unchanged. TekDocs refuses conversion when the source is shared, pinned, nested, template-managed, or remotely monitored and changing it safely requires resolving that dependency first.

### Set section audiences

Every document section shows one audience badge. **MSP and client** appears in both publication editions, **MSP only** appears only in MSP-internal output, and **Client only** appears only in client-visible output. New and reused content starts as **MSP and client** unless an author chooses another profile. The primary section always remains shared.

Open a section's action menu to change its profile. Nested content may narrow a shared parent's audience, but it cannot widen a restricted parent. Use the **Preview** selector above the document to inspect the MSP or client edition; preview mode is read-only and returns to the complete authoring composition through **All authoring content**.

Audience filtering occurs before document keys, record references, files, diagrams, relationship projections, manifests, and signatures are resolved. An excluded section and its identifiers therefore do not enter the other audience's STATIC artifact or provenance. An editable export remains an internal, complete authoring snapshot and includes every section with its profile; it is not an approved client-distribution artifact.

## Reuse and relationships

**Existing content** searches content owned by the current workspace and MSP content explicitly made available to clients. A live reuse follows authorized source changes. **Keep this version** retains the selected revision. **Make an independent copy here** starts with the source content and can then change separately.

Document relationships can connect a document to permitted people, sites, assets, licenses, files, networks, domains, certificates, credential references, services, vendors, products, and other documents. Search results never grant access to the related record.

## Document keys

Open **Keys** to give a document-local name to an authorized TekDocs record. A field key uses that name and an addressable field path:

```text
Serial <tekdocs://key/firewall.serial_number>
```

A content key targets an addressable document block and must be on a line by itself:

```text
<tekdocs://key/recovery_steps.content>
```

Live reading resolves keys dynamically without changing the stored Markdown or immutable block-revision checksum. Field values are inserted as inert Markdown text. Content keys pass the exact authorized block revision through the maintained Markdown, sanitizer, entity-reference, file-reference, and diagram pipeline. Referenced files must still be clean, active files owned by the destination document; a content key does not import another document's files. Content expansion is limited to 32 levels, 200 distinct keys, and 2 MiB of resolved Markdown; cycles and inline content keys are refused.

Export and publication are fail-closed. A missing, retired, archived, empty, malformed, withheld, cross-Workspace, cyclic, or over-limit key stops the output before an export audit or STATIC record is created. Client-visible publication evaluates every record and field for that client audience rather than using the publisher's broader MSP permissions.

STATIC manifest format `tekdocs-static-publication/v4` and portable manifest format `tekdocs-portable-document/v3` retain the deterministic `key_resolutions` array and bind each included placement's audience profile. Each distinct key expression records its frozen value, source entity and type, SHA-256 source fingerprint, `local` or `observed` provenance, one common resolution timestamp, and content dependency chain. Content records also identify the exact immutable block revision ID and number. STATIC uses the publication instant; deterministic editable exports use the newest retained input-state timestamp in the locked snapshot. The STATIC signature covers the audience-filtered Markdown, sanitized HTML, complete manifest, and retained artifact checksums. Formats without keys carry an empty resolution array.

Standalone Markdown, HTML, PDF, and DOCX downloads contain the frozen values and carry the `X-TekDocs-Content-Digest` for the same portable snapshot. They do not append provenance prose to the document body. Use the portable ZIP when the editable document and its complete resolution records must travel together; use STATIC when those records must also be immutable and signed.

## Templates

Client templates define copy, live, or retained-version behavior for each section. A rollout preview identifies additions, updates, removals, and conflicts before applying changes. Independently modified client content is not silently overwritten.

## Remote sources

A document may monitor a public HTTPS Markdown or HTML source. TekDocs records retrieval evidence and presents detected changes for review. A remote check never silently changes an authored revision or an immutable STATIC publication.

Use the raw Markdown URL for a public GitHub Wiki page when available.

## Files and PDF viewing

Files remain unavailable until they pass the configured scanning boundary. Authorized users can download retained files. PDF files can be viewed inline through the locally hosted PDF.js viewer with page, zoom, and text-search controls; the browser does not send the file to an external viewing service. Other supported primary-file types remain available through explicit download.

Downloads repeat authorization, scanner-state, size, and checksum verification. One bounded byte range supports resumable or incremental reads. If PDF.js cannot parse a scanner-clean file, TekDocs does not render it and retains an explicit original-file download path. See [Files and attachments](Files-and-attachments) for supported types, limits, audit behavior, and recovery boundaries.

## Exports and STATIC publications

For the `0.9.7` transition, authorized staff can select **Git exports** in
Integrations and include the repository Markdown snapshot, legacy documents,
published copies, or a combination in a sanitized ZIP. This includes
all Markdown files from one Workspace's accepted, fully indexed repository
commit and records that commit and each sanitized file hash in the manifest.
Known credential-reference IDs, key bindings, 1Password links and live
managed-attachment links are omitted, including mixed-case TekDocs URI spelling.
The retained ZIP is a snapshot for
review or transfer, not a full backup, editable export, or Git-history copy.
Review authored prose for other secrets before sharing it. The selection stays
in place if creation fails. Other export formats remain pending.

Open a document and select **Export**. Editable documents export as Markdown, sanitized HTML, PDF, DOCX, or a portable ZIP. Every download resolves one exact set of block revisions and authorized references. Editable exports use `-editable` filenames; they are snapshots for transfer and editing, not retained evidence.

Portable ZIP always includes:

- `manifest.json` with the source Workspace, exact block revision IDs and checksums, selected file descriptors, and a content digest;
- `document/document.md` with resolved canonical Markdown; and
- `document/document.html` with sanitized HTML.

Files are private and are not added automatically. Select each primary-file version or attachment that the recipient is authorized to receive. TekDocs includes only files that still belong to the document, remain scanner-clean, and pass their retained size and checksum. A bundle is limited to 50 selected files and 50 MiB of file content.

### DOCX fidelity

| TekDocs content | DOCX behavior |
|---|---|
| Headings and paragraphs | Native Word headings and paragraphs |
| Bold, italic, strike-through | Native run formatting |
| Ordered and unordered lists | Native list paragraphs; nested indentation is retained |
| Links | Clickable `http`, `https`, and `mailto` links |
| Inline and fenced code | Monospaced text; fenced code uses a separate paragraph style |
| Blockquotes | Separate italic quote paragraphs |
| Tables | Native grid tables with bold header cells |
| Horizontal rules | A visible separator paragraph |
| Task-list markers | Retained as text; not converted to Word form controls |
| TekDocs entity and file references | Permission-resolved labels/links; no live TekDocs card behavior |
| Mermaid | Deterministic PNG when rendering succeeds, plus title, description and canonical source; source fallback when unavailable |
| Raw HTML, CSS, or MDX | Not executed or exported as active content |

DOCX preserves document semantics, not exact browser typography or pagination. Microsoft Word and LibreOffice can open the file directly. To use Google Docs, upload the DOCX to Google Drive and open it with Google Docs; TekDocs does not connect to a Google account or create a live Google document. Review pagination, table widths, fonts, and page breaks after importing into any editor.

A STATIC publication resolves live dependencies to exact revisions and retains canonical Markdown, sanitized HTML, a signed manifest, and its generated artifacts. Corrections create a superseding publication without overwriting the prior publication.

STATIC exports use `-static` filenames and remain tied to the retained publication digest. A portable editable ZIP is deterministic and checksummed, but it is not a signed STATIC publication.

During the `0.9.7` transition, authorized staff can review retained sanitized HTML, a PDF, and referenced retained files made from an exact managed-Git snapshot. Files owned by the Git document no longer require a matching legacy document for this evidence path; TekDocs checks their exact Workspace and document owner before freezing the bytes. These private, integrity-checked review downloads are not an approved STATIC publication and are not available in the client portal. HTML and file review force downloads instead of displaying their content inline.

After a separate reviewer accepts client-visible repository evidence, an authorized staff publisher can create one immutable package candidate. TekDocs rechecks the retained source and artifacts, then binds their hashes and review decision to the exact organization workspace. This internal handoff does not approve or distribute a STATIC publication; the current client publication flow is unchanged.

A different MFA-enabled approver can then authorize or reject that exact package with a reason. TekDocs verifies the retained evidence again before recording the immutable decision. Authorization is required before creating a repository STATIC record; it does not grant permission for client download or portal display.

An authorized staff publisher can create a signed, immutable repository STATIC record from an authorized package. It binds the exact retained Git source and artifact checksums and can be verified after the live source changes. This is still an internal record: it does not appear in client publications or permit a client download. A controlled client-delivery path remains required.

A different MFA-enabled approver can mark the intact repository STATIC record released for a future delivery path, or withdraw it later with a reason. A new independently signed and authorized record can explicitly supersede the current active release for that exact Workspace document. The old record remains verifiable and stays superseded even if the replacement is later withdrawn. These append-only internal decisions do not make either record available to clients or send notifications.

Staff can make a further, explicit client-delivery authorization for the active repository STATIC record. TekDocs rechecks the signed retained files and the current client visibility of referenced entities; withdrawal or supersession makes the authorization ineffective. Authorization alone does not create client access.

An authorized repository STATIC record can now be read through exact-client portal API routes. The routes list current records, return retained sanitized HTML, and offer integrity-checked PDF and retained-file downloads, including files owned by the Git document. They recheck authorization on each request and hide withdrawn, superseded, damaged, or no-longer-client-visible records. The client portal Documents page lists released Git-backed publications alongside legacy documents in separate groups, each with its own paging and retry state. Selecting a Git-backed publication still uses its separate, authorization-checked detail route; this does not merge the underlying publication workflows.

## Mermaid diagrams

Create a diagram with a fenced `mermaid` block:

````text
```mermaid
flowchart LR
accTitle: Client traffic path
accDescr: Client traffic passes through the firewall before reaching the server network
Client --> Firewall --> Servers
```
````

Include `accTitle` and `accDescr` in every diagram. TekDocs renders Mermaid locally with strict security settings, sanitizes the resulting SVG, and retains an accessible source view. Raw HTML, JavaScript, external diagram services, and custom CSS are not enabled.

A page can render up to 20 diagrams, with a maximum of 50,000 characters per diagram. Mermaid is loaded only when a rendered page contains a Mermaid fence.

Markdown exports preserve the canonical Mermaid source. HTML and portable ZIP exports include sanitized SVG; PDF and DOCX include a deterministic PNG. Every format retains the authored title, description, and canonical source fallback. STATIC publications retain exact SVG and PNG artifacts and bind their checksums into the signed manifest. Editable exports fall back to source if rendering is unavailable; STATIC publication stops before creation when a required graphic cannot be produced.
