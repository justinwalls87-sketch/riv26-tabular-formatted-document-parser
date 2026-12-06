---
name: least-privilege-tool-allowlist
description: Use when designing the tool allowlist for a new agent so it gets only what its one job needs. Do not use to review an existing agent (use mcp-tool-scope-review).
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. State the agent's one job in one sentence.
2. List the actions the job needs: read, write, run, call another agent.
3. Map each action to the smallest tool that does it.
4. Mark read-only tools as allowed. Mark write, shell, and spawn tools as ask-first.
5. Deny paths to `.ssh`, `.aws`, `.env`, and agent folders.
6. Output: allow list, ask list, deny list.

The list is a proposal. creator-agent writes the agent file.
