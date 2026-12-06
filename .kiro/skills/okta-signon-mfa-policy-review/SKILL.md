---
name: okta-signon-mfa-policy-review
description: Use to review an exported Okta sign-on or MFA policy for weak settings. Do not use to change policies.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Read the policy export (read-only).
2. Check: MFA required for admins, MFA required for remote or new devices, session lifetime, factor types allowed, fallback rules.
3. Flag rules that allow password-only access, or allow weak factors with no reason.
4. Flag rule order problems: a broad allow rule above a strict one.
5. Output: setting, finding, risk, suggested change. Cite official Okta docs for any claim.

Suggestions only. The Okta admin applies changes.
