---
name: powershell-whatif-confirm-patterns
description: Use when a PowerShell script changes state (delete, move, set, stop). Do not use for read-only scripts.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Add `[CmdletBinding(SupportsShouldProcess, ConfirmImpact='High')]`.
2. Wrap every change in `if ($PSCmdlet.ShouldProcess($target, $action)) { ... }`.
3. Default to preview. Document `-WhatIf` in the help.
4. Add a batch cap parameter, such as `-MaxItems`, with a safe default.
5. Never pass `-Force` or `-Confirm:$false` by default.
6. Output: the pattern in the script and an example `-WhatIf` run command.
