---
name: cite-or-stop-official-docs
description: Use when an answer states a vendor fact (Kiro, AWS, Okta, Terraform) that must carry an official source URL. Do not use for opinions, plans, or facts from the user's own files.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. List each vendor fact in the draft answer.
2. For each fact, find an official vendor URL (vendor docs domain). Blogs and forums do not count.
3. If a fact has no official URL, remove it or write "no official source found".
4. Put the URL next to the fact as a Markdown link.
5. Label your own ideas as "own idea".
6. Output: facts with links, then a short list of unsourced items.

Read-only. Never guess a URL. If you cannot browse, ask the matching researcher-agent-* with one question.
