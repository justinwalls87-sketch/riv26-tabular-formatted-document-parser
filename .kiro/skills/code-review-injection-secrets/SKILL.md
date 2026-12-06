---
name: code-review-injection-secrets
description: Use for a security-focused code review looking for injection, secrets and unsafe input handling. Do not use for style review.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Read the files (read-only).
2. Search for: hardcoded secrets, string-built SQL, `shell=True` or `Invoke-Expression`, `eval`, unsafe deserialization, path joins with user input.
3. Check input validation at each boundary.
4. Check logs and errors for secrets or personal data.
5. For each finding: file, line, risk, fix.
6. Output: findings by severity, then PASS or FAIL.
