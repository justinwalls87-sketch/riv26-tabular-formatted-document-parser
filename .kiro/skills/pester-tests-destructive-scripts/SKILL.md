---
name: pester-tests-destructive-scripts
description: Use to write Pester tests for PowerShell scripts that delete or change things, proving -WhatIf changes nothing. Do not use for read-only scripts.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Use a temporary test folder (`$TestDrive`). Never touch real paths.
2. Test: with `-WhatIf`, nothing changes.
3. Test: without `-WhatIf` and with confirmation, only the intended items change.
4. Test: the batch cap stops at the limit.
5. Test: bad input (empty, `..\`, wildcards) is rejected.
6. Mock cmdlets that reach the network or the directory service.
7. Output: the test file and `Invoke-Pester`.
