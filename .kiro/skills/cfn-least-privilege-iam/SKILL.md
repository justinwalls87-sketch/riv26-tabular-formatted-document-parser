---
name: cfn-least-privilege-iam
description: Use when writing or reviewing IAM roles and policies in CloudFormation templates. Do not use for Terraform.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. List what the resource must do, as actions on named resources.
2. Write policies with exact actions. Avoid `Action: "*"` and `Resource: "*"` unless the API needs it, and then add a comment why.
3. Scope with ARNs built from `!Sub` and `AWS::AccountId`, not literal IDs.
4. Add conditions where useful (source account, tags, encryption).
5. Avoid `iam:PassRole` on `*` and avoid admin managed policies.
6. Output: policy, and a table of each action and why it is needed.

Cite AWS docs for action names. Review only; never deploy.
