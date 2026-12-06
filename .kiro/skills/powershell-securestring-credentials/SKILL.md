---
name: powershell-securestring-credentials
description: Use when a PowerShell script needs a password, token or credential. Do not use for non-secret settings.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Never hardcode a secret or store it in plain text.
2. Take a `[PSCredential]` or `[SecureString]` parameter, or read from a secret store or environment variable.
3. Never use `ConvertTo-SecureString -AsPlainText` with a literal value.
4. Never write the value to the console, logs, or transcripts.
5. Do not save credentials to disk. If needed, use a vault the user names.
6. Output: the script change and where each real value must live.
