# Imports and migration

Use **Integrations → Imports** in the workspace that will own the records. Supported formats include TekDocs bundles/CSV and mapped ITFlow, IT Glue and Hudu CSV exports.

## Import safely

1. Download the template for the destination record family.
2. Preserve stable source identifiers in `external_key` and map columns to the template.
3. Upload and choose **Preview import**; review all rows before applying.
4. Resolve rejected rows and conflicts. Confirm exact existing-record matches explicitly.
5. Apply the accepted batch and review the result. Stable external keys support repeat imports without creating unrelated duplicates.

Do not combine record families in one CSV or submit credentials. Unsupported attachments use the normal scanned file intake. Cross-workspace relationships and malformed or unsafe archives are rejected.

Copying legacy documents into managed Git is a separate, guarded migration workflow; a copy does not automatically transfer read/write authority.

See [Documentation](Documentation) and [Files and attachments](Files-and-attachments).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/docs/IMPORTS.md).
