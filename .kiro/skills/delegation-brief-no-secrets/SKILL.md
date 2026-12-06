---
name: delegation-brief-no-secrets
description: Use before sending a task to another agent, to write a short brief with no secrets, PHI or PII. Do not use for user-facing replies.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Write the goal in one sentence.
2. Add one reason in one line.
3. Name the folder or inputs the agent may use. Use paths, not file contents.
4. Scan for tokens, keys, passwords, account IDs, names, emails, patient data. Replace each with a placeholder like `<ACCOUNT_ID>`.
5. State the output you expect and the stop condition.
6. Output: the brief only.
