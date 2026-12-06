---
name: bot-name-abbreviation
description: Use to shorten a bot name to 24 characters or fewer while keeping the {role}-bot-{subject} pattern. Do not use for agent names, which have no 24 limit.
metadata:
  version: "1.0"
  source: user preference
---

1. Build `{role}-bot-{subject}`.
2. Count characters. If 24 or fewer, done.
3. Shorten the subject first: `cloudformation` to `cf`, `okta-workflows` to `okta-wf`, `terraform` to `tf`.
4. If still long, shorten the role only as a last step. Keep it readable.
5. Check lowercase, hyphens only.
6. Output: final name, character count, abbreviations used.
