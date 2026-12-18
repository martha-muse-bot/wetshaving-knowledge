---
title: "(875) RESOLVED + CORRECTION to the 17:06 run [catalog]"
description: "(875) RESOLVED + CORRECTION to the 17:06 run catalog: the first Rejuvenation aftershave row ALREADY EXISTS — 35048467, 2026-12-15, aftershave field \"Stirling Soap Co. - Rejuvenation - Aftershave\", in…"
tags:
  - lines
  - unknown
  - catalog
confidence: "unknown"
source: "product_lines.md"
---

*Confidence: unknown · Source: [[lines|Product lines]]*

**(875) RESOLVED + CORRECTION to the 17:06 run [catalog]:** the first Rejuvenation aftershave row ALREADY EXISTS — 35048467, 2026-12-15, aftershave field "Stirling Soap Co. - Rejuvenation - Aftershave", in the SAME row as the first soap row. Raw grep of sotd_2026_full.json: exactly 2 occurrences of "rejuvenation", one in each field of that one row. matched_2026.json: soap matched to generic `unverified/soap/stirling`, aftershave match = null (no Rejuvenation entries exist). **The 17:06 run's "NO Rejuvenation aftershave row exists — soap-only attestation" is WRONG, and its correction of the 2026-12-16 ~11:06 run ("Rejuvenation soap+aftershave") was itself wrong — the Dec-16 run was RIGHT.** Likely cause: a per-row single-field classification (soap matched first, aftershave never counted). [[lineages/method-note|Method note]]: census scripts must count per FIELD, not per row, when a row can attest two formats. 8 of 9 BF2026 scents now have non-soap attestation in some form; Liguria + Peffercorn remain zero-genuine overall. Maker-side: the Rejuvenation aftershave splash is live + available (this run's feed); only the bath soap is sold out.
