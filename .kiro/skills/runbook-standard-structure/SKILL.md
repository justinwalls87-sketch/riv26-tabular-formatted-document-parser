---
name: runbook-standard-structure
description: Use to lay out a runbook in Markdown with purpose, prerequisites, steps, verification and rollback. Do not use for user guides.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

Sections, in order:
1. Purpose and when to use it.
2. Owner and last review date.
3. Prerequisites: access, tools, approvals.
4. Steps: numbered, one action each, with the exact command in a code block.
5. Verification: how to confirm it worked, with expected output.
6. Rollback: how to undo each change step.
7. Escalation: who to call.

Mark state-changing steps "CHANGES STATE" and say what approval is needed. No secrets in the runbook; name the vault.
