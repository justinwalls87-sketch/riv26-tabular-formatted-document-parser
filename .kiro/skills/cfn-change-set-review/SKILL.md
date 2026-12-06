---
name: cfn-change-set-review
description: Use to review a CloudFormation change set summary before anyone applies it. Do not use to create or execute change sets.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Read the change set text the user gives you (read-only).
2. List every Remove and every Replacement. Mark them HIGH.
3. Flag changes to IAM, security groups, KMS keys, databases and buckets.
4. Check deletion policies and whether data would be lost.
5. Say what to verify or back up first.
6. Output: change, action, risk, advice. End with "ready" or "not ready".

The user decides and runs the deploy. Never apply it.
