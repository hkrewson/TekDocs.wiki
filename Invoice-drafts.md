# Invoice drafts and issuance

TekDocs keeps invoice authoring separate from issuance. A draft has no invoice number and can be edited or deleted by staff with invoice-edit access. Issuing a draft is an irreversible, recently reauthenticated action with its own permission.

## Configure issuance

Open a client Workspace, choose **Accounting**, then choose **Issuance settings**. Record the issuer's legal name, postal address, billing email, default currency, payment terms, and invoice prefix. You can choose whether numbering continues indefinitely or resets for each invoice year.

The prefix identifies a numbering series. Once that series has issued an invoice, its yearly-reset rule cannot be changed. Choose a new prefix to begin a differently configured series.

## Create a draft

Choose **New draft**, enter the invoice and due dates, currency, reference, and optional notes, then add one or more lines. A line can be entered manually or snapshotted from a priced catalog product, service rate, or contract cost. Later changes to the source price do not rewrite the line.

An invoice uses one currency. Remove all lines before changing a draft's currency. Tax is selected per line; TekDocs does not determine jurisdiction, nexus, or the correct tax rate for you.

## Issue an invoice

Review the dates, client, currency, lines, tax, and total, then choose **Issue invoice**. TekDocs requires a recent password or MFA reauthentication and allocates the number only inside the successful issue transaction.

Issuance permanently:

- allocates the next consecutive number from the locked series;
- snapshots issuer, client, line, tax, and total values;
- signs the invoice manifest with the installation's Ed25519 publication key;
- renders and retains a deterministic PDF; and
- blocks invoice, line, and retained-artifact mutation in PostgreSQL.

There is no unissue action or administrative override. Email delivery, client-portal access, PDF download, voiding, and credit notes arrive in later invoicing milestones. Until those workflows exist, an issued invoice remains MSP-private and retained inside TekDocs.

## Current boundary

TekDocs does not process payments, store card data, convert currencies, determine taxes automatically, maintain a general ledger, or create quotes. Resolve any `tekdocs://key/` expression in a line description before issue; invoice lines do not carry document binding contexts.
