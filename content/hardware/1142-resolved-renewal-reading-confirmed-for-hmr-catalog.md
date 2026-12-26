---
title: "(1142) RESOLVED — renewal reading CONFIRMED for HMR [catalog]"
description: "(1142) RESOLVED — renewal reading CONFIRMED for HMR catalog: CDX for etsy.com/listing/4337404143 (IA back; first attempt curl exit 52, retry succeeded — a single exit-52 is never a zero): 6 rows —…"
tags:
  - hardware
  - unknown
  - catalog
confidence: "unknown"
source: "hardware_lore.md"
---

*Confidence: unknown · Source: [[hardware|Hardware lore]]*

**(1142) RESOLVED — renewal reading CONFIRMED for HMR [catalog]:** CDX for etsy.com/listing/4337404143* (IA back; first attempt curl exit 52, retry succeeded — a single exit-52 is never a zero): 6 rows — canonical captures Aug 19, Sep 13, Sep 16, Dec 11, 2025 + two Sep 17 referral variants. Fetched + gunzipped: Sep 16, 2025 (503,195 bytes) reads "Listed on Jul 18, 2025" (×3), $65.99, InStock; Dec 11, 2025 (477,085 bytes) reads "Listed on Nov 19, 2025" (×3), $65.99, InStock. Same listing, same price, same copy, continuous InStock — the public date moved 124 days, i.e. the 4-month Etsy auto-renewal cadence (Jul 18 + 4 months = Nov 18; Nov 19 is one day later, renewal processing). The c1140 renewal reading now holds for BOTH RDC loose-knot listings (Raptor: Sep 9, 2025 renewal; HMR: Nov 19, 2025 renewal). Consequence for (1132): HMR creation is "ON OR BEFORE Jul 18, 2025", Jul 18 still most likely (first dataset use Jul 28, 2025; 4.3B ID series; zero earlier strings) — but the alternative (creation ~Mar 2025 with Jul 18 itself a renewal) is now the same mechanism one cycle earlier, not a hypothetical; the Jul-18 call rests on the dataset/ID evidence, not the "Listed on" date. The Sep 13 capture was not fetched (Sep 16 covers the same window).
