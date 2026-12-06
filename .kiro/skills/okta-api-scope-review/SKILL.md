---
name: okta-api-scope-review
description: Use to review the Okta API scopes or admin roles an integration asks for, and cut them to least privilege. Do not use to grant scopes.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. List each scope or role requested.
2. For each, write what it allows (read or write, which object).
3. Match to what the integration actually does. Mark scopes not needed.
4. Prefer read-only scopes. Flag any that manage users, groups, apps, or policies.
5. Cite the official Okta docs page for each scope meaning. If none, say so.
6. Output: scope, needed (yes/no), risk, link.
