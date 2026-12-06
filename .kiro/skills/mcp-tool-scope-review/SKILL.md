---
name: mcp-tool-scope-review
description: Use to review which MCP servers and tools an agent can call and cut them to least privilege. Do not use to install or enable MCP servers.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Read the agent's tool and allowed-tool lists (read-only).
2. For each tool, write: what it reads, what it changes, whether it reaches the network.
3. Mark tools that write, delete, send, or spend as HIGH.
4. Compare to the agent's one job. Tools not needed for that job are candidates to remove.
5. Check that HIGH tools need approval, not auto-allow.
6. Output: tool, risk, keep or remove, reason.

Never enable a tool yourself. Hand changes to the user or creator-agent.
