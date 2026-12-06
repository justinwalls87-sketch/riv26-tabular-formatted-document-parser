---
name: agent-resources-scope-review
description: Use to review a custom agent's `resources` field and `skill://` URIs for over-broad scope. Do not use to edit agent files.
metadata:
  version: "1.0"
  source: https://kiro.dev/docs/skills/
---

Per the Kiro skills page, skills are assigned to custom agents with `skill://` URIs in `resources`.

1. Read the agent file (read-only). Never edit it.
2. List every `resources` entry.
3. Flag globs that load more than needed, such as `skill://~/.kiro/skills/*/SKILL.md` for a narrow agent.
4. Flag paths outside the project, and any path to secrets, `.ssh`, `.aws` or `.env`.
5. Suggest the smallest list of exact skill paths.
6. Output: entry, risk (low/med/high), suggested change.

Changes to agent files go through creator-agent. This skill only reports.
