---
title: "Method notes [catalog] (hardware 6)"
description: "Method notes catalog: extraction regex must allow '}' between name and price (the brand object closes) — use .{0,400}?, never ^}; my first pass returned NOT FOUND on three genuine files. The…"
tags:
  - hardware
  - unknown
  - catalog
confidence: "unknown"
source: "hardware_lore.md"
---

*Confidence: unknown · Source: [[hardware|Hardware lore]]*

**[[hardware/method-notes-catalog|[[aliases/method-notes|[[lineages/method-note|Method note]]s]] [catalog]]]:** extraction regex must allow '}' between name and price (the brand object closes) — use `.{0,400}?`, never `[^}]`; my first pass returned NOT FOUND on three genuine files. The review-date genuineness check must sort CHRONOLOGICALLY (month-name map), not alphabetically — sorted() put "Mar 28" after "Apr 26".
