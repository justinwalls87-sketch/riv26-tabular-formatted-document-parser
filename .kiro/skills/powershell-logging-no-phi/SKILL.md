---
name: powershell-logging-no-phi
description: Use when adding logging to PowerShell that may touch user, patient or ticket data. Do not use for scripts with no data handling.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Log actions and counts, not content: "updated 12 accounts", not names.
2. Log IDs only if the user says they are safe. Otherwise hash or omit.
3. Never log secrets, tokens, or full request bodies.
4. Avoid `Start-Transcript` on scripts that handle sensitive data.
5. Write logs to a folder the user names, with limited access.
6. Output: log lines to add, and fields to leave out.
