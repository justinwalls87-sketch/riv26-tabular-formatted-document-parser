---
name: review-severity-report-format
description: Use to format review findings with severity levels and a clear verdict. Do not use to find the issues.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Levels: CRITICAL (secret exposed, data loss, bypassed approval), HIGH, MEDIUM, LOW.
2. One row per finding: id, severity, location, what is wrong, fix.
3. Sort by severity.
4. Verdict: FAIL if any CRITICAL or HIGH. PASS with notes if only MEDIUM or LOW.
5. Never hide or soften a FAIL.
6. Output: verdict first, then the table, then what to retest.
