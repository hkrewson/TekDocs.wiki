# Domains and certificates

Domain records retain registration, renewal ownership and related hostnames. Monitoring adds source-attributed observations and check history; entered ownership and renewal facts remain distinct from remotely observed values.

## Review monitoring

Open **Operations → Domains** to review registration records or
**Operations → Certificates** to work from monitored TLS endpoints. Search stays
visible, and Domain status is available from **Filters**. Select a domain to open
its record and monitoring evidence without losing the collection state.

Confirm the domain or hostname belongs to the active workspace. Review dates, responsibility and monitoring configuration. When a check reports a change or failure, inspect its time and status before changing the documented record. A stale observation is not current verification.

Certificate checks report bounded metadata and trust/hostname results. They are monitoring evidence, not certificate issuance or renewal automation. Supported monitoring destinations are constrained by the application's egress policy; private or unsupported endpoints may be rejected.

Keep reminder recipients and ownership current so a recorded deadline has an accountable response.

See [Notifications](Notifications) and [Security model](Security-model).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/README.md).
