---
name: python-input-validation-boundaries
description: Use when Python code takes input from files, users, APIs or the command line. Do not use for purely internal calls.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. List each trust boundary: argv, files, HTTP, env, database.
2. Validate type, length, range, and allowed characters at that boundary.
3. Use an allow list, not a block list.
4. Resolve file paths and check they stay inside the allowed folder.
5. Use parameterized queries. Never build SQL or shell text from input.
6. Raise clear errors. Do not echo raw input into logs.
7. Output: validation added per boundary, and tests for bad input.
