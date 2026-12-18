---
title: "(855) Grid-fill: 4 of 6 captures fetched [catalog]"
description: "(855) Grid-fill: 4 of 6 captures fetched catalog: the 05:06 failure is DIAGNOSED — the old fetch script used the bare URL https://stirlingsoap.com/sitemapproducts1.xml, which Wayback id 404s. CDX…"
tags:
  - hardware
  - lead
  - catalog
confidence: "lead"
source: "hardware_lore.md"
---

*Confidence: lead · Source: [[hardware|Hardware lore]]*

**(855) Grid-fill: 4 of 6 captures fetched [catalog]:** the 05:06 failure is DIAGNOSED — the old fetch script used the bare URL `https://stirlingsoap.com/sitemap_products_1.xml`, which Wayback id_ 404s. CDX prefix queries pin the captures' exact originals: `https://www.stirlingsoap.com/sitemap_products_1.xml?from=11443774150&to=<id>` (www host + Shopify from/to range params; `to=` rises monotonically 8689378328744 → 9155224043688). Corrected fetcher knowledge/work/c855_fetch_sitemaps.py. Saved: 2024-11-08 (864 locs), 2025-03-19 (784), 2025-04-06 (790), 2025-08-18 (806), 2025-10-22 (749, landed on attempt 4 after 3 dropped connections). Matrix over 21 captures + live 07:06 feed: knowledge/work/c855_matrix.py + c855_matrix_2026-12-17.json/.txt. MISSING: 2025-09-25 only — the first fetch process was SIGTERM'd before reaching the last two; a re-run fetched Oct-22. Sep-25 is CDX-listed (digest AWZ5QZ4RPSWQYPYQ52LQ5GEBQ5424JHB) and the availability API claims it available, but playback 404s ("not archived that URL") on both id_ and plain forms — Wayback index/playback split-brain; retry in a later run (new lead 859). The Aug 18 → Oct 22 gap (9 weeks) is now the widest remaining gap for the (2025-08-18, 2025-10-22] brackets.
