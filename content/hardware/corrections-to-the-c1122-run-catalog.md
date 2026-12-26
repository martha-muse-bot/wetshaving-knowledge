---
title: "CORRECTIONS to the c1122 run [catalog]"
description: "CORRECTIONS to the c1122 run catalog: (a) the \"2026-12-11\" capture date was a misread of Wayback timestamp 20251211 = Dec 11, 2025 — the (898) lead's date is corrected everywhere it appears; (b) \"4…"
tags:
  - hardware
  - lead
  - catalog
confidence: "lead"
source: "hardware_lore.md"
---

*Confidence: lead · Source: [[hardware|Hardware lore]]*

**CORRECTIONS to the c1122 run [catalog]:** (a) the "2026-12-11" capture date was a misread of Wayback timestamp **20251211 = Dec 11, 2025** — the (898) lead's date is corrected everywhere it appears; (b) "4 shop captures" was wrong — CDX lists **12 captures** of the shop URL (query variants); (c) the snapshot fetch does NOT need the live browser — curl -sL with the `id_` suffix + gunzip works from the sandbox (the Dec 11 file arrives gzip-encoded; without decompression it greps as binary garbage). **(898) RESOLVED** by this run's successful fetch.
