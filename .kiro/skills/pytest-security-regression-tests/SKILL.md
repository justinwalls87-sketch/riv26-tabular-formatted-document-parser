---
name: pytest-security-regression-tests
description: Use to add pytest tests that keep security fixes from coming back (injection, path escape, secret leaks). Do not use for general unit tests.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. For each fixed weakness, write one test that fails on the old code.
2. Use fake inputs: `../../etc/x`, `'; DROP TABLE x;--`, long strings, empty values.
3. Assert the code rejects them with a clear error.
4. Assert logs and errors contain no secret values (use a dummy secret and check it is absent).
5. Mock the network and file system. Tests must not call real services.
6. Output: test file and the command `pytest -q`.
