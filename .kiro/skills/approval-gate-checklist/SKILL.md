---
name: approval-gate-checklist
description: Use before any step that deletes, sends, deploys, changes permissions or spends money, to confirm it has user approval. Do not use for read-only steps.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Name the action and its target (file, host, branch, account).
2. Ask: can it be undone? If no, approval is required.
3. Ask: does it spend money, credits, or many agent calls? If yes, state the cap.
4. Confirm the target matches what the user said. If it differs, stop and ask.
5. Show a dry run or preview when one exists.
6. Output: action, target, undo plan, cap, and a yes/no question.

Never proceed on silence. Never bypass a required approval.
