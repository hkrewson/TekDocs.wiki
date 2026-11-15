# Copy current documents to Markdown

This small operator tool supports a manual move for an installation with a few
documents. It copies documents and templates returned by ordinary document
search across the MSP Workspace and accessible organization Workspaces. It uses
the normal API permissions and does not change or delete authored documents.
Normal editable exports may create `document.exported` audit events.

The November 2 discovery correction cross-checks ordinary search with the
repository document inventory, deduplicates by Workspace/content identity, and
excludes retained archived/shadow copies from native-only fallback. Unknown
ownership on an omitted older-server entry, stale indexes, count/page drift or
failed requests make the export incomplete. This corrects the earlier native
omission; [implementation and evidence](https://github.com/hkrewson/TekDocs/blob/main/planning/git-native-discovery-export.md)
track local validation and the remaining hosted gate. Install the corrected
server before using this as a complete current-document inventory. Review counts
and copies even after a successful run; permissions can still hide documents.

Run with Python 3.11 or newer from the TekDocs checkout:

```sh
python3 scripts/export_documents_markdown.py \
  --url https://docs.example.com \
  --output "$HOME/Desktop/TekDocs-document-copy"
```

Replace the example origin with your installation's HTTPS address. The script
prompts privately for a personal or service API token. Use an account/token
allowed to list Workspaces and read/export the intended documents. Do not paste
the token into a command or send it in chat. Automation may supply
`TEKDOCS_API_TOKEN` through protected environment configuration. No additional
Python packages are needed.

Choose a **new** directory whose parent already exists, outside any public Git
checkout or shared folder. Existing destinations are refused. The directory and
files are created with private permissions. Markdown filenames include the
Workspace and document ID so matching titles cannot overwrite each other.

`index.json` records saved filenames, titles, checksums, empty documents, native
Git rendering findings and failures. Exit status 1 means the export did not
complete; successful copies remain available. Missing permissions, stale Git
indexes and export conflicts are reported rather than bypassed. An empty or
zero-document export requires review even when no API request failed. Reference
documents visible in multiple Workspaces may produce multiple scoped copies.

## Review before a manual move

Open each Markdown file and compare it with the document in TekDocs. Check the
index for failures, empty files and findings. Confirm the count against the
documents you expect; the token cannot report documents it cannot see. Avoid
editing documents while exporting because this is a sequence of reads, not an
installation-wide snapshot.

Older and promoted documents use the editable Markdown export, including its
normal snapshot resolution. Native Git-only documents fall back to the current
repository composition; these entries are labelled in the index and can retain
TekDocs key, entity and file references. Inspect these references and copy any
required values manually before retiring the source installation.

This is **not a complete backup or automatic migration**. It does not include
older revisions, independent reusable fragments, signed publication records,
PDFs, attachments, primary-file versions, rendered diagrams, permissions or
publication history. File-backed documents may contain little or no Markdown.
Download any files or published PDFs you want separately. Existing file links
will not necessarily work in a new installation. Keep the source installation
and its normal backup until you have reviewed the copies; this tool performs no
reset, deletion, import, commit, push or deployment.

## Validation

The focused HTTP-boundary tests use synthetic documents and cover both legacy
and Git-native reads, promoted editable exports, pagination, matching titles,
empty documents, denied discovery, partial failure, refused redirects, wrong
response types, private permissions and existing-directory protection:

```sh
python3 -m unittest scripts.tests.test_export_documents_markdown -v
```

The broader operator-tool gate is `make test-automated-security-review-gate`.
