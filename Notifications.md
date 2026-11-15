# Notifications

Notifications and reminders help users follow changes and deadlines they are authorized to see. Mail delivery and application access remain separate: receiving a notice does not grant access to its source record.

## Operate delivery

Configure mail through the supported deployment or administration workflow and verify a test message before relying on invitations or reminders. Review delivery state and retry/dead-letter information where available. Correct configuration or recipient problems before repeating a failed action.

Keep notification preferences, source ownership and reminder recipients current. Delivery rechecks applicable authorization; do not forward private links to users who lack access.

Avoid putting credentials or sensitive source content into diagnostic logs. Check sanitized application delivery results and the mail provider's delivery records rather than copying raw message or authentication payloads.

See [Account security](Account-security), [Domains and certificates](Domains-and-certificates) and [People and access](People-and-access).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/README.md).

## Historical failed acceptance evidence

The synthetic workspace acceptance journey retains bounded worker/scheduler/queue
state, recent outbox task signals and read-only aggregate delivery/inbox counts
before failed-run teardown. These diagnostics omit message values, recipient and
record identifiers, credentials and raw worker logs. Unavailable evidence is
reported explicitly. The post-0.9.17 CI missing-notification cause remains unknown;
passing replays and added diagnostics do not establish an application fix.

Diagnostic source `844d3673` passed Build 41322102488 on attempt 1, including the
unchanged workspace notification assertion, five publication/server journeys and
production-image scans. The original missing-notification cause remains open.
Published 0.9.17 identities and production were not changed by this follow-up.

## Historical publication CI lifetime investigation

Build 41325634983 passed workspace notifications, then publication acceptance
failed. A controlled real HTTP probe returned 200 before and 502 after 245 seconds
because the server fixture had only a 240-second whole-suite lifetime. The
correction shares a bounded 15-minute browser suite budget plus one minute for
controller handoff, retaining 120 seconds per case and zero retries. Independent
history/template cohorts become separate cases with all assertions preserved.
Corrected delayed HTTP replay stayed healthy after 245 seconds; all six browser
cases and original server verification passed with zero retries. The standard
publication Make gate separately passed six cases and server verification. Both
source-review axes are clear. Exact source `34f7b864fcadb2bd67cedce0975e614a486cb6d6`
was pushed directly to main. [Build 41330683643](https://github.com/hkrewson/TekDocs/actions/runs/41330683643)
passed on attempt 1: all seventeen database groups, 89% backend coverage, 793
frontend cases, Chromium and diagram gates, workspace notifications (4.5 minutes),
six publication cases (4.4 minutes, zero retries), original retained/server
verification, production-container rehearsal and vulnerability scans. The browser
suite exceeded the old 240-second server lifetime and passed with this fix.
This establishes a separate harness defect;
the original portal-notification cause remains unknown. No release identity or
production deployment changes.
