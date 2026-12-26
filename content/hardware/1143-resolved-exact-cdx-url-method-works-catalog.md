---
title: "(1143) RESOLVED — exact-CDX-URL method works [catalog]"
description: "(1143) RESOLVED — exact-CDX-URL method works catalog: the Sep 14, 2025 02:41:18 referral-variant capture of the Raptor listing (exact CDX original URL with the full…"
tags:
  - hardware
  - unknown
  - catalog
confidence: "unknown"
source: "hardware_lore.md"
---

*Confidence: unknown · Source: [[hardware|Hardware lore]]*

**(1143) RESOLVED — exact-CDX-URL method works [catalog]:** the Sep 14, 2025 02:41:18 referral-variant capture of the Raptor listing (exact CDX original URL with the full `ls=r&ref=related-1&sts=1&content_source=…&logging_key=…` query string) fetches clean (HTTP 200, 86,429 gzipped bytes → 483,875): title "26mm Raptor Synthetic Knot", **"Listed on Sep 9, 2025" (×3)**, $16.00, InStock — identical listing state to the Sep 16 canonical capture. The c1140 404 was the dropped query params, nothing more. IA flapped during the fetch (two curl 000s before the 200) — retry, never cite a 000 as a zero. [[lineages/method-note|Method note]]: a fetch loop's `grep -q "Listed on"` break condition can fire on gzipped bytes (binary grep matching through the stream) — always verify "Listed on" on the DECOMPRESSED file.
