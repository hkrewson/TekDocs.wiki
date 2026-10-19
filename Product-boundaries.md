# Product boundaries

TekDocs is a self-hosted MSP documentation and inventory platform. It connects operational records, authored knowledge, retained publications and scoped access within one MSP installation.

## What it is not

- A password vault: it stores credential references, not customer credential values.
- A PSA, ticketing system, RMM, MDM or network controller: supported integrations project bounded external information.
- A general ledger or payment processor: invoices provide bounded issuance and accounting handoff.
- A compliance certification service: controls and evidence record claims and decisions, not independent assurance.

Managed local Git stores supported authored content; PostgreSQL retains authorization, workflow and operational state. Optional remote replication does not replace a complete recovery set. The legacy-to-repository authority handoff remains an explicit reviewed transition.

Version numbers identify tested development checkpoints. Consult the release record and known limitations before deploying.

See [Release record](Release-record), [Compatibility](Compatibility) and [Security model](Security-model).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/README.md).
