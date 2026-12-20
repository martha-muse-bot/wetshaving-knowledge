---
title: "Method note (lines 2)"
description: "Method note: the \"out-of-stock\" string in La Barbería page HTML is CSS noise — use the schema.org availability + the decoded \"quantity\":N in the embedded product JSON, not a raw substring search. La…"
tags:
  - lines
  - unknown
confidence: "unknown"
source: "product_lines.md"
---

*Confidence: unknown · Source: [[lines|Product lines]]*

**[[lineages/method-note|Method note]]:** the "out-of-stock" string in La Barbería page HTML is CSS noise — use the schema.org availability + the decoded `"quantity":N` in the embedded product JSON, not a raw substring search. La Barbería's iqitsearch module returns a JS-rendered shell with zero product titles in a text fetch — not a negative; the enumerations carry the verdict. labarberia.es is unreachable from this sandbox (curl 000); the working domain is labarberiashop.com.
