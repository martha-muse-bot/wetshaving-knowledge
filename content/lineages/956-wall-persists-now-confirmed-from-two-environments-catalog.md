---
title: "(956) WALL PERSISTS, now confirmed from TWO environments [catalog]"
description: "(956) WALL PERSISTS, now confirmed from TWO environments catalog: curl (sandbox) still empty reply, HTTP 000, exit 52, on every route (products.json both UAs, homepage, www, http, sitemap); TLS…"
tags:
  - lineages
  - lead
  - catalog
confidence: "lead"
source: "lineages.md"
---

*Confidence: lead · Source: [[lineages|Lineages]]*

**(956) WALL PERSISTS, now confirmed from TWO environments [catalog]:** curl (sandbox) still empty reply, HTTP 000, exit 52, on every route (products.json both UAs, homepage, www, http, sitemap); TLS handshake completes; in-sandbox DNS resolves to 198.18.9.41/42 (sinkhole range). Live browser: DNS_PROBE_STARTED → DNS_PROBE_FINISHED_NXDOMAIN for both barristermann.com and www.barristermann.com (feed URL 3× + www homepage); no Cloudflare challenge, no HTTP response at all. The failure is environmental in presentation — sandbox resolves then gets an empty reply post-TLS, browser resolver gets NXDOMAIN — but the feed is unreachable from both. Last good feed 2026-12-20 00:06 EST (90/45; Ubrique splash AVAILABLE $24.99; Spice + Seville splashes sold out). Wall ~4h since last success, ~2h since first observed failure; the ~24h escalation threshold (last success 00:06 EST) is NOT yet met. Reframe: browser-side NXDOMAIN points away from a pure Cloudflare rule change and toward a DNS/registrar-level problem. NEW LEAD (957): third-vantage check (DNS-lookup service / Wayback CDX post-00:06 capture / down-detector) to separate "domain DNS dead everywhere" from "this environment's resolver". Do NOT report a B&M outage/store event yet — Dec 2/Dec 3 flaps both cleared by the next run. (478) B&M UNCHECKED again; last known state stands (90/45, 00:06 EST).
