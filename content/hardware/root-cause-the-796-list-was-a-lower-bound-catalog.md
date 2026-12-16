---
title: "Root cause — the (796) list was a lower bound [catalog]"
description: "Root cause — the (796) list was a lower bound catalog: census2/census3's bare-token branch was case-sensitive against a capitalized brand (\"Summer Break\") and single-match (first token only, often…"
tags:
  - hardware
  - unknown
  - catalog
confidence: "unknown"
source: "hardware_lore.md"
---

*Confidence: unknown · Source: [[hardware|Hardware lore]]*

**Root cause — the (796) list was a lower bound [catalog]:** census2/census3's bare-token branch was case-sensitive against a capitalized brand ("Summer Break") and single-match (first token only, often "Soaps" itself, skipped). Any UNQUOTED bare-token name after "Summer Break Soaps" was missed; quoted names survived, so the miss was partial and silent. Curly quotes and `&quot;` entities were also missed until unescape. Corrected pass (3b: html.unescape first, finditer over bare tokens) extracts **109 names** vs 73; genuine distinct dataset-attested handle names ≈ 102 after artifact removal, + 8 maker-listed-only names from Wayback = **~110 SBS handle names known**. The (796) "75 names" figure is SUPERSEDED. Method lesson: a census that finds a name via only one extraction path must be re-run with a second path before the list is called complete.
