---
title: "(957) RESOLVED"
description: "(957) RESOLVED — the (956) \"wall\" was a domain-alias death, NOT a store outage catalog: barristermann.com DNS is dead GLOBALLY — NXDOMAIN from three independent resolver vantages (Google Public DNS…"
tags:
  - lineages
  - unknown
  - catalog
confidence: "unknown"
source: "lineages.md"
---

*Confidence: unknown · Source: [[lineages|Lineages]]*

**(957) RESOLVED — the (956) "wall" was a domain-alias death, NOT a store outage [catalog]:** barristermann.com DNS is dead GLOBALLY — NXDOMAIN from three independent resolver vantages (Google Public DNS A/NS/MX + www, Cloudflare DoH A, and the live browser's resolver in the 04:06 run), with the .com TLD's own SOA in the authority section. Verisign RDAP (2026-12-20 11:07 UTC) explains it: the domain is on registrar **clientHold** (Squarespace Domains II LLC; Google Domains nameservers; registered 2024-05-21, expires 2027-05-21 — NOT expired, suspended; last changed 2026-05-07; RDAP carries no status-change event, so the hold's application is bracketed by the fetch record: live 00:06 EST, dead by ~02:06 EST Dec 20; cause unpinned — do not guess). The store itself is LIVE on **barristerandmann.com** (Shopify 23.227.38.32; products.json HTTP 200, 311,228 bytes; homepage 301s to www): its feed is handle-identical to the last barristermann.com feed (90 products / 45 any-avail, zero flips, Ubrique splash AVAILABLE $24.99; Spice + Seville splashes absent from both feeds — already gone at 00:06). **[[lineages/478-b-and-m-watch|(478) B&M watch]] RE-POINTED to barristerandmann.com from this run; state 90/45, no change.** The Dec 2/Dec 3 flap precedents are retired for this event — this was registrar-level, not a Cloudflare flap. Wayback CDX leg partial: zero Dec 20 captures (successful empty query, consistent with DNS death), but the latest-capture-overall leg is blocked — web.archive.org itself returned 503 "Temporarily Offline" this run. Down-detector leg inconclusive (downforeveryoneorjustme.com is JS-gated, no verdict from text fetch). No outage news anywhere; coupon sites still list barristerandmann.com codes verified Dec 19, 2026. NEW LEADS: (958) watch re-point + canonical-domain pin (which domain does the maker link? watch whether barristermann.com ever returns); (959) clientHold cause/date via WHOIS history or future RDAP recheck; (960) Wayback latest-capture recheck once IA is back (low priority).
