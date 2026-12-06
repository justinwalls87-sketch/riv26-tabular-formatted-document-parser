---
name: draft-then-install-workflow
description: Use when an agent file or skill cannot be written into a protected folder. Saves a draft in the workspace and gives one install command. Do not use to get around a protection rule.
metadata:
  version: "1.0"
  source: user preference
---

1. Confirm the target folder is write-protected. Do not try another tool to get around it.
2. Save the file as `NAME.draft.json` (agents) or a folder of drafts (skills) in the workspace folder the user named.
3. Write one PowerShell `Copy-Item` command that installs it. Show the source and target.
4. Tell the user to back up any file the command would overwrite.
5. Output: draft path, install command, what to test.

The user runs the command. Never run it yourself.
