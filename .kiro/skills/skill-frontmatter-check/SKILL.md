---
name: skill-frontmatter-check
description: Use to check a SKILL.md file's frontmatter against the documented Kiro fields before install. Do not use to write or edit skills.
metadata:
  version: "1.0"
  source: https://kiro.dev/docs/skills/
---

1. Open the SKILL.md. Read only.
2. Check `name`: present, lowercase letters, digits and hyphens only, at most 64 characters, equal to the folder name.
3. Check `description`: present, at most 1024 characters, says when to use AND when not to.
4. Check optional fields are only `license`, `compatibility`, `metadata`.
5. Scan the body for secrets, tokens, real account IDs, PHI or PII, scripts, downloads.
6. Output a table: check, pass or fail, line. End with PASS or FAIL.

Format facts come from https://kiro.dev/docs/skills/. If that page changed, stop and ask researcher-agent-kiro.
