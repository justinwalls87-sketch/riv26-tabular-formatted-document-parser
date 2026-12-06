---
name: model-credit-budgeting
description: Use before a multi-agent task to set a cap on agent calls and model credits. Do not use for single quick answers.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. List the planned agent calls: researcher, writer, reviewer.
2. Count them. Add a rule: retries need the user's yes.
3. Set a hard cap (for example 5 spawns per task) and show it in the plan.
4. Flag loops, fan-outs, and long-running goals as cost risks.
5. Stop at the cap and report what is left.
6. Output: planned calls, cap, risk notes. Do not invent credit prices; none are documented.
