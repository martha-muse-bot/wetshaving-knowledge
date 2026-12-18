---
title: "Method notes [catalog] (hardware)"
description: "Method notes catalog: (1) EdT format-token bug (first pass): listing \"-50ml-eau-de-toilette\" in FORMATS ahead of \"-eau-de-toilette\" made the format token differ between suffixed and bare EdT handles,…"
tags:
  - hardware
  - unknown
  - catalog
confidence: "unknown"
source: "hardware_lore.md"
---

*Confidence: unknown · Source: [[hardware|Hardware lore]]*

**[[hardware/method-notes-catalog|[[aliases/method-notes|[[lineages/method-note|Method note]]s]] [catalog]]]:** (1) EdT format-token bug (first pass): listing "-50ml-eau-de-toilette" in FORMATS ahead of "-eau-de-toilette" made the format token differ between suffixed and bare EdT handles, hiding all 34 EdT migrations — NEVER embed a size token in a format entry. (2) A handle's FIRST sitemap sighting is a lower bound on existence (created_at can predate it by years); use live created_at as the migration test. (3) WATCHDIFF DOUBLE-SED TRAP: c860_watchdiff_2026-12-17.py was built by sed-replacing _05→_07 then _07→_09 in one chain — the second pass rewrote the first pass's output, so old and new both loaded the 09:06 feeds (vacuous 799→799, zero flips); the real diff (801→799, two sell-outs) was recovered by a direct inline diff. NEVER chain date substitutions on the same stem. The saved script is corrupt — do not reuse it. (4) A long sitemap gap does NOT prove a new product record (SB-129 EdT kept created_at 2022-11-22 across a 2+ year gap).
