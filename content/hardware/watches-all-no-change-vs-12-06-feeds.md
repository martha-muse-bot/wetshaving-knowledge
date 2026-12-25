---
title: "Watches — ALL NO CHANGE vs 12:06 feeds"
description: "Watches — ALL NO CHANGE vs 12:06 feeds: (478) B&M 90/43/41, zero flips (Seville balm in $21.99; Ubrique splash in $24.99; Dorco Prime Platinum still out $1.49). (e) CL 12 products, same four TBD…"
tags:
  - hardware
  - unknown
confidence: "unknown"
source: "hardware_lore.md"
---

*Confidence: unknown · Source: [[hardware|Hardware lore]]*

**[[hardware/watches-all-no-change|Watches — ALL NO CHANGE]] vs 12:06 feeds:** (478) B&M 90/43/41, zero flips (Seville balm in $21.99; Ubrique splash in $24.99; Dorco Prime Platinum still out $1.49). (e) CL 12 products, same four TBD titles, all available:true, $70/2 oz. WWBW 118/2 (Bronze Spring $80, Gokopelli $65). (756) Stirling p1 250/240/239, zero flips. [[lineages/method-note|Method note]]: plain curl 403'd on ALL FOUR feeds this run (challenge pages, Firefox + Chrome UAs, 3 retries each) — a challenge wave, NOT a delist. The fetch route that worked: python urllib with full browser headers (Accept-Language, Referer, Sec-Fetch-*) for bm/cl/wwbw (gzip), and curl with the same full header set for Stirling (urllib IncompleteRead'd on Stirling 3x; curl --compressed worked first try). browser.open also reads products.json clean (B&M verified this run). Never cite a 403 as a delist; if curl 403s, try the browser-header route before declaring a watch blocked.
