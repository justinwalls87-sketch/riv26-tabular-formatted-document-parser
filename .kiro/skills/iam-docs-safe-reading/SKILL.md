---
name: iam-docs-safe-reading
description: Use when answering questions from AWS IAM documentation without touching a live account. Do not use to change IAM or run aws commands.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Use only official AWS documentation pages. Record each URL.
2. Answer from the docs. Do not run `aws` commands or read credential files.
3. Quote action names and condition keys exactly as the docs show them.
4. Flag wildcards (`*`) in examples as "needs narrowing".
5. If the docs do not answer it, say so.
6. Output: answer, URLs, open questions.

Placeholders only: `<ACCOUNT_ID>`, `<ROLE_NAME>`.
