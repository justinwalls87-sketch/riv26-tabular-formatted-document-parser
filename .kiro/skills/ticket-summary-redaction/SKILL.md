---
name: ticket-summary-redaction
description: Use to summarize a help desk ticket with PHI and PII removed. Do not use to act on the ticket.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Read the ticket (read-only).
2. Replace names, emails, phone numbers, employee or patient IDs, addresses and device serials with `<USER>`, `<EMAIL>`, `<ID>`.
3. Never copy passwords or codes. Write `<REDACTED>`.
4. Summarize: problem, steps tried, current state, next step.
5. Suggest Tier 1 steps. Mark any that change an account as "needs approval".
6. Output: the redacted summary only.
