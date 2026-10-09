# Files and attachments

TekDocs stores document files in private managed storage. A file is unavailable until it passes the configured structural and malware-scanning boundary.

The legacy document editor currently owns uploads. A document created only in
the separate Git-backed repository editor cannot yet add or use a managed
file, even though its Markdown can contain a file-link reference. That path is
still part of the 0.9.7 work; the repository editable bundle is not an upload
or authority-handoff mechanism.
The internal file record can now represent a Git document owner without a
legacy document, but TekDocs does not yet expose a repository-file upload or
download workflow. The required authorization, rendering, publication, and
recovery checks must pass before that workflow is enabled.

## Supported files

- PDF
- PNG, JPEG, GIF, and WebP images
- ZIP archives
- UTF-8 Markdown, text, CSV, JSON, YAML, configuration, and log files

Each file is limited to 10 MiB. ZIP archives also have limits for member count, expanded size, compression ratio, nesting, and paths. Encrypted archives, links, nested archives, active PDFs, executable/polyglot content, malformed structures, and corrupt archive members are rejected.

## File-backed documents

Choose **New document** and **Upload file** to make a managed file the document's primary content. Optional Markdown notes remain editable. **Replace file** creates a new retained primary-file version; it does not overwrite or remove the prior version.

## Workspace file browser

Open **Files** to search every primary-file version and attachment you are authorized to read in the active Workspace. Each row identifies the owning document, file role, media type, retained size, and creation time. Open the owning document to continue editing, or use **Download** through the same protected boundary as the document editor.

Files do not become independent records when they appear in this browser. Their ownership, authorization, retention, and recovery behavior remain attached to the document that contains them.

## PDF viewing

Select **View PDF** to open the self-hosted PDF.js viewer. Page navigation, zoom, text search, accessible page text, keyboard close, and an explicit download fallback remain local to TekDocs. A PDF that passes scanning but cannot be parsed by the viewer is not rendered; the original authorized file remains available for download.

## Downloads

Downloads repeat authorization, scanner-state, retained-size, and SHA-256 checks. Responses are private, forced-download, `no-store`, and `nosniff`. TekDocs supports one byte range so an authorized client can resume or incrementally read a retained file. An invalid or unsatisfiable range fails without returning file bytes.

Successful full and partial reads create value-free audit events. File names, content, checksums, byte ranges, and storage paths are not written to audit metadata.

## Backup and recovery

Managed attachments, primary-file versions, checksums, and retained STATIC publication artifacts are canonical recovery state. Editable Markdown, HTML, PDF, DOCX, and portable ZIP exports are generated when requested and are not separately retained in backups.

Run the documented encrypted backup and recovery process before an upgrade. Before publishing a recovery set, backup checks every retained document attachment and primary-file version against its stored size and SHA-256; a missing or changed file aborts backup. Restore repeats the check before reporting success. Recovery verification checks the retained source bytes and regenerates an editable export without adding it to managed storage.

The network-isolated recovery rehearsal also verifies one client-owned file linked from canonical repository Markdown. It compares the exact editable-bundle digest before backup and after restore and reads the restored file through TekDocs' checksum check. This is evidence for that supported recovery path, not a claim that the editable ZIP itself is a backup or that all legacy document authority has moved to Git.
