---
name: flow-external-http-review
description: Use to review outbound HTTP calls in an exported workflow for data leaving the tenant. Do not use to run or edit the flow.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Read the export (read-only).
2. List each HTTP or API call step: method, host, path.
3. Mark hosts outside the organization's approved list as REVIEW.
4. List what data goes in the body and headers. Flag user data, tokens, and secrets.
5. Check for TLS (https only) and for error handling that logs the body.
6. Output: step, host, data sent, risk. Print no secret values.
