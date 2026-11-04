# Git-native monitored sources

New Git-backed documents can monitor a public HTTPS Markdown or HTML source
without first creating a legacy document.

Open the document in **Repository content**, choose **Web source**, enter the
public HTTPS URL and source format, then save. **Check now** retains an observation
but does not change the document. Review the displayed difference before applying
it.

TekDocs refuses an automatic replacement when the document has local edits or
the source/settings changed after review. Integrate the remote text manually in
the editor, save it, then reopen Web source. A changed unapplied observation also
blocks new publication evidence.

Source URLs must pass the normal public-network egress checks. Redirects,
credentials in URLs, private/reserved addresses, oversized responses and
unsupported content types are refused. Settings and observation history remain
database workflow state; they are not embedded in Markdown or transferred by a
Markdown document copy.
