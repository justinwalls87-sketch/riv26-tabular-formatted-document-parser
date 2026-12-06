---
name: skill-steering-power-guide
description: Use when deciding whether new guidance should be a Kiro skill, a steering file, or a power. Do not use to write the file itself.
metadata:
  version: "1.0"
  source: https://kiro.dev/docs/skills/
---

Per the Kiro skills page: skills are portable and load on demand. Steering is Kiro-specific context (always, auto, fileMatch, manual). Powers bundle MCP tools with knowledge.

1. Ask: is it a repeatable procedure used by several agents? Choose a skill.
2. Ask: is it a standing project rule that must always apply? Choose steering.
3. Ask: does it need MCP tools plus docs? Choose a power, and flag the tool access for review.
4. Output: choice, one-line reason, and who should load it.

Read-only. A skill never grants tools. If the page is out of date, ask researcher-agent-kiro.
