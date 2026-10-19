# Compatibility

The intended 1.x compatibility contract covers the public v1 API, retained publication/export formats and managed Markdown repository format. It is not a claim that the current development candidate has completed every 1.0 release requirement.

## Operator expectations

Django migrations are the schema authority. Use supported upgrade paths and restore a backup with the version and compatible keys that produced it before upgrading normally. A backup is not a cross-version import format.

Stable document, fragment and entity identifiers must survive supported moves and migrations. Pinned revision references and retained publication identities must not silently point to different content. New API or artifact fields should be additive or explicitly versioned; deprecations require a documented replacement and migration path.

Consult the release-specific record for maintained-browser evidence and any exceptions. A passing automated browser suite does not replace deployment-specific integration or assistive-technology acceptance.

See [Upgrade and rollback](Upgrade-and-rollback) and [API v1](API-v1).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/docs/COMPATIBILITY.md).
