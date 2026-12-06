---
name: cfn-encryption-defaults
description: Use to set encryption and public-access defaults for S3, EBS and RDS resources in CloudFormation. Do not use for Terraform.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. S3: set bucket encryption, block all public access, require TLS in the bucket policy, enable versioning if data matters.
2. EBS: set `Encrypted: true`.
3. RDS: set `StorageEncrypted: true`, `PubliclyAccessible: false`.
4. Prefer a customer managed KMS key for sensitive data. Use `!Ref` to the key, not a literal ARN.
5. Check property names in the AWS CloudFormation resource reference and cite the URL.
6. Output: resource snippets and a checklist of what each setting protects.
