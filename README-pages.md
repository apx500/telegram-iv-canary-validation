# Telegram Instant View Embed Canary Validation

Benign security-research test pages owned by the researcher, used to validate
how Telegram Instant View handles embedded frames.

- `iv-canary.html` — canary article. Its embedded frame only writes a marker
  (`IV-CANARY-EXECUTED`) into the parent page title if it executes in the
  parent origin. It does not read credentials, does not exfiltrate anything,
  and does not contact any third party.
- `iv-control.html` — control article with an ordinary https embed. No marker
  should appear.

These pages contain no tracking, no data collection, and no harmful payload.
