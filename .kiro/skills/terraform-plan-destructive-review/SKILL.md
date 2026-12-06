---
name: terraform-plan-destructive-review
description: Use to review `terraform plan` output for destroys, replacements and risky changes before anyone applies. Do not use to run plan or apply.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Read the plan text the user gives you (read-only).
2. List every resource marked destroy or "must be replaced". Mark HIGH.
3. Flag changes to IAM, networking, encryption, databases, and storage.
4. Check for unexpected drift: changes the code did not ask for.
5. Say what to back up or verify first.
6. Output: resource, action, risk, advice. End with "ready" or "not ready".

The user runs apply. Never run it.
