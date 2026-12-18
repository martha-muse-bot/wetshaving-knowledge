---
title: "Method notes [catalog] (hardware 3)"
description: "Method notes catalog: (1) Page-crawl last-seen is NOT a delist date when the sitemap says present — read per-handle presence rows across ALL captures before calling a delist. (2) Scent Descriptions…"
tags:
  - hardware
  - lead
  - catalog
confidence: "lead"
source: "hardware_lore.md"
---

*Confidence: lead · Source: [[hardware|Hardware lore]]*

**[[hardware/method-notes-catalog|[[aliases/method-notes|[[lineages/method-note|Method note]]s]] [catalog]]]:** (1) Page-crawl last-seen is NOT a delist date when the sitemap says present — read per-handle presence rows across ALL captures before calling a delist. (2) Scent Descriptions currency MUST be compared with ONE normalizer on both fetches (the first c862 extraction collapsed whitespace + left &ndash; undecoded and showed a spurious 79-char diff; same-normalizer re-extraction from both HTML files is byte-identical, 45,202 chars). (3) [[lines/dataset-census|Dataset census]] date key is thread_date, not "date" (first pass returned all-empty dates; the per-year rollup built from it was garbage — per-month table is the real data). (4) Sitemap capture handle counts are inflated by image URLs (the part-2/3 parser counted ...-stirling.jpg URLs as handles); presence checks are exact-handle matches and unaffected, counts approximate only. (5) The Feb-Jul 2024 sitemap captures are SMALL (537-692 handles vs 827-864 around them) — partial captures; any (860) bracket resting on a Feb-Jul 2024 absence inherits that weakness, including the Q1 2024 WHA wave bracket (2024-02-04, 2024-03-30] — new lead (892).
