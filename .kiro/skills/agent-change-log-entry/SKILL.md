---
name: agent-change-log-entry
description: Use to write a short change log entry after an agent or skill file changes. Do not use to make the change.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Collect: file name, date, who asked, what changed, why.
2. Write one entry: `YYYY-MM-DD | file | change | reason | tested how`.
3. List tool or permission changes on their own line.
4. Add the rollback step: the backup path or the previous version.
5. Never include secrets, account IDs, or personal data.
6. Output: the entry, ready to append to the log the user names.
