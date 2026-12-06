---
name: coder-spawn-limit-check
description: Use to check that a coder agent may call only researcher-agent-* agents. Do not use for other agent types.
metadata:
  version: "1.0"
  source: user preference
---

1. Read the coder agent's prompt and tool list (read-only).
2. Find the rule about which agents it may spawn.
3. Pass only if the rule says names must start with `researcher-agent-` and it must check the name before each call.
4. Check for a cap on calls per task and a ban on sending secrets, PHI or PII.
5. Note: a name check in the prompt is a soft guard. The approval prompt is the real guard.
6. Output: PASS or FAIL, and the missing lines.
