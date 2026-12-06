---
name: okta-group-rule-risk-check
description: Use to review Okta group rules for risky auto-assignment, such as rules that add users to admin or app-access groups. Do not use to edit rules.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Read the group rule export (read-only).
2. For each rule, write the condition and the target group.
3. Flag target groups that grant admin roles, app access, or policy exceptions.
4. Flag conditions that match on user-editable attributes.
5. Flag conditions that are too broad (empty or always true).
6. Output: rule, target, risk, advice. Use placeholders for real group and user names.
