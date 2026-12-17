---
title: "Method notes [catalog]"
description: "Method notes catalog: (1) the \"2026 Discontinued Products\" tag is readable from a snapshot's product JSON and is a delist signal — check it on future delist work (new lead (842)). (2) Per-page…"
tags:
  - hardware
  - lead
  - catalog
confidence: "lead"
source: "hardware_lore.md"
---

*Confidence: lead · Source: [[hardware|Hardware lore]]*

**[[aliases/method-notes|[[lineages/method-note|Method note]]s]] [catalog]:** (1) the "2026 Discontinued Products" tag is readable from a snapshot's product JSON and is a delist signal — check it on future delist work (new lead (842)). (2) Per-page Stirling diffs show phantom gone/added churn — page boundaries shift when products are created/deleted; always diff the UNION of handles across p1–p4, never page-by-page (the 7 genuine delists this run were exactly the union-level gone set). (3) Snapshot-read trap: the 2026-04-29 beard-balm capture is gzip bytes — gunzip before reading (same trap as the 2023 TOBS stick capture).
