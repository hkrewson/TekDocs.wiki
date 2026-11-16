# Invoices

Invoices support reviewable drafts and immutable issued records with retained PDFs, lifecycle history, exports and delivery history. They are a bounded issuance capability, not a general ledger or payment processor.

## Prepare and issue

Open a client workspace, choose **Business**, then **Invoices**. Search, status
filters, columns, and paging operate on the invoice collection. **New draft** is
the primary collection action. Authorized users can use **Invoice view** to work
with recurring schedules; the selected view survives refresh and browser
history. Opening an invoice leaves the recurring-schedule view and focuses the
chosen record.

Create the draft for the intended client. Review sender and bill-to details, billing units, lines, pricing and payment instructions before issuance. Use the supported revision workflow when an issued invoice needs a linked correction rather than treating the issued record as an editable draft.

Review export and delivery results separately from issuance. Client portal access is limited to the exact authorized client; a delivery attempt does not itself grant portal access or prove receipt.

Keep accounting reconciliation and payment processing in their authoritative systems.

See [Stock](Stock), [Services and contracts](Services-and-contracts) and [Product boundaries](Product-boundaries).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/README.md).
