---
name: agent-naming-convention
description: Use to name or check names of agents and bots with the {role}-{agent|bot}-{subject} pattern. Do not use for file or folder names.
metadata:
  version: "1.0"
  source: user preference
---

1. Pick a role: researcher, writer, coder, reviewer, orchestrator, explainer, helper.
2. Pick the type: `agent` or `bot`.
3. Pick a short subject: `aws`, `okta`, `cf`, `terraform`, `runbook`, `skill`.
4. Join: `{role}-{type}-{subject}`, lowercase, hyphens only. Example: `researcher-agent-aws`.
5. Use `writer`, never `drafter`.
6. Bot names must be 24 characters or fewer. Abbreviate the subject if needed.
7. Output: the name and its length.
