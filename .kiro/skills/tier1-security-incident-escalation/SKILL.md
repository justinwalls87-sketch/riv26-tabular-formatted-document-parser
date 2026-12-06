---
name: tier1-security-incident-escalation
description: Use at Tier 1 to decide if a ticket looks like a security incident and must go to the security team. Do not use to investigate or contain.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Check for signs: phishing click, lost device, unknown MFA prompts, account lockouts in bulk, exposed password or token, malware alert.
2. If any sign is present, mark ESCALATE.
3. Tell the user to stop and not delete evidence.
4. Write the handoff: time, who reported, what was seen, steps already taken. No secrets or personal data.
5. Never ask the user to share a password or code.
6. Output: ESCALATE or NORMAL, and the handoff note.

Use the organization's own escalation path and contacts.
