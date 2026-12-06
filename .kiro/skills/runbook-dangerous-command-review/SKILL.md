---
name: runbook-dangerous-command-review
description: Use to review a runbook for dangerous commands, missing approvals and missing rollback. Do not use to run the runbook.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Read the runbook (read-only).
2. Flag commands that delete, overwrite, force, disable, or run on production: `rm -rf`, `Remove-Item -Recurse -Force`, `terraform apply`, `DROP`, `--force`.
3. For each flag, check there is an approval line, a preview or dry run, and a rollback.
4. Check for secrets in commands. Look for pasted tokens.
5. Check each step has a verification.
6. Output: step, command, issue, fix. End with PASS or FAIL.
