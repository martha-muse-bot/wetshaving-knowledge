---
title: "(1140) RESOLVED as a METHOD CORRECTION [catalog]"
description: "(1140) RESOLVED as a METHOD CORRECTION catalog: CDX for etsy.com/listing/1855413035 works again (IA back): 4 rows — canonical-URL 200 captures Sep 16, 2025 04:34:03 and Dec 11, 2025 16:35:47, plus a…"
tags:
  - hardware
  - unknown
  - catalog
confidence: "unknown"
source: "hardware_lore.md"
---

*Confidence: unknown · Source: [[hardware|Hardware lore]]*

**(1140) RESOLVED as a METHOD [[lineages/correction-catalog|CORRECTION [catalog]]]:** CDX for etsy.com/listing/1855413035* works again (IA back): 4 rows — canonical-URL 200 captures Sep 16, 2025 04:34:03 and Dec 11, 2025 16:35:47, plus a Sep 14, 2025 referral-variant pair. This OVERTURNS the c1123/c1124/c1129 "CDX = []" line: those queries used the exact bare listing URL (no slug, no wildcard), which matches nothing — the canonical URL carries the /26mm-raptor-synthetic-knot slug. Always query Etsy listings wildcard + slug. Both listing snapshots fetched + gunzipped (Sep 16: 456,659 bytes; Dec 11: 423,143 bytes): title "26mm Raptor Synthetic Knot", $16.00, InStock, and the page states "Listed on Sep 9, 2025" (×3) in BOTH — no new renewal Sep 16 → Dec 11. The listing demonstrably existed Jan 12, 2025 (genuine ?etsrc=sdt shop snapshot, c1124: $15.00, position 1), so Sep 9, 2025 cannot be the creation date. Etsy's own Help Center ("How to Renew or Hide Your Listings") settles it verbatim: renewing a listing "will give it a new listing date and a new expiration date (4 months from the renewal date)" while keeping views/favorites/web address — **the public "Listed on" date is the most recent RENEWAL date, never the creation date** (listings auto-renew every 4 months by default). Reconciliation: Sep 9, 2025 is the Sep 2025 auto-renewal, and its arithmetic CORROBORATES the c1124 debut bracket — a ~Jan 9–12, 2025 creation auto-renews ~May 9–12, then ~Sep 9–12, 2025. Creation stays Dec 31, 2024 – Jan 12, 2025; the c1130 price bracket ($15 Jan 12 → $16 by May 15, 2025) stands untouched. Never cite an Etsy "Listed on" date as a creation date again — it pins the latest renewal only. Full maker copy captured from the Sep 16 snapshot JSON-LD (matches the c1129 live read; adds the bore spec: 26mm knot, handle bored 27mm or 28mm; fibre brand/type still unnamed).
