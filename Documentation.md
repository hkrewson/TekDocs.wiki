# Documentation

TekDocs documents are ordered compositions of addressable blocks. Markdown is canonical; editor HTML and rendered diagrams are derived views.

The `0.9.6` legacy-document [copy procedure](Imports-and-migration) creates a managed-Git copy only for eligible documents. It does not switch the existing editor, reads, review workflow, or publications to Git authority.

## Create and edit

1. Open **Documentation** in the MSP or client workspace.
2. Select **New document**, enter a title and category, then save it.
3. Add independently addressable blocks or edit an existing block.
4. Use **Editor**, **Markdown**, **Preview**, and **Formatting help** for the current block.

Changes to a shared live block update every authorized live placement. A pinned placement retains its selected revision. An independent copy starts with the source content and then changes separately.

## Reuse and relationships

The block library searches blocks owned by the current workspace and MSP blocks explicitly marked findable. Reusing a result creates a live or pinned placement. Detaching a placement creates a new block owned by the current workspace.

Document relationships can connect a document to permitted people, sites, assets, licenses, files, networks, domains, certificates, credential references, services, vendors, products, and other documents. Search results never grant access to the related record.

## Templates

Client templates define copy, live, or pinned behavior per block. A rollout preview identifies additions, updates, removals, and conflicts before applying changes. Independently modified client blocks are not silently overwritten.

## Remote sources

A document may monitor a public HTTPS Markdown or HTML source. TekDocs records retrieval evidence and presents detected changes for review. A remote check never silently changes an authored revision or an immutable STATIC publication.

Use the raw Markdown URL for a public GitHub Wiki page when available.

## Files and PDF viewing

Files remain unavailable until they pass the configured scanning boundary. Authorized users can download retained files. PDF files can be viewed inline through the locally hosted PDF.js viewer; the browser does not send the file to an external viewing service.

## Exports and STATIC publications

Editable documents export as Markdown, sanitized HTML, PDF, or DOCX. DOCX files can be opened by Microsoft Word or imported into Google Docs.

A STATIC publication resolves live dependencies to exact revisions and retains canonical Markdown, sanitized HTML, a signed manifest, and its generated artifacts. Corrections create a superseding publication without overwriting the prior publication.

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

Markdown exports preserve the canonical Mermaid source. STATIC, HTML, PDF, and DOCX output retain a deterministic textual source fallback; the graphical SVG is currently a browser view and is not embedded in exported files.
