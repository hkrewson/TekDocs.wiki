# Notifications

Notifications and reminders help users follow changes and deadlines they are authorized to see. Mail delivery and application access remain separate: receiving a notice does not grant access to its source record.

## Operate delivery

Configure mail through the supported deployment or administration workflow and verify a test message before relying on invitations or reminders. Review delivery state and retry/dead-letter information where available. Correct configuration or recipient problems before repeating a failed action.

Keep notification preferences, source ownership and reminder recipients current. Delivery rechecks applicable authorization; do not forward private links to users who lack access.

Avoid putting credentials or sensitive source content into diagnostic logs. Check sanitized application delivery results and the mail provider's delivery records rather than copying raw message or authentication payloads.

See [Account security](Account-security), [Domains and certificates](Domains-and-certificates) and [People and access](People-and-access).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/README.md).
