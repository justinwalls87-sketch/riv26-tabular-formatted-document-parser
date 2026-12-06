---
name: okta-workflow-plain-explainer
description: Use to explain an exported Okta Workflow in plain words: trigger, steps, outputs. Do not use to edit, import or run a flow.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Read the exported file (read-only).
2. Name the trigger in one line.
3. List each step in order: what it reads, what it changes, what it calls outside Okta.
4. Name the final result.
5. Mark any step that changes users, groups, or apps as CHANGES STATE.
6. Output: short numbered list in plain words, then a one-line risk note.

Never print secrets or user data found in the file. Use placeholders.
