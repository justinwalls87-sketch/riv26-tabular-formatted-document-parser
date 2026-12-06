---
name: flow-export-secret-scan
description: Use to scan an exported Okta Workflow or similar export for secrets, tokens and personal data. Do not use to fix or rotate secrets.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Read the export (read-only).
2. Look for: API tokens, bearer headers, client secrets, passwords, private keys, webhook URLs with keys, emails, tenant names.
3. For each hit, give the line or step name. Never print the value. Show `<REDACTED>`.
4. Rate each: high (live secret), medium (identifier), low (placeholder).
5. Advise: move secrets to the connection or vault, and rotate any high hit.
6. Output: table of location, type, rating.
