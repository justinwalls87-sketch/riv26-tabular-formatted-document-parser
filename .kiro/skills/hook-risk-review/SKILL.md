---
name: hook-risk-review
description: Use to review Kiro hook files for what they can run, read or send. Do not use to create or enable hooks.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Read the hook file (read-only). Find its trigger event.
2. Write what it runs: a prompt, a shell command, or a script.
3. Flag shell commands that delete, push, deploy, or call the network.
4. Flag output that quotes file content into prompts (injection path).
5. Check the hook does not hide actions or skip approvals.
6. Output: hook, trigger, action, risk, advice.

Hook behavior facts must be cited from official Kiro docs. If unsure, ask researcher-agent-kiro.
