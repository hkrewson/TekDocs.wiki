# Files and attachments

TekDocs stores document files in private managed storage. A file is unavailable until it passes the configured structural and malware-scanning boundary.

The legacy document editor remains the complete file workflow. An authorized
staff API can now upload an ordinary attachment to an accepted, indexed Git
document in its exact Workspace. It uses the same scanner and private storage
as legacy uploads. Its authorized staff detail route now displays a file link
only after checking retained bytes, and the private download repeats that check
for full and ranged reads. In **Repository content**, open a saved, indexed
document and choose **Attach file to saved document**. TekDocs scans the file
and adds a private-file Markdown link to the draft; choose **Save to Git** to
make the link part of the document. New unsaved documents and fragments cannot
receive files. If the upload is denied, existing Markdown edits remain intact.
If a successful upload's draft link is discarded, the file remains retained.
The saved document's **Files for this document** list can archive a file that
has not been linked, but only while Git is still at the commit recorded when
the file was uploaded and no later accepted commit exists. A saved link, an
unsaved draft reference, indexing lag, or any later accepted Git commit
prevents the archive action. The server checks this
again when archiving. Archiving hides the file from the active list and private
download, but keeps its bytes in managed storage and backup for recovery; it
does not reclaim disk space. Older uploads without an upload-commit marker and
files from earlier Git revisions remain retained until historical-reference
reconciliation can prove cleanup is safe.
The editable bundle now includes referenced Git-owned files with a typed owner
in its v2 manifest; older v1 bundles remain verifiable. Full legacy-to-Git authority parity remains a separate handoff requirement. The supported backup/restore
rehearsal verifies a Git-owned file's exact bytes and editable-bundle owner
after an independent restore; full authority parity remains open. Repository publication evidence can now freeze a referenced Git-owned
file and deliver its retained copy through an authorized client STATIC record,
without a legacy document owner. The supported backup/restore rehearsal checks
the released HTML, PDF and file after an independent restore, and refuses
corrupted retained bytes. This is not an authority handoff.

## Supported files

- PDF
- PNG, JPEG, GIF, and WebP images
- ZIP archives
- UTF-8 Markdown, text, CSV, JSON, YAML, configuration, and log files

Each file is limited to 10 MiB. ZIP archives also have limits for member count, expanded size, compression ratio, nesting, and paths. Encrypted archives, links, nested archives, active PDFs, executable/polyglot content, malformed structures, and corrupt archive members are rejected.

## File-backed documents

Choose **New document** and **Upload file** to make a managed file the document's primary content. Optional Markdown notes remain editable. **Replace file** creates a new retained primary-file version; it does not overwrite or remove the prior version.

## Workspace file browser

Open **Knowledge**, then choose **Files** from **Knowledge view**, to search every
primary-file version and attachment you are authorized to read in the active
Workspace. Each row identifies the owning document, file role, media type, retained
size, and creation time. Select the file name to download through the same protected
boundary as the document editor, or open the owning document to continue editing.

Files do not become independent records when they appear in this browser. Their
ownership, authorization, retention, and recovery behavior remain attached to
the document that contains them. The current Files browser lists
legacy-document files; Git-only files are available through their repository
document link and staff download route, not this browser yet.

## PDF viewing

Select **View PDF** to open the self-hosted PDF.js viewer. Page navigation, zoom, text search, accessible page text, keyboard close, and an explicit download fallback remain local to TekDocs. A PDF that passes scanning but cannot be parsed by the viewer is not rendered; the original authorized file remains available for download.

## Downloads

Downloads repeat authorization, scanner-state, retained-size, and SHA-256 checks. Responses are private, forced-download, `no-store`, and `nosniff`. TekDocs supports one byte range so an authorized client can resume or incrementally read a retained file. An invalid or unsatisfiable range fails without returning file bytes.

Successful full and partial reads create value-free audit events. File names, content, checksums, byte ranges, and storage paths are not written to audit metadata.

## Backup and recovery

Managed attachments, primary-file versions, checksums, and retained STATIC publication artifacts are canonical recovery state. Editable Markdown, HTML, PDF, DOCX, and portable ZIP exports are generated when requested and are not separately retained in backups.

Run the documented encrypted backup and recovery process before an upgrade. Before publishing a recovery set, backup checks every retained document attachment and primary-file version against its stored size and SHA-256; a missing or changed file aborts backup. Restore repeats the check before reporting success. Recovery verification checks the retained source bytes and regenerates an editable export without adding it to managed storage.

The network-isolated recovery rehearsal also verifies one client-owned file linked from canonical repository Markdown. It compares the exact editable-bundle digest before backup and after restore and reads the restored file through TekDocs' checksum check. This is evidence for that supported recovery path, not a claim that the editable ZIP itself is a backup or that all legacy document authority has moved to Git.
