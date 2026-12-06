---
name: python-safe-subprocess
description: Use when Python must run an external program. Do not use if a Python library can do the job.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Prefer a library over a subprocess.
2. Pass the command as a list. Never use `shell=True`.
3. Never put untrusted input in the command. If you must, validate it against an allow list first.
4. Set `timeout=`, `check=True`, and capture output.
5. Use a fixed program name or full path, not a user-supplied one.
6. Do not pass secrets on the command line. Use environment variables.
7. Output: the call, and the tests for bad input.
