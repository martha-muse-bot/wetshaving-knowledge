---
title: "Barrister and Mann maker storefront EMPTIED"
description: "Barrister and Mann maker storefront EMPTIED — ESTABLISHED state, cause UNPINNED catalog: 86 products / 42 avail Nov 27 → 1 product / 1 avail Dec 1: the Gift Card only (ID 393080427, created…"
tags:
  - lineages
  - established
  - catalog
confidence: "established"
source: "lineages.md"
---

*Confidence: established · Source: [[lineages|Lineages]]*

**[[lines/barrister-and-mann|Barrister and Mann]] maker storefront EMPTIED — ESTABLISHED state, cause UNPINNED [catalog]:** 86 products / 42 avail Nov 27 → 1 product / 1 avail Dec 1: the Gift Card only (ID 393080427, created 2014-10-24, re-published 2026-12-01T08:52:30-05:00, updated 22:08:29-05:00). Verified four independent ways Dec 1 ~21:06–22:20 CST, NOT a fetch glitch: fresh products.json re-fetch = 1 product (HTTP 200, 2,497B); page 2 = 0; products sitemap range from=393080427&to=393080427 (exactly one ID, matching the gift card); /collections/all live = empty ("no products", 0 product cards); homepage Featured Collections show Shopify placeholder text ("Your product's name, 19.99"); live Seville soap page = HTTP 404. Bracket Nov 27 ~05:06 → Dec 1 ~21:06; Wayback CDX for products.json Nov 20 → Dec 1 is [] (no narrower bracket). Cause unpinned — no closure/rebuild announcement found in search; the store is being actively touched today (gift-card re-publish + update), consistent with an in-progress rebuild/migration, NOT abandonment, but that is inference only — do NOT record a closure. Context: the Nov 14, 2026 blog post said restocks were coming after the 19-month estate disruption; Stirling took on B&M manufacturing in 2026 (brand of record stays B&M). **Catalog impact:** the maker-site evidence route for B&M is DEAD until the store returns — validators use retailer listings (Maggard, Naked Armor — both still list B&M products, mostly sold out) and Wayback captures ≤ 2026-11-27 for B&M product evidence; never cite the live maker site for any B&M product's existence/availability until it re-lists. [[lineages/new-lead|New lead]] (478): storefront return watch — recheck products.json daily; record return date + whether the catalog comes back whole or re-built (new handles? new prices? missing lines?); if no return by ~Dec 15, escalate to a closure/migration investigation (maker socials, B&B, Sharpologist). [[lineages/method-note|Method note]]: a 1-product products.json PASSES the fetch script's shape validation — the diff's 86 → 1 caught it; add a count-plunge guard (>50% drop flags at fetch time) to the next fetch script. And the Figarose lesson (2026-11-12) holds: a 404 alone can be a handle change — here four independent signals rule that out.
