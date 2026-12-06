---
name: staff-guide-safe-screenshots
description: Use when a staff guide includes screenshots, to keep real data out of them. Do not use for text-only guides.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Use a test account and fake data for every screenshot.
2. Check each image for: names, emails, IDs, tenant URLs, tokens, QR codes, browser tabs.
3. Blur or crop what remains. Blur is a last step; prefer fake data.
4. Add alt text that describes the step, not the data.
5. Number the steps in plain words, one action each.
6. Output: screenshot list with a pass or fail per image.
