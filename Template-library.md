# Template library

The template library is part of the TekDocs 1.0 Git-backed documentation workflow.
Automated validation is recorded in the application's template migration slice;
production availability depends on the deployed release. See [[Documentation]]
for the complete documentation workflow.

## Create a document from an MSP template

Open Documentation in the intended client Workspace, choose **Templates from
your MSP**, and search the approved library. Choose **Use template**, name the
client document, review each section, then choose **Create document**.

The introduction is copied. For later sections:

- **Copy once** creates client-owned text that can be edited independently.
- **Keep updated** follows the source section's current text.
- **Keep this version** keeps the selected source text until you explicitly
  update it or make it a local copy.

If the source changes after review, review the template again before creating
the document. An unavailable source has no cached-content fallback.

## Review enrolled document updates

Open the enrolled document and choose **Check template updates**. Review the
available version, additions, changes, removals and conflicts. Choose the behavior
for new sections, then **Apply update**. Independent local changes are preserved;
conflicting copies require review before the update can proceed.

To edit a borrowed section independently, choose its **Make … a local copy**
action. The copy keeps the selected text and its provenance. This does not change
the shared source or other enrolled documents.

Failed or denied changes preserve the open review. Review the current state after
a stale-content message; writes are never retried automatically. Account and
Workspace permissions apply to every action. Client-portal editing is outside
this development slice.

## Publications and files

Publication history retains earlier signed versions and their PDF downloads.
Later template changes do not change those retained publications. New internal
publications capture the reviewed source text and their own retained files.
Template copies retain primary-file versions under new client-owned identities.

A missing Git source produces an availability message. Contact the maintainer
rather than treating an empty view as an empty document. Operator migration and
recovery steps are kept in internal engineering guidance.
