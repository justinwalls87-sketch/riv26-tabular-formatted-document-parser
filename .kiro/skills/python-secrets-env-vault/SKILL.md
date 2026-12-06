---
name: python-secrets-env-vault
description: Use when writing or reviewing Python that needs a password, token or key. Do not use for non-secret config.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Never put a secret in code, tests, logs, or examples.
2. Read secrets from an environment variable or a vault client at run time. Fail with a clear error if missing.
3. Use placeholders in docs: `os.environ["SERVICE_TOKEN"]`.
4. Never print or log the value. Mask it in error messages.
5. Add `.env` to `.gitignore`. Do not read `.env` files in tests.
6. Output: the code change and a list of where each real value must live.
