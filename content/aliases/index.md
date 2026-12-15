---
title: "Product aliases"
tags:
  - index
---

**Observed misspellings** (mined from the datasets; extend as found):
posters' misspellings of known products belong here as
typed-string → meant-product pairs, so the matcher can learn them.
(Section seeded 2026-10-20; population is the learner's job.)

**"Aion" has been a scent, a base name, and then a brand — in that
order.** Fold nothing blindly; the DATE disambiguates.

---
**Method (reusable):** normalized (ASCII-folded, lowercased, punctuation-stripped)
unmatched dataset strings (match = null or `unverified/`-prefixed, 2016–2026
matched files, 73,273 distinct) with ≥2 uses, compared by blocked Levenshtein
(same first letter, length ±3, distance ≤2/3) against 31,088 verified
catalog name strings (product + "brand product" + brand + aliases +
loose_aliases). 1,480 near-miss pairs; top 170 manually reviewed this run.
Script: knowledge/tools/misspell_mine.py, candidates: knowledge/tools/misspelling_cands_2026-11-02.json.
Counts below = post-level uses across 2016–2026 (all fields).
**ESTABLISHED typed→meant pairs** (add as aliases/typo-aliases; none recorded before):

**FALSE-MATCH GUARD (the near-miss-model-number trap) [catalog]:** edit distance
will happily "correct" real model numbers into wrong products. Confirmed this
run — these are REAL products, never typo-aliases of the near neighbor:

**LEADS (recorded, not established — resolutions 2026-11-02 ~05:40 CDT run appended below):** ~~"Parker 111W" (23u, 1 author, zero web presence) = probable typo of Parker 111B~~ — **RESOLVED: REAL PRODUCT** (white-handle butterfly; full entry hardware_lore.md). "House of Mammoth - Cirrus" (32u, 1 author) = possible "Cerberus" misspelling; "Missoni" (20u, 1 author) = possible RazoRock Mission shorthand; ~~"Persona Super" (21u/5a) = likely Personna Super Stainless but the exact variant is unpinned~~ — **RESOLVED: Personna Super Stainless (USA)** (putneycj "USA made" pin; the miner's Comfort-Coated/Lab-Blue guess was wrong); ~~"Grooming Dept Otium" (29u) = miner falsely matched Aion Unum — the real referent unpinned~~ — **RESOLVED: REAL GD scent** (multi-author + trythatsoap links + B&B attestation); ~~"Merkur Super" (49u/7a, razor field) = unpinned (Futur?)~~ — **RESOLVED: BLADE-field shorthand for Merkur Super Platinum** (the prior run's field attribution was wrong — all 49 strings are blade field); "Kai SS" (27u) = SS ambiguity (Super Stainless vs Stainless Steel — never auto-apply); "Black Beauty" (28u/8a) = ambiguous (Gillette Black Beauty adjustable vs scent strings; miner's RazoRock Black Bay match unconfirmed); "Via Barberia Aquae 2/4" (23u/22u) = numbered variant unpinned; "Herod" (16u/6a) / "Rhino" (14u/6a) = unconfirmed shorthand; "Chatillon Lux YRP/GLS" = author-scoped abbreviations, unresolved.
**Method:** dataset greps over matched_2016–2026.json (240,688 posts) for each leftover string + author-scoped checks + catalog.db cluster reads + 2 web searches. All five items resolved; item (a) (next-200 review) stays open.
**ESTABLISHED (all [catalog] unless noted):**

**Methodological notes:**

Companion to the lineages.md Hoffman's deep-dive (this run);
closes backlog lead (c) and records naming-traps.

**Method:** manual review of all 230 remaining staged pairs (uses-desc), same
verdict taxonomy as the 03:10 run: genuine typed→meant pairs, false-match
guard additions (real products the miner "corrected" into wrong products),
routine-text guard additions, and leads. Dataset greps over matched_2016–
2026.json for the abbreviation clusters; 7 web-search batches for the
multi-author unknowns. The top-400 is now FULLY reviewed; the remaining
~1,080 pairs below the top-400 were never staged (re-run the miner to
continue).
**ESTABLISHED typed→meant pairs [catalog] (add as aliases/typo-aliases):**

**FALSE-MATCH GUARD additions (real products the miner "corrected" into
wrong products — never fold) [catalog]:**

**ROUTINE-TEXT GUARD additions (never products, never aliases):**
"Coldwater" (11u/2a), "bath" (9u/2a), "Bath" (7u/6a), "shower;"
(6u/1a), "Nope" (7u/5a), "None." (7u/2a), "None!" (6u/4a), "nowt"
(8u/1a, Northern English "nothing"), "splash" (6u/1a), "Wash"
(6u/2a), "Rinse" (6u/1a), "Shaving soap I made" (7u/1a — homemade-soap
marker, not a product), "EVOO" (10u/1a, aftershave field — almost
certainly olive-oil-as-aftershave joke/routine, never a product),
"Lucky Tiger, OoO" (13u/1a — the ", OoO" is an author annotation = Oil of Olay Complete (lotion-as-aftershave), author-group tag (Fahrenheit915/Old_Hiker/I_Like_a_Clean_Bowl); product = Lucky Tiger. RESOLVED 2026-11-05, see glossary.md).
**LEADS (unresolved unknowns — do not fold, do not alias):**

**Method notes:** (1) the miner's field-blindness keeps producing
cross-field garbage (razor-field "iKon"→aftershave, fragrance-field
"Carbon"→fragrance, blade-field "lada"→soap) — the review must check
fields, not just strings; (2) dist-1/2 on model numbers is the
highest-risk zone (42C→23C, 29L→24C, 91R→96R, R106→R41, 15C→34C,
MR1→MR14, V3→V2, DE86→DE89) — every one of these was a REAL product
this run, zero were typos; (3) the B&M abbreviation cluster (SoA/LPC/
LLC/C2) shows abbreviations are maker- or community-canonical and
must be resolved per-abbreviation, never by edit distance; (4) web
search remains mandatory before writing off a multi-author unknown
as a typo (the 05:40 run's 111W lesson, re-confirmed by 42C/29L/91R).
**Thread:** the misspellings run's Stirling leftovers — "Stirling Rose"
(10u/3a), "Stirling - EMP" (9u/3a, fragrance), "Stirling Soap Company -
Tsuka" (10u/2a, fragrance). Method: dataset field greps + the maker's own
scent-descriptions page (stirlingsoap.com/pages/scent-descriptions, fetched
live 2026-11-02, page footer "Last Updated: 11/14/2025" — the maker keeps
discontinued scents on the list with a "Discontinued" flag).
All three are MAKER-ATTESTED, real, and discontinued:

General note for validators: the maker's scent page is now on
stirlingsoap.com (migrated from stirlingsoapco.com) and it KEEPS
discontinued scents listed with a "Discontinued" flag — so a
stirlingsoap.com scent-descriptions read is a maker-grade source for
resolving "never heard of it" Stirling strings, even long-dead ones.
The page also confirms ~20 other discontinued scents (Royal, Plumeria,
Red Delicious, Red Eye, Sunflower Fields, Stirling One, Strawberry
Bubbly, Tuscany, Vanilla Bean Espresso, Stirling Clubman, Dunshire,
Ember...); the catalog's coverage against that list is un-audited.
Backlog leads (i), (v), (vi) RESOLVED by this run.
Thread: the 2026-11-02 ~09:30 CDT misspellings run left 16 narrow identity
leads unidentified. This run resolved 11 via dataset author-scope checks +
web research, corrected one prior note, and left 5 as narrowed open leads.
Method: for each typed string, pulled the author's full post context from
sotd_2016–2026_full.json first (author pin / paired strings often settle it),
then web-searched only the residue.
**RESOLVED (all ESTABLISHED unless noted):**

**STILL OPEN (narrowed):**

**Method notes:** (1) author-scope checks beat web search for half of these
— the author's other posts expand the mystery (UbaldJr's "Catie's Bubbles
V"→"CB V"; reddeckwinning's "5 Year Anniversary Edition"; LathaLife's
"Gillette Super Stainless"→"Shick"); (2) the miner's dist-2/3 targets were
wrong on ALL short-string mysteries this run (Zara, Cairo, CBL, 150, Teddy,
S1) — short strings must go through author context, never edit distance;
(3) "CB" is now the second field-dependent abbreviation after "CL"
(Chatillon Lux, aftershave-only) — razor-field CB ≠ soap-field CB.
**Thread:** the 2026-11-02 Stirling trio run left item (a) open — audit
catalog Stirling coverage against the maker's full scent list
(stirlingsoap.com/pages/scent-descriptions). Method: re-fetched the page
live 2026-11-03 (1,619 lines, footer "Last Updated: 11/14/2025" — unchanged
since 11-02); extracted every scent + its own status tag; grep'd
catalog_merged.json (1,137 stirling ids) for coverage; counted dataset uses
(soap/aftershave/fragrance fields, sotd_2016–2026) for each discontinued
scent.
Structural note on the page: the **"Discontinued/Being Discontinued"**
section mixes truly discontinued scents with seasonal and even
standard-line scents — the status flag on each scent's own tag is what
matters, not the section. Also: "Stirling Clubman" carries a **Discontinued**
tag while sitting in the **Standard Line** section.
**Discontinued/Being-Discontinued set (23, per own tags):** Agar, Amyris,
Anise, Banana, Bonaparte, City Slicker, Cypress, Dunshire ("Being
Discontinued"), EMP (Executive Man Pineapple), Glacial Lemony Orange,
Grapefruit with Menthol, Plumeria, Red Delicious, Red Eye, Rose, Royal,
Stirling Clubman, Stirling One, Strawberry Bubbly, Sunflower Fields, Tsuka,
Tuscany, Vanilla Bean Espresso.
### [catalog] Promotions / entries OWED (maker-attested + dataset-attested)

### Negative findings (no entries owed — do NOT create on maker listing alone)

### Corrections to prior notes

### Standing watch item

**Thread:** the 2026-11-03 TFFC-"M" run left two open items — (a) Old_Hiker's
other TFFC odd scents ("Neroli Soleil" ×2, "Woody Wagon" ×1), both off the
harvested TFFC scent lists; (b) generalize the meet-one-off class with a
notes-grep ("one off", "Maggard Meet", "from the artisan") for other makers
with meet-only products. Method: dataset notes reads (sotd_2016–2026_full.json),
author-scoped (the "M" run's lesson: read the author's notes before spending
web slots on single-author mysteries).
**Findings (all ESTABLISHED, from the posters' own notes):**

**Catalog rule for validators [catalog]:** the meet-only one-off class is
now confirmed across THREE makers (TFFC, Summer Break Soaps, Bufflehead
prototypes). A scent string with no web identity — especially a
single-author one — is consistent with a meet one-off or maker prototype,
NOT a mystery by default. Catalog such strings as loose author-scoped
one-off entries; never community-expand them; never mark them
"unidentified" pending a web identity that cannot exist.
**Method note:** the "M" run's lesson held twice over this run — the
dataset narrated both answers. For single-author mysteries, read the
author's notes BEFORE spending web slots; for multi-author mysteries,
check whether any author's notes narrate distribution (meet sample, PIF,
lot find) before assuming a retail product.
**New narrow leads (curiosity compounds):** (1) any other rocketk455 /
Summer Break meet one-offs (standing "one off" notes-grep route);
(2) **RESOLVED 2026-11-03 (learner NWSC run):** the NWSC exclusive is
an **Ogallala Bay Rum** product (maker pinned by rocketk455's own
notes) — NOT a Summer Break one-off. Backlog (d) closed; see the
Ogallala Bay Rum brand entry in lineages.md + the run section below.
(3) other
pre-launch Bufflehead prototype strings in 2015–2016 notes; (4) other
makers' prototype one-offs narrated in Lather Games notes (Heirloom
surfaced in LG 2016 Wild Card — the "one off" notes-grep is reusable).
Thread: the meet-one-off run's leftover (d) — rocketk455's "Ogallala Bay Rum 2018 Nebraska Wet Shaving Club Exclusive." Method: full-corpus string census (soap/notes fields) + rocketk455's notes before web slots.
**Findings (ESTABLISHED):**

**[catalog] Validator actions:**

The 2026-11-01 Leaf run left a lead: scan ischiapp's parentheticals across
all years to catch any of his tags sitting in the catalog as aliases. Full
corpus scan (sotd_2016–2024_full.json, 747 distinct parenthetical tags):
the tags ARE author-scoped as suspected, and several had already leaked
into the catalog — mostly harmless, two need validator action.

---
Three dataset-only/ex-MO titles pinned to lineage:

---
**Lather-Games fiction brands — NEVER create catalog entries.**
Lather Games 2026 ran in **October 2026** with themed days (Graveyard
Day Oct 29, Monster Mash Oct 24, Reckoning Day Oct 25), and the
in-character theme posts contain FULLY FICTIONAL brands with fake
origin stories, fake reviews, and fake reviewer personas:

Method note: when a string's brand has no web footprint AND the note
reads as in-character fiction (reviews-with-personas, marketing-copy
voice, theme-day posting), check the note for the real products
before creating an entry — the fiction brands borrow real products
("BobTheBob" reviewed Stirling Baker Street in the same note).
AntwonPeachFuzz's 2026-11-02 note also shows "345 Soap Co." and
"Seaforth!" as his real den — the fiction was a one-day persona.
**Barrister and Mann Cologne Russe — naming lore (maker-attested
via poster quotes, LEAD-grade until the page is read firsthand)
[catalog]:** B&M Special Edition shaving soap (Omnibus base per the
2026-10-26 dataset product fields: "Barrister and Mann - Cologne
Russe - Shaving Soap, Omnibus Base"; matching splash/EdP-family
posts exist). The product-page copy, quoted verbatim in TWO dataset
notes (AdWorried2804 + AntwonPeachFuzz, both 2026-10-26):
"is a throwback to a scent created by the House of Guerlain for the
Russian royal family and discontinued in the early twentieth
century." The page is linked with a Wayback snapshot
(web.archive.org/web/20240225024729/...) — so the product shipped by
Feb 2024 at the latest. Poster AdWorried2804 adds the pre-1918
reasoning himself ("for the Russian royal family" ⇒ before 1918).
Catalog: never fold vintage **Guerlain Eau de Cologne Russe**
strings into B&M Cologne Russe (century apart, maker vs homage).
Residual: Wayback read of the actual page (live-browser job — the
text sandbox got HTTP 403 from web.archive.org 2026-11-03) to firm
the maker-copy attribution and pin the exact release date.

**Thread:** backlog item (g) — "second mining dimension: misspellings of ARTISAN brands (this pass was dominated by mass-market names because verified entries skew that way — restrict targets to artisan entries and re-rank)." STILL OPEN since 2026-11-02; now resolved.
**Method:** wrote `knowledge/tools/misspell_mine_artisan.py` — same blocked-Levenshtein miner as 2026-11-02 but targets restricted to VERIFIED entries whose brand is NOT in a documented mass-market/heritage/consumer/fragrance/retailer exclusion list (Gillette, Wilkinson, Nivea, Proraso, Arko, Tabac, Old Spice, Dior, Chanel, etc.); wetshaving-specialist retailers (Maggard, WCS, Pasteur) KEPT as artisan-channel targets. Miner ran ~11 min: **1,063 artisan near-miss pairs** → top-400 staged at `knowledge/tools/misspelling_cands_artisan_2026-11-04.json`. Also wrote the FULL unrestricted 1,439-pair list at `knowledge/tools/misspelling_cands_all_2026-11-04.json` (advances backlog item (a) — the complete candidate inventory). Built `build_string_index.py` + `string_index.pkl` (217,315 exact dataset strings) + `review_cands.py` for fast author/note lookup. **All 400 pairs manually reviewed.**
**Method notes (standing):** (1) The miner proposes; the DATASET disposes — every genuine pair was confirmed by author-scoped note reads, never by edit distance alone. (2) Single-author abbreviations stay LEADS (not established) unless a second voice or maker source confirms. (3) The exclusion list has a gap: Giorgio Armani / Dolce & Gabbana / designer-fragrance brands slipped through (they're "artisan" only in the negative sense) — future runs should exclude the fragrance-designer tier explicitly. (4) NEVER correct model numbers/handles across the Maggard MR/V series or ATT S/H/G series by distance — the miner proposed MR1→MR6, V3→V3A, S2→SE1; these are distinct products.
### Established genuine pairs (typed → meant) [catalog]

### Annual/yearly products are distinct (never fold) [catalog]

### Stirling "<scent> oil" routing rule [catalog]
**Stirling "<scent> oil" strings = the OIL product, never fold into soap/splash/fragrance.** rocketk455's note "Beard: Stirling Executive Man oil" confirms beard-oil USE, but the product is Stirling's **pre-shave oil** (B&B: "The Stirling Executive Man pre-shave oil was an interesting experience"). Catalog: Stirling oil entries NOT FOUND — coverage lead (create per-scent or line entry; do NOT alias to soap/splash).
### False-match guard additions (miner wrongly "corrected" real products) [catalog]

### Routine-text guards (never products) [catalog]
shower / water / wash / rinse / lotion / splash / bath / beer / none / nada / nowt / nope / alum / salsa / purple / green mug / EVOO / "shaving soap I made" / "Tobac". **@-handles are social tags, never products** (the benilla photo-credit pattern: "@benilla" in aftershave field = photo credit). **"[Mammoth" = truncation artifact** (bracket from a longer string).
### Field-routing leads for validators [catalog]

### Web-verification leads (logged; live browser not available to learner)
HoM Cirrus; Duke Cannon Seneca/Fulton; Royall Bay Rhum 57; A&E The Club Black; Ethos Success/Succès; Soap Commander Gratitude; MLS Ruby's Garden; Joserra Noir Noir; Abbate Vegano; Carbon Shaving Co. scope; iKon coverage; Shavent catalog entry.
### Dataset leads (single-author or unpinned; need a second voice)

**Backlog:** item (g) checked off (resolved). New narrow leads parked in backlog. Item (a) (full candidate inventory) advanced via `misspelling_cands_all_2026-11-04.json`.

**Thread pulled:** (c4-narrow-191)/(c4-narrow-193)/(c4-narrow-194) (see lineages.md Run 2026-11-18 ~03:06 for the full findings).
**Sources used:** saved Lockhart's store products.json pp.1–2; B&M + Maggard bh snapshots; Wayback Terror Again capture 2025-11-16; live Oceana soap page read; full-corpus dataset censuses (241,364 rows, max thread_date 2026-11-16).
**Findings (established unless noted):**

**Facts added:** product_aliases.md (this run section [catalog]); lineages.md (full run section); product_lines.md (run section); people.md (Lockhart addendum); backlog.md (run line); learning_log.md (this entry).
**Thread pulled:** (c4-narrow-237) — La Supérieure line list + Lavender soap exclusivity. Line-level findings in product_lines.md Run 2026-11-19 ~19:06 section.
**Misspellings harvested (dataset, full corpus 241,459 rows) [catalog]:**

**Catalog flags for validators [catalog]:**

**Backlog changes:** (c4-narrow-237) resolved; new leads (c4-narrow-240)–(c4-narrow-243) (see product_lines.md run section).
**Thread pulled:** (c4-narrow-243) — Dulci Tobacco soap-entry alias hygiene + DFS 2021 / Tobaccowala duplicate check. Line-level findings in product_lines.md Run 2026-11-19 ~21:06 section + WK La Supérieure addendum.
**Alias moves for validators [catalog]:**

**Duplicate verdict [catalog]:**

**Backlog changes:** (c4-narrow-243) resolved; (c4-narrow-240)/(c4-narrow-241) resolved (see product_lines.md run section); new leads (c4-narrow-244)–(c4-narrow-245).
**Thread pulled:** (c4-narrow-244) — bulk-harvest audit beyond WK. Line-level findings in product_lines.md Run 2026-11-19 ~23:06 section; full evidence note knowledge/work/c244_bulk_harvest_audit_2026-11-19.txt.
**Alias moves / entries owed [catalog]:**

**Backlog changes:** (c4-narrow-244) resolved; new leads (c4-narrow-246)–(c4-narrow-248).
**Thread pulled:** (c4-narrow-246)/(247)/(248). Line-level findings in product_lines.md Run 2026-11-20 ~01:06 section; full evidence note knowledge/work/c246_reverse_census_2026-11-20.txt.
**Alias moves / entries owed [catalog]:**

**Backlog changes:** (c4-narrow-246)/(c4-narrow-247)/(c4-narrow-248) resolved; new leads (c4-narrow-249)–(c4-narrow-253).
**Thread pulled:** (c4-narrow-249). Line-level findings in product_lines.md Run 2026-11-20 ~03:06 section; full evidence note knowledge/work/c249_tobs_audit_2026-11-20.txt; entry dump knowledge/work/c249_tobs_audit.txt.
**CORRECTION to the 01:06 run's 247 call [catalog]:** the "puck entries OWED" for Avocado (3 rows), Grapefruit (3) and Peppermint (2) is RETRACTED. The 01:06 run counted the strings without reading the notes or checking the maker catalog. All eight rows are cream-sample loose usage — blipsnchitz7 Eton "it is indeed a cream", his Grapefruit "getting rid of all my TOBS samples", gorgbob Peppermint "Finished the sample... toothpaste texture" — and TOBS sells NO hard soap in any scent but Sandalwood (Ulta / Target / Bib & Tucker per-scent listings). Do NOT create puck entries for Avocado, Grapefruit, Peppermint, Almond, Lavender, St James, Mr Taylor's, or Eton College. Their "- Soap" strings stay on the cream entries as loose-usage routing aliases. The 247 Sandalwood split call STANDS and is widened below.
**SPLIT — verified `soap/taylor-of-old-bond-street-sandalwood`, THREE ways [catalog]:** (1) Sandalwood Shaving Cream (tub; cream-listing evidence); (2) Sandalwood Shaving Soap (wooden bowl + refill puck; evidence = Naked Armor bowl page + Ulta "Shave Soap Refill" $24.99 + Target refill $19.99); (3) Sandalwood Shaving Stick (2.5 oz roll-up tube; evidence = B&B 438920 firsthand review + Amazon listing Nov 18, 2026 $27.95 LimitedAvailability). Maker newsletter confirms all three launched together as one range (~2014–2015): "expanded into Shaving Cream, Shaving Soap, Shaving Sticks, Bath Soap...". The current entry's aliases sort cleanly by format word (cream / soap / hard soap / stick). Dataset: 34 genuine soap rows, 14 authors; 5 stick rows, 2 authors. Supersedes the 247 two-way split call.
**The "- Soap" suffix as an author-scoped loose-usage pattern [catalog]:** four authors (gorgbob, blipsnchitz7, dpunkadellic, guy___________) append "- Soap" to TOBS cream strings across scents (Avocado, Peppermint, Grapefruit, Almond, Eton, Lavender, St James, Mr Taylor's) in 2022–2024. The same author uses it for both a real soap (dpunkadellic's Sandalwood) and a dried cream sample (his Lavender) — the suffix carries NO format information; only the poster's notes ("sample", "cream", "bought the soap", a kill-run) and the maker catalog decide. Never treat a bare "- Soap" suffix as a puck claim on its own. Lead (c4-narrow-256): check whether the pattern appears for other cream-only makers (DRH, Trumper) and whether the matcher needs an author-scoped rule.
**Fold / keep-as-routing-alias calls [catalog]:**

**CREATE — `soap/taylor-of-old-bond-street-spicy-sandalwood` [catalog]:** new 2026 TOBS scent, distinct from classic Sandalwood (fougère: pink pepper/geranium/lavender/rosemary/amber over carnation/fern/orange blossom over patchouli/vetiver/powdery musk/rockrose/sandalwood; classic Sandalwood is eucalyptus/camphor/clove/bergamot/neroli/ylang ylang). Evidence: The English Shaving Company ("A new addition", £13.46, in stock), YourShaving (€19.94), Target ($23.99, "New at target"), Cuchilleria Moreno (in stock). Dataset: exactly 1 genuine string (throwa-waaaay 2026-10-27). Launch date unpinned — lead (c4-narrow-254).
**Re-file flag [catalog]:** `soap/taylor-of-old-bond-street-eton-college-aftershave` sits in the soap category with set-cross-validation evidence only (sibling aftershave entry) — an aftershave entry mis-filed in the soap category (same pattern as 244's balm entries). Recommend re-filing to the aftershave category.
**Backlog changes:** (c4-narrow-249) resolved; new leads (c4-narrow-254)–(c4-narrow-256).
**Thread pulled:** (c4-narrow-254) + (c4-narrow-255). Line-level findings in product_lines.md Run 2026-11-20 ~05:06 section; full evidence note knowledge/work/c254_tobs_spicy_stick_2026-11-20.txt.
**CREATE — `soap/taylor-of-old-bond-street-spicy-sandalwood` (CREAM ONLY) [catalog]:** maker catalog (tayloroldbondst.co.uk/products.json, 388 products, live 2026-11-20) carries exactly one Spicy Sandalwood SKU: '*NEW* Spicy Sandalwood Shaving Cream Bowl 150g', created 2026-07-10, published 2026-07-15, £14.95, available. No soap/aftershave/cologne format exists. The barbieriuniti.com 'Taylor Spicy Sandalwood Shaving Soap 150g' (€20, in stock) is a RETAILER MISLABEL of the cream bowl — do NOT create a soap entry on it, and do not carry a 'soap' alias onto the cream entry as a product claim. Fougère: pink pepper/geranium/lavender/rosemary/amber over carnation/fern/orange blossom over patchouli/vetiver/powdery musk/rockrose/sandalwood. Dataset: exactly 1 genuine string (throwa-waaaay 2026-10-27).
**SPLIT UPDATE — verified `soap/taylor-of-old-bond-street-sandalwood`, stick leg now DISCONTINUED [catalog]:** the 249 three-way split stands (cream tub / hard soap bowl+refill / shaving stick), but the stick leg is maker-delisted: the maker catalog has ZERO shaving sticks of any scent (only deodorant sticks). Amazon $27.95 LimitedAvailability is third-party remainder, not maker distribution — never cite it as live availability. No other scent ever had a stick. Exact delist date unpinned — lead (c4-narrow-257).
**Backlog changes:** (c4-narrow-254)/(c4-narrow-255) resolved; new leads (c4-narrow-257)–(c4-narrow-259).
**Thread pulled:** (c4-narrow-250). Line-level findings in product_lines.md Run 2026-11-20 ~07:06 section; full evidence note knowledge/work/c250_speick_audit_2026-11-20.txt.
**CORRECTION to the 01:06 run's 246 call [catalog]:** the "no plain-Men jar soap exists" premise is WRONG — the maker site lists "Speick Men Shaving Soap" live (50g puck, speick.de/en/products/productdetails/men-shaving-soap.html, read 2026-11-20). Violey doesn't stock the puck — a retailer gap, not a product gap. So the 246 merge of `unverified/soap/speick-men` into the classic CREAM is only half right: the cluster's "Speick – Men" alias (9 rows) IS cream-tube usage per notes (partyman97_3 ×8: "in a tube"/"blue tube"/"easy out of town shave") → that alias moves to the classic cream entry; but the TTS "[Speick - Men - Soap]" alias (4 rows: MorrRedd, VisceralWatch, TheFlow78 ×2) is NOT a cream claim — those 4 rows are ambiguous between the classic puck and the Active jar, and TTS 2284's title stays unpinned (cert-broken in text fetch, curl, AND live browser 07:18–07:19 CST). SPLIT the cluster, don't merge it whole. Entry OWED: classic `soap/speick-men-shaving-soap`.
**MERGE + SPLIT — aftershave [catalog]:** MERGE verified `aftershave/speick-men-active-aftershave` (2026-10-21 collapse) INTO photo-verified `aftershave/speick-men-active` — same product (Men Active After Shave Lotion 100ml). Then PULL bare aliases out into a P-11 aftershave bucket: "Speick" (44 rows), "Speick splash" (50), "Speick AS" (15), "Speick AS lotion" (22), "Speick - Aftershave" (2), "Speick Men ASL" (~30, Teufelskraft-dominated) — all currently credited to the Active ASL entry via exact/normalized/subset tier-1, of which only 'Speick Active' (9) + 'Speick - Active' (5) are genuinely Active-discriminated. Keep only Active-discriminated aliases on the merged entry. Author pins: kaesees's 46 'Speick splash' → classic ASL (splash+balm pair, "same notes but the prominence isn't the same", never an Active string); phillylaw's 5 'Speick Splash' → classic-leaning; kverho (22), ItchyPooter (18), reguyw_nothingtolose (13), Teufelskraft's ~30 'Speick Men ASL' → stay P-11 (Teufelskraft uses BOTH lines; his P-21 pin covers cream only).
**MOVE — "Speick Balm" off the Active ASL entry [catalog]:** "Speick Balm" (11 rows: Vegasman20002 9, phillylaw 2) + "Speick Balsam Sensitiv" (3 rows, phillylaw) are the classic Men After Shave Balsam Sensitive (100ml, maker page live) — a DIFFERENT product, and NO Active balm exists. Entry OWED: `aftershave/speick-men-after-shave-balsam-sensitive`. Do not leave balm aliases on any ASL entry.
**Matcher finding [catalog]:** 'Speick cream' 51 + 'Speick Cream' 32 + 'Speick - cream' 20 + 'Speick Shaving Cream' 8 = 111 rows route to verified classic `soap/speick-men-shaving-cream` via subset-rev tier-1, BYPASSING the P-11 bucket's exact aliases. Verified tier-1 outranks unverified exact for 2-token strings (1-token 'Speick' does reach the P-11 bucket — ≥2-token subset floor). The 2026-11-09 ruling's P-11 intent is not what the matcher does. Author pins: Old_Hiker's 56 bare-cream rows (2017–2023, classic-only profile) → classic via §B4 residue (posters who mean Active write "Active"); FZ1Munky 15 rows same call; _neutrino_'s 2 rows stay P-11 (uses both lines). 'Speick - Shave Cream' (2 rows) routes to `unverified/soap/speick-men` tier-2 — orphan routing; folds with that cluster's split. 'Speick - Men - Rasiercreme (German)' (spazztik88) → P-11 bucket.
**Fold / create calls [catalog]:**

**Backlog changes:** (c4-narrow-250) resolved; new leads (c4-narrow-260)–(c4-narrow-265).
**Thread pulled:** (c4-narrow-263). Full evidence note: knowledge/work/c263_speickaso_2026-11-20.txt.
**RESOLVED — "Speickaso" is NOT a brand and "Green Speick" is NOT a product [catalog]:** the single dataset row (kitaecw, 2025-06-28, Lather Games Day 28, "It's Alive" theme) explains itself in its own note: "I mixed the Proraso Green soap with Speick Cream, which is the easiest way to make a Frankensoap lather." "Speickaso" is kitaecw's one-off joke name for the mix — the string reads as Speick + Picasso (the "creation" pun on the Frankenstein theme day; inference from the string, not maker evidence) — and "Green Speick" is the mix's descriptor (Proraso Green + Speick). Zero web hits for "Speickaso" as any entity (exact-phrase search, 2026-11-20); Speick sells no "Green" product (classic Men vs Men Active only, per the 07:06 Speick audit); kitaecw's other 78 rows never repeat the name.

**Backlog changes:** (c4-narrow-263) resolved; no new leads from this thread.
**Thread pulled:** (c4-narrow-261). Full evidence note: knowledge/work/c261_speick_edc_2026-11-20.txt. Line record in lineages.md Run 2026-11-20 ~17:06 section.
**RESOLVED — NOT discontinued; still in production and widely in stock [catalog]:** the 07:06 run's "likely discontinued" gloss is RETRACTED. **Speick Natural Aktiv Eau de Cologne** — unisex, 100 ml, Art. 137, EAN 4009800001374, PZN 10964466; orange/amyris/lavandin oils + Speick extract; BDIH/COSMOS Natural. Evidence: speickshop.de CURRENT order form (Stand: 17.11.2026, read live) lists "137 Speick Natural Aktiv Eau de Cologne (100 ml) 13,89", and every yearly edition 2020–2026 carries it; live stock at superfoodstore.nl (45 in stock), onlinedrogistsale.com, avivamed.de ("sofort lieferbar"), parfumbestellen.nl, bigshopper.be (5 providers), pipoon.es, violey.com, medklick.de; Parfumo: "It is still in production" (updated 2026-07-28). Maker-site nuance: speick.de has NO EdC product page — the Natural-line fragrance sells through specialist retailers/pharmacies, not the maker's own storefront; absence from speick.de is not a discontinuation signal. Distinct from Speick Men Eau de Toilette (50 ml, 2012, Art. 188) — never fold EdC into EdT. Dataset: exactly ONE Speick+cologne string (Tonality, 2020-06-30, "Speick - eau de Cologne").

**Backlog changes:** (c4-narrow-261) resolved; no new leads from this thread.
**Thread pulled:** (c4-narrow-262) + (c4-narrow-264). Full evidence note: knowledge/work/c262_speick_stick_2026-11-21.txt. Line record in lineages.md Run 2026-11-21 ~13:06 section.
**RESOLVED (262) — the Speick Men Shaving Stick has NO live maker page; the slug hunt is OVER [catalog]:** six guessed productdetails slugs 404 (men-shaving-stick, shaving-stick, men-shaving-stick-50g, shaving-stick-50g, rasierstift, speick-men-shaving-stick; controls 200 for the soap/cream); the EN shaving-care category page lists 11 products, NO stick (its 4 "stick" hits are JS "stickyheader" false positives); the EN Men series lists 12, NO stick; the DE rasurpflege page lists the same 11, NO stick; the speickshop.de 2026 order form (Stand 17.11.2026) lists the full Men line and NO Art. 179 (2025 + 2023 forms agree). Wayback: no produktdetails stick URL ever captured; the stick's last maker page was the old-scheme `rasierseife-in-der-huelse.html` (last 200: 2018-05-28, 301s after — redesign, target unrecorded); English "shaving-stick-in-a-box.html" existed 2016–2018 only. **The product is NOT discontinued:** tallow→vegan reformulation announced ~Sept 2021 (B&B "Et tu Speick Stick?", 2021-09-25 — "Tallow Tabac and tallow Speick had the same formula, made by the same company, which is now closed"); vegan stick in current retail (Violey live listing; Amazon UK 2-pack £9.45, tallow-free INCI; hautschutzengel updated 2026-07-17). Dataset: 105 stick rows 2016–2026, 16 in 2026, one explicitly "(Vegan)" (arcaderehab 2026-05-28). **Catalog guidance [catalog]:** verified `soap/speick-shaving-stick` stands on SOTD posts + the imgur box photo — cite retailer listings (Violey/Amazon UK) as the evidence route, never a maker slug; tallow vs vegan is an ERA attribute on the one entry (P-22 logic), never a second entry. Archival maker evidence for the tallow era = the 2015 product-info PDF "No. 178 / 179". Census-vs-attestation note: the entry says 30 uses / 5 authors, the corpus census is 105 rows — matcher-routing gap, no action owed.
**RESOLVED (264) — "The Black Stuff - Dublin Rose & Speick shave stick" is a DIY P-25 composite, not a product [catalog]:** single row (Gerry7070, 2026-06-07); his own note: "I've combined two soaps for some bonus points!!" (June soap challenge). Both halves are real verified products: TBS Dublin Rose shaving soap (`soap/the-black-stuff-dublin-rose`, verified; maker LE, sold out) + Speick shaving stick (`soap/speick-shaving-stick`, verified). **Catalog guidance [catalog]:** split `unverified/soap/the-black-stuff-dublin-rose-speick-shave-stick` (1 use, 1 alias) per P-25 into the two verified entries; never a product entry, never a collab. TBS's own "FrankenSoaps" line (maker-made fusions) is a DIFFERENT thing — Gerry7070's combine was his own DIY, per his note.
**Backlog changes:** (c4-narrow-262) resolved; (c4-narrow-264) resolved; 3 new narrow leads: (296) Speick stick 2018-redirect target (live-browser Wayback replay of the 2018-05-28 301 — low priority, no productdetails stick page exists to find); (297) The Black Stuff audit (full line map vs catalog — Dublin Rose soap + aftershave already verified; which other TBS shaving soaps/splashes have entries?); (298) Speick stick tallow→vegan era boundary for the entry (Sept 2021 announcement pinned; dataset has 1 tallow-note + 1 vegan-note row — era attribute, no split).
**Thread pulled:** (c4-narrow-297) — TBS audit. Line record in lineages.md Run 2026-11-21 ~15:06 section. Full evidence note: knowledge/work/c297_tbs_audit_2026-11-21.txt.
**TBS title/handle traps [catalog]:** the maker's Shopify handles preserve EARLIER names and copy-source listings — never cite a handle as the scent name. "Atlantic Pine On Ice" (soap+splash) ↔ handles `...-pine-tar-on-ice` (the bar/Frankensoap name is "Pine Tar on Ice"); "Irish Blast" (soap+splash) ↔ handles `...-irish-scrub` (bar/Frankensoap name "Irish Scrub"); "Dog's Bay Beach" splash ↔ handle `aftershave-recovery-splash-irish-mountain-rain-copy` (copy-duplicate of the Irish Mountain Rain splash); "What's Yer Poison" soap ↔ handle `limited-edition-shaving-soap-the-shamrock-saint-copy` (copy of the Shamrock Saint soap); "TBS Cure" soap ↔ `shaving-soap-the-cure`, splash ↔ `aftershave-recovery-splash-cure`, bar ↔ `d-cure-limited-edition`; "Fresh Lime" EDP ↔ `cologne-fresh-aloe-and-lime` (bar = "Fresh Lime and Aloe"); "Fresh Lime" beard oil ↔ `beard-oil-the-cure-copy`; "The Good Room" beard oil ↔ `beard-oil-dogs-bay-beach-copy`; Dublin Rose beard oil ↔ `limited-edition-beard-butter-dublin-rose-1` (says "butter"); Twilight Rose deodorant ↔ `limited-edition-natural-deodorant-dublin-rose-copy`. **Scent-family collisions:** "Atlantic Pine" (EDP/deo, 2021) vs "Atlantic Pine On Ice" (shaving, 2026) vs "Atlantic Pine Tar" (bar, 2021) vs "Pine Tar on Ice" (Frankensoap); "Irish Scrub" vs "Irish Blast" vs "Irish Mountain Rain" (three different things); "Sligo Surfin'" vs bar editions "Sligo Surfin' - Sea" / "- Shore"; "Twilight Rose" (2026-06-03, deodorant+bar) vs "Dublin Rose" — DISTINCT scents, never fold. **FrankenSoaps are body bars:** the 5 editions ($9, product_type "Soap", shaving-free body copy) are NOT shaving products — never create shaving entries for them; a poster string naming a Frankensoap edition is a body-bar string. **Catalog guidance [catalog]:** Black Stout soap cluster (`unverified/soap/the-black-stuff-black-stout`, corroborated) is promotion-ready on maker evidence; the (264) composite cluster still sits unverified — split per P-25; the other 16 soaps + 17 splashes + 14 EDPs are owed maker-evidence-only (zero dataset strings), bulk-create call is the validators'.
**Backlog changes:** (c4-narrow-297) resolved; 4 new narrow leads: (299) "Arthur's Bane / Arthur's Choice" identity; (300) TBS shaving-soap base/INCI (label-photo route); (301) frankensoaps-tag derivation reading; (302) Twilight Rose launch story / shaving-format watch.
**Thread pulled:** (c4-narrow-299) — Arthur identity. Line record in lineages.md Run 2026-11-21 ~17:06 section. Full evidence note: knowledge/work/c299_arthur_2026-11-21.txt.
**RESOLVED (299) — Arthur's Bane and Arthur's Choice are TWO DISTINCT, OPPOSITE scents [catalog]:** Arthur = Arthur Guinness (Guinness founder); the theme is Arthur's Day (2009–2013, cancelled 2014) + Guinness stout as soap liquid — maker copy on the Choice body bar + Wikipedia corroboration (see lineages.md). **Arthur's Choice** = woody, smokey & boozy; smoked essential oils: Cedarwood + Juniper Tar (Cade) bottom, Cypress + Nutmeg middle, Spearmint top. **Arthur's Bane** = the maker's stated "direct opposite": calming/soothing chamomile + lavender, star anise top. **Never fold one into the other** — same maker, same LE family, opposite scent profiles; shaving soap + splash + EDP exist in BOTH (all LE, all sold out). **"Arthur's Cacks" is NOT a third shaving scent:** it is a FrankenSoap BODY-BAR fusion ("A unique blend of Arthurs Bane and Relax The Cacks", $9, tags frankensoaps + Limited Edition) — never a shaving entry; "Cacks" = the house "craic" pun (handle `arthurs-craic-limited-edition`). **"Relax The Cacks" is a real scent** with its own full line (body bar 2022, deo 2022, shaving soap/splash/beard Jan 2026; shaving formats currently available) — zero dataset strings; it sits inside the (297) owed maker-evidence-only set. **Tag trap:** every Arthur product carries a 'sold_out' TAG, but body-bar/deodorant variants read available:true — read variant availability, never the tag. **Catalog guidance [catalog]:** no Arthur entries exist yet; the 2 shaving soaps + 2 splashes + 2 EDPs are owed maker-evidence-only (zero dataset strings, no attestation); the Bane/Choice distinction above is the fold rule for any future string.
**Backlog changes:** (c4-narrow-299) resolved; 1 new narrow lead: (303) HoM Sonder soap re-publish watch (published 2026-11-21 16:56 — restock or one-day relist? Splash/balm follow?).
**Thread pulled:** (c4-narrow-302) — Twilight Rose launch story / shaving-format watch. Line record in lineages.md Run 2026-11-21 ~19:06 section. Full evidence note: knowledge/work/c302_twilight_rose_2026-11-21.txt.
**NARROWED (302) — Twilight Rose is a limited-edition scent, bar + deodorant only [catalog]:** maker store (theblackstuff.com/products.json, live 2026-11-21, 206 products): exactly two Twilight Rose products, both 'Limited Edition'-tagged — body bar `twilight-rose-limited-edition` (created 2026-06-03, published 2026-07-03, $9, sold out) and deodorant `limited-edition-natural-deodorant-dublin-rose-copy` (created 2026-06-03, published 2026-07-03, $14, available:true despite the 'sold_out' tag). **No shaving format exists** (no soap, splash, EDP, beard oil/butter, diffuser, bundle). **Scent notes unpinned** — both products have empty body_html. **Never fold Twilight Rose into Dublin Rose:** second rose scent, LE, June 2026; a future shaving-format Twilight Rose is a NEW scent entry. **Handle trap:** the deodorant handle is a copy-duplicate of the Dublin Rose deodorant listing — handle is archaeology, title is the name (same pattern as (297)/(299)). **Tag trap (again):** the 'sold_out' tag lies on available TBS LE bars/deodorants — read variant availability, never the tag. **Dataset:** zero "twilight rose" strings (241,528 rows); no SOTD presence at all. **Catalog guidance [catalog]:** no Twilight Rose entries owed today.
**(c4-narrow-300) side-note — TBS base/INCI, products.json route EXHAUSTED:** all 18 shaving soaps share one generic boilerplate body_html sentence (no INCI); 29/206 products have empty body_html. The base/INCI question still needs a tub-label photo or a rendered product-page read (live browser) — do not re-read products.json for ingredients.
**Backlog changes:** (c4-narrow-302) narrowed; (c4-narrow-300) annotated; 0 new narrow leads.
**Thread pulled:** (c4-narrow-301) — "Irish Blast" / "Atlantic Pine On Ice" frankensoaps-tag reading. Line record in lineages.md Run 2026-11-21 ~21:06 section. Full evidence note: knowledge/work/c301_frankensoaps_2026-11-21.txt; live TBS snapshot: knowledge/work/c301_tbs_products_live_2026-11-21.json; censuses: knowledge/work/c301_rechecks.py, c301_rechecks_2026-11-21.txt.
**RESOLVED (301) — tag inference PROMOTED to ESTABLISHED [catalog]:** the frankensoaps tag on the Irish Blast / Atlantic Pine On Ice shaving products is a maker-applied link, corroborated three maker-side ways: (1) the tag itself (20 frankensoaps-tagged products); (2) the handle fossils — every 2026 Irish Blast shaving listing carries an `irish-scrub` handle, every Atlantic Pine On Ice shaving listing a `pine-tar-on-ice` handle (the shaving listings were copy-duplicated from the FrankenSoap bar listings; handle = archaeology, title = name); (3) the bar/deodorant copy stating the blends. **Irish Blast = the "Irish Scrub" FrankenSoap bar** — half Irish Mountain Rain + half Citrus Cedarwood (maker copy on the bar; the deodorant copy says the same blend as "Citrus Cedarwood Blast"). **Atlantic Pine On Ice = the "Pine Tar on Ice" FrankenSoap bar** — half Atlantic Pine Tar + half Eucalyptus on Ice (maker copy on the bar). The shaving products' own copy is generic boilerplate with no blend text — the blend is established via the bar/deodorant copy, never the shaving copy.
**Fold rules [catalog]:** "Blast" vs "Scrub" (Citrus Cedarwood Blast = shaving/EDP-line name; Citrus Cedarwood Scrub = body-bar name) and "Atlantic Pine On Ice" vs "Pine Tar on Ice" are format-era names of ONE scent each — never split entries on the name difference; never fold the fusion scent into either parent (Irish Mountain Rain, Citrus Cedarwood, Atlantic Pine Tar, Eucalyptus on Ice). The FrankenSoap bars are BODY BARS ($9, product_type "Soap") — never shaving entries. The two fusion scents' shaving formats (soap $24, splash $23, EDP $13, beard oil $17, beard butter $20; created 2026-09-10, published 2026-10-22) sit inside the (297) owed maker-evidence-only set; dataset has ZERO strings for either scent (241,528 rows).
**The full FrankenSoap map (maker copy, all five bars):** Atlantic Stout = ½ Atlantic Pine Tar + ½ Black Stout; The Good Bay Rum = ½ The Good Room + ½ Galway Bay Rum; Mountain Tea = ½ Irish Mountain Rain + ½ Ginger Honey Tea; Pine Tar on Ice = ½ Atlantic Pine Tar + ½ Eucalyptus on Ice; Irish Scrub = ½ Irish Mountain Rain + ½ Citrus Cedarwood Scrub. Only Irish Scrub and Pine Tar on Ice reached shaving formats. Maker definition (2022 bar copy): "each one is (approx) half of one soap, mixed with half of another."
**Trap — "EDP Atlantic Pine" ≠ "Atlantic Pine On Ice":** a standalone mainline EDP "Atlantic Pine" (handle `cologne-atlantic-pine`, created 2024-10-14) exists — the Atlantic Pine Tar scent in EDP form. Never fold bare "Atlantic Pine" into the fusion scent. Also: the two fusion EDPs are NOT frankensoaps-tagged (they carry 'mainline-edp' + 'Limited Edition'); the Frankensoap EDP Bundle is their frankensoaps link.
**Bonus — bare "Frankensoap" in SOTD strings is DIY by default, never TBS [catalog]:** all 24 dataset "frankensoap" hits (2017–2025) are community DIY frankensoaps (melted-together scraps: "Frankensoap of Holy Black and latha", "Frankensoap Dalit Sandalwood x Vitos Green", ischiapp's "FrankenSoap DrKΩ", Stirling sample frankensoaps) — ZERO name a TBS product. The earliest hit (Vrain_19, 2017-11-23) cites "u/cadinsor's new line of frankensoaps" — the DIY concept predates TBS's branded line (2022) by years; TBS adopted the community term. Never auto-map a bare "Frankensoap" string to TBS; a TBS FrankenSoap string must name the scent (Irish Blast, Atlantic Pine On Ice, etc.).
**Backlog changes:** (c4-narrow-301) resolved; 1 new narrow lead: (304) watch whether Atlantic Stout / The Good Bay Rum / Mountain Tea ever get shaving-format releases (same pattern would apply).
**Fold rules [catalog]:**

**Fold rules [catalog]:**

**Fold rules [catalog]:**

**Fold rules [catalog]:**

**Thread pulled:** (c4-narrow-253). Line-level findings in product_lines.md Run
2026-11-22 ~11:06 section; full evidence note
knowledge/work/c253_tfs_sweep_2026-11-22.txt.
**Fold rules [catalog]:**

**Backlog changes:** (c4-narrow-253) resolved; new leads (312)–(320) (see
product_lines.md run section for the list).
**Thread pulled:** (c4-narrow-256). Line-level findings in product_lines.md Run
2026-11-22 ~13:06 section; full evidence note
knowledge/work/c256_drh_trumper_2026-11-22.txt.
**Fold rules [catalog]:**

**Backlog changes:** (c4-narrow-256) resolved; new leads (321)–(325) (see
product_lines.md run section for the list).
**Thread pulled:** (c4-narrow-321). Line-level findings in product_lines.md Run
2026-11-22 ~15:06 section; full evidence note
knowledge/work/c321_classb_audit_2026-11-22.txt.
**Fold / entry rules [catalog]:**

**Backlog changes:** (c4-narrow-321) resolved; new leads (326)–(333) (see
product_lines.md run section for the list).
**Fold/entry rules [catalog]:**

**Method note:** cross-language naming trap — before recommending a
promotion, search the catalog by both the English descriptor and the
maker's own-language name ('Pelli Sensibili' vs 'Sensitive').
**Backlog changes:** (c4-narrow-332) resolved; new leads (334)–(336) (see
product_lines.md run section for the list).

**Backlog changes:** (c4-narrow-333) resolved; new leads (337)–(339) (see
product_lines.md run section for the list).
**Thread pulled:** (c4-narrow-322). Line-level findings in product_lines.md Run
2026-11-22 ~21:06 section; full evidence note
knowledge/work/c322_drh_eucalyptus_2026-11-22.txt.
**Fold rules [catalog]:**

**Thread pulled:** (c4-narrow-323). Line-level findings in product_lines.md Run
2026-11-22 ~23:06 section; full evidence note
knowledge/work/c323_gft_cream_2026-11-22.txt.
**Fold rules [catalog]:**

**Thread pulled:** (c4-narrow-341). Line-level findings in product_lines.md
Run 2026-11-23 ~01:06 section; full evidence note
knowledge/work/c341_eucris_trap_2026-11-23.txt.
**Fold rules [catalog]:**

**Run 2026-11-23 ~03:06 (learner run; see product_lines.md Run 2026-11-23
~03:06 section + evidence note knowledge/work/c326_musgo_real_2026-11-23.txt)
[catalog]:**

**Run 2026-11-23 ~07:06 (learner run; evidence note
knowledge/work/c347_numeric_clusters_2026-11-23.txt + script
knowledge/work/c347_census.py) [catalog]:**

**Thread pulled:** (c4-narrow-237) — re-derived from scratch before finding
the 2026-11-19 19:06 resolution; the re-derivation confirms it. New value
this run is the catalog flag closures + the maker /learn/ base documentation
(see product_lines.md addendum) + the access change.

**Thread pulled:** (c4-narrow-316) + (c4-narrow-317) — second sources for Figaro and Matador as TFS-made house brands. Full detail in lineages.md Run 2026-11-25 ~17:06 section; evidence note knowledge/work/c316_c317_figaro_matador_2026-11-25.txt.
**Findings (established unless noted):**

**Facts added:** product_aliases.md (this run section [catalog] — Matador warning + two-Figaro rule + BdF distinction); lineages.md (run section [catalog]); product_lines.md (run section); backlog.md (run line); learning_log.md (this entry).

**Facts added:** product_aliases.md (this run section [catalog] — Figaro brand-group rule, Italian/Hungarian collision warning, (407)/(408) resolutions, (406) partial, RR Classic fold rule); lineages.md (run section [catalog]); glossary.md (Figaro ambiguity entry); backlog.md (run line); learning_log.md (this entry).

**Facts added:** product_aliases.md (this run section [catalog]); lineages.md (run section [catalog]); product_lines.md (run section); glossary.md (Figaro entry correction); backlog.md (run line); learning_log.md (this entry).

**Facts added:** product_aliases.md (this run section [catalog]); lineages.md (run section [catalog]); backlog.md (run line); learning_log.md (this entry).

**Facts added:** product_aliases.md (this run section [catalog]); product_lines.md (run section [catalog]); lineages.md (run section [catalog]); backlog.md (run line); learning_log.md (this entry).

**Facts added:** product_aliases.md (this run section [catalog]); lineages.md (run section [catalog]); backlog.md (run line); learning_log.md (this entry).

**Facts added:** product_aliases.md (this run section [catalog]); lineages.md (run section [catalog]); product_lines.md (run section [catalog]); backlog.md (run line); learning_log.md (this entry).

**Facts added:** product_aliases.md (this run section [catalog]); lineages.md (run section [catalog]); product_lines.md (run section [catalog]); backlog.md (run line); learning_log.md (this entry).

**Facts added:** product_aliases.md (this run section [catalog]); lineages.md (run section [catalog]); product_lines.md (run section [catalog]); backlog.md (run line); learning_log.md (this entry).
**Mastro Miche fold rules [catalog]** (full thread in lineages.md Run 2026-11-26 ~21:06):

## Product aliases

- [[aliases/lab-blue|"Lab Blue"]]
- [[aliases/wizamet-super-iridium-polsilver-super-iridium|Wizamet Super Iridium ≠ Polsilver Super Iridium]]
- [[aliases/gem-platinum-diamond-glide-is-a-double-edge-blade|GEM Platinum Diamond Glide is a DOUBLE-EDGE blade]]
- [[aliases/gem-slim-v-flat-top-is-not-a-gem-model-name|"GEM Slim V Flat Top" is NOT a GEM model name]]
- [[aliases/wolfman-wr3-gem-format-head-wr4-artist-club-head|Wolfman WR3 = GEM-format head; WR4 = Artist Club head]]
- [[aliases/sticky-community-nickname-for-wilkinson-swords-1960s-de-razor-not-a-model-name|"Sticky" = community nickname for Wilkinson Sword's 1960s DE razor (not a model name, not the modern Classic)]]
- [[aliases/bare-name-conventions|Bare-name conventions]]
- [[aliases/the-recency-trap-methodological-2026-10-21-when-a-dataset-string-matches-no|The recency trap (methodological, 2026-10-21). When a dataset string matches NO known product, check for a]]
- [[aliases/bbs-0-personna-new-angle-70-community-nickname-2026-10-21|"BBS-0" = Personna "New Angle 70" (community nickname, 2026-10-21)]]
- [[aliases/the-freedberg-razorock-emperor-former-name-2026-11-06|"The Freedberg" = RazoRock Emperor (former name, 2026-11-06)]]
- [[aliases/amazlenut-b-and-m-barrister-and-mann-amazelnut-2026-11-01|"Amazlenut (B&M)" → Barrister and Mann "Amazelnut" (2026-11-01)]]
- [[aliases/watchmen-the-watchman-zingari-man-2026-11-04|"Watchmen" → The Watchman (Zingari Man) (2026-11-04)]]
- [[aliases/barritser-barrister-2026-11-03|"Barritser" → Barrister (2026-11-03)]]
- [[aliases/oggalla-ogallala-2026-11-06|"Oggalla" → Ogallala (2026-11-06)]]
- [[aliases/duxham-duplex-shavette-durham-duplex-2026-10-29|"Duxham Duplex shavette" → Durham Duplex (2026-10-29)]]
- [[aliases/personna-specimen-prep-blade|"Personna Specimen Prep (Blade)"]]
- [[aliases/baili-model-code-normalization-rules-2026-10-23-full-analysis-in-hardwarelore-md|Baili model-code normalization rules (2026-10-23; full analysis in hardwarelore.md)]]
- [[aliases/kismet-german-hair-shaper-blade-brand-2026-10-21|"Kismet" = German hair-shaper blade brand (2026-10-21)]]
- [[aliases/name-collision|NAME COLLISION]]
- [[aliases/kismet-maker-attribution-resolved-2026-10-22|Kismet MAKER ATTRIBUTION — RESOLVED (2026-10-22)]]
- [[aliases/personna-travel-is-a-descriptor-not-a-product|"Personna travel" is a descriptor, NOT a product]]
- [[aliases/gillette-airline-tech-is-a-coined-provenance-descriptor-not-a-product-resolved|"Gillette Airline Tech" is a coined provenance descriptor, NOT a product (RESOLVED 2026-10-29). wegian]]
- [[aliases/kismett-hair-shaper|kismett hair shaper]]
- [[aliases/kismet-hai-shaper|kismet hai shaper]]
- [[aliases/wholly-law-wholly-kaw-2026-11-10|"Wholly Law" → Wholly Kaw (2026-11-10)]]
- [[aliases/b-and-m-spice-naming-trap|B&M "Spice" naming trap]]
- [[aliases/tatra-tatara-naming-trap-established-2026-10-21|Tatra ≠ Tatara (naming trap, established 2026-10-21)]]
- [[aliases/the-gillette-blue-blade-family-four-distinct-products-share-one-name-space|The Gillette "Blue" blade family — FOUR distinct products share one name space]]
- [[aliases/dapper-dragon-soaps-ouroboros|Dapper Dragon Soaps "Ouroboros"]]
- [[aliases/beaver-woodwright|"Beaver Woodwright"]]
- [[aliases/bandit-collab-cluster|"Bandit" collab cluster]]
- [[aliases/chatillon-lux-observed-misspellings-mined-2026-10-21|Chatillon Lux observed misspellings (mined 2026-10-21)]]
- [[aliases/wholly-kaw-spelling-variants-mined-2026-10-22|Wholly Kaw spelling variants (mined 2026-10-22)]]
- [[aliases/wax-pass-was-u-j-mts-pre-bufflehead-sampling-phase-not-a-brand|"Wax Pass" was u/j-mt's pre-Bufflehead sampling phase, NOT a brand]]
- [[aliases/grooming-dept-maol-frankenlime|"Grooming Dept / MAOL - Frankenlime"]]
- [[aliases/primos|"primos"]]
- [[aliases/house-of-mammoth-indigo-renamed-mood-indigo-2021-early-2022|House of Mammoth "Indigo" = renamed "Mood Indigo" (2021→early 2022)]]
- [[aliases/stirling-kaboom-deton-8-rename-2019|Stirling "Kaboom" → "Deton-8" (rename, 2019)]]
- [[aliases/zingari-man-the-gypsy|Zingari Man "The Gypsy"]]
- [[aliases/caties-bubbles-blugere-renamed-jersey-blues|Catie's Bubbles "Blugere" = renamed "Jersey Blues"]]
- [[aliases/dusy-kabinett-klar-kabinett-reincarnated|Dusy Kabinett = Klar Kabinett reincarnated]]
- [[aliases/noble-otter-hamam-renamed-hamami|Noble Otter "Hamam" = renamed "Hamami"]]
- [[aliases/lord-tajam-egypt-lord-platinum-regional-rebrand-resolved-2026-10-30|Lord "Tajam" (Egypt) = Lord Platinum regional rebrand (RESOLVED 2026-10-30]]
- [[aliases/the-handlebar-supply-ethos-grooming-essentials-caution-2026-10-22-corrected|"The Handlebar Supply" ≠ Ethos Grooming Essentials (caution, 2026-10-22; CORRECTED 2026-10-26]]
- [[aliases/the-cornfed-viking|The Cornfed Viking]]
- [[aliases/makers-own-announcement-2025-01-25-old-story-names-new-note-number-names|Maker's own announcement (2025-01-25): old story names → new note+number names. Canonical = the NEW name; old name =]]
- [[aliases/six-lassco-scents-live-on-as-chiseled-face-products-lineage-in-lineages-md-in|SIX LASSCo scents live on as Chiseled Face products (lineage in lineages.md), in two waves. They are CONTINUATIONS]]
- [[aliases/matcher-guidance-bare-black-rose-soap-strings-need-brand-date-to-disambiguate|Matcher guidance: bare "Black Rose" soap strings need brand + date to disambiguate (LA pre-2021; CF 2021-04-13+; "The]]
- [[aliases/correction-2026-11-01|CORRECTION (2026-11-01)]]
- [[aliases/through-the-fire-fine-crafts-plural-ttffcrafts-com-2024-through-the-fire-fine|"Through the Fire Fine Crafts" (plural, ttffcrafts.com, 2024+) = "Through the Fire Fine Craft"]]
- [[aliases/2019-2021-a-scent|2019–2021: a SCENT]]
- [[aliases/2020-2023-the-bases-other-name|2020–2023: the base's other name]]
- [[aliases/2023-the-brand-line|2023+: the brand/line]]
- [[aliases/reverence-revenance-aion-skincare-scent|Reverence / Revenance (Aion Skincare scent)]]
- [[aliases/smdf|"SMdF"]]
- [[aliases/crystal-vs-israeli-reds-vs-israeli-personnas|"Crystal" vs "Israeli Reds" vs "Israeli Personnas"]]
- [[aliases/faux-fusion-rebranded-dorco-pace-6-lead-2026-10-24|"Faux Fusion" = rebranded Dorco Pace 6+ (lead, 2026-10-24)]]
- [[aliases/faux-fusion-resolved-2026-10-25|"Faux Fusion" RESOLVED 2026-10-25]]
- [[aliases/pinaud-clubman-and-pinaud-clubman-are-one-brand-group-the-us-clubman-line-now|"Pinaud", "Clubman", and "Pinaud Clubman" are ONE brand group (the US Clubman line, now owned by American International]]
- [[aliases/big-ben-is-two-products-split-by-field-never-by-name|"Big Ben" is TWO products, split by FIELD, never by name]]
- [[aliases/sir-sir|"SIR" = "Sir"]]
- [[aliases/m-uer-and-wirtz-missing-the-second-r-is-a-pervasive-dataset-typo|"Mäuer & Wirtz" (missing the second r) is a pervasive dataset typo]]
- [[aliases/dupe-caution|Dupe caution]]
- [[aliases/kent-sb2|Kent SB2]]
- [[aliases/false-friend-kent-of-inglewood-is-not-kent-brushes|FALSE FRIEND: "Kent of Inglewood" is NOT Kent Brushes]]
- [[aliases/kent-cream-kent-shaving-cream-strings|"Kent cream" / "Kent Shaving Cream" strings]]
- [[aliases/rejected-rebrand-bluebeards-revenge|REJECTED rebrand: Bluebeard's Revenge]]
- [[aliases/enders-dollar-razor|"Enders' Dollar Razor"]]
- [[aliases/christy-christy-se-christy-co-massage-bar-se-not-enders|"Christy" / "Christy SE" → Christy Co. Massage Bar SE, NOT Enders]]
- [[aliases/enders-by-christy-no-dataset-strings-yet-enders-speed-family|"Enders by Christy" (no dataset strings yet) → Enders Speed family]]
- [[aliases/correction-of-a-standing-backlog-guess|CORRECTION of a standing backlog guess]]
- [[aliases/hoffmans-broken-rebranded-burn-the-ships|"Hoffman's Broken" = rebranded "Burn the Ships"]]
- [[aliases/catalog-guidance-catalog|Catalog guidance [catalog] (aliases)]]
- [[aliases/new-leads|New leads (aliases)]]
- [[aliases/florena-bare-strings-are-not-nivea|"Florena" bare strings are NOT Nivea]]
- [[aliases/method-note-the-refinement-pattern|Method note (the refinement pattern)]]
- [[aliases/ss-cola-sudsy-soapery-cola-author-scoped-abbreviation-lead|"SS Cola" → Sudsy Soapery Cola (author-scoped abbreviation, lead)]]
- [[aliases/razorock-blondie-rebranded-zenith-80n-established-community|RazoRock "Blondie" = rebranded Zenith 80N (established, community)]]
- [[aliases/antica-barbieria-colla-abc-boar-zenith-b03-a26-zenith-b2|Antica Barbieria Colla (ABC) boar ≈ Zenith B03-A26 ("Zenith B2") (aliases)]]
- [[aliases/gillette-astra-is-one-authors-styling-not-a-product-line|"Gillette Astra" is one author's styling, not a product line]]
- [[aliases/b-and-b-auto-censors-a-s-s-read|B&B auto-censors "A.S.S." — read "]]
- [[aliases/astra-blue-bare-blue-blue-blue-pack-the-superior-stainless|"Astra Blue" bare / "(Blue)" / "[Blue]" / "blue-pack" = the Superior Stainless]]
- [[aliases/tass-the-artisan-soap-shoppe|"TASS" = The Artisan Soap Shoppe]]
- [[aliases/hema-de-blades-private-label-personna-made-in-israel|"HEMA" DE blades = private-label Personna made in Israel]]
- [[aliases/vokshod-166u-40a-voshkohd-17u|"Vokshod" (166u/40a) + "Voshkohd" (17u)]]
- [[aliases/persona-116u-10a-cartridge-blade-fields-personna-brand-level-the-matched-target|"Persona" (116u/10a, cartridge/blade fields) → Personna (brand-level; the matched target was Twin Pivot Plus]]
- [[aliases/perssona-blue-53u|"Perssona Blue" (53u)]]
- [[aliases/merker-34c-hd-74u-mercur-34c-15u-2a-merkur-mk23c-14u-merkur-34c|"Merker 34C HD" (74u) + "Mercur 34C" (15u/2a) + "Merkur MK23C" (14u) → Merkur 34C]]
- [[aliases/mhule-r89-20u|"Mhule R89" (20u)]]
- [[aliases/gilette-minora-stainless-28u-2a-gilette-7-oclock-green-27u-gillette-minora|"Gilette Minora Stainless" (28u/2a), "Gilette 7 O'clock (Green)" (27u) → Gillette Minora Stainless]]
- [[aliases/gillette-platinium-20u-gillette-platinun-18u|"Gillette Platinium" (20u) + "Gillette Platinun" (18u)]]
- [[aliases/shick-injector-21u-4a|"Shick Injector" (21u/4a)]]
- [[aliases/bolanzo-14u|"Bolanzo" (14u)]]
- [[aliases/saponificio-vatesino-70th-anniversary-soap-31u|"Saponificio Vatesino - 70th anniversary - Soap" (31u)]]
- [[aliases/chatillion-lux-pure-lavender-25u|"Chatillion Lux Pure Lavender." (25u)]]
- [[aliases/chanel-bleau-de-chanel|"Chanel – Bleau de Chanel"]]
- [[aliases/pinuad-clubman-aftershave-lotion-33u|"Pinuad - Clubman Aftershave Lotion" (33u)]]
- [[aliases/rapira-swedish-super-steel-28u-2a|"Rapira Swedish Super Steel" (28u/2a)]]
- [[aliases/stirling-rambling-man-49u-2a|"Stirling Rambling Man" (49u/2a)]]
- [[aliases/personna-hairshaper-16u|"Personna hairshaper" (16u)]]
- [[aliases/pol-silver-48u-12a-pol-silver-si-15u-2a|"Pol Silver" (48u/12a) + "Pol-Silver SI" (15u/2a)]]
- [[aliases/acutech-pro-15u|"AcuTech Pro" (15u)]]
- [[aliases/bbysmooth-16u|"BBYSMOOTH" (16u)]]
- [[aliases/att-se1-76u-9a-above-the-tie-s1-slant|"ATT SE1" (76u/9a) → Above the Tie S1 Slant]]
- [[aliases/barrister-and-mann-lavender-interupted-37u|"Barrister & Mann - Lavender Interupted" (37u)]]
- [[aliases/southern-witchcrafts-incopreal-soap-77u|"Southern Witchcrafts Incopreal soap" (77u)]]
- [[aliases/catie-s-bubbles-berry-good-noah-36u|"Catie’s Bubbles – Berry Good Noah" (36u)]]
- [[aliases/spearhead-seaforth-3-scotts-18u|"Spearhead – Seaforth! 3 Scotts" (18u)]]
- [[aliases/the-holy-black-gunpower-spice-16u|"The Holy Black - Gunpower Spice" (16u)]]
- [[aliases/london-razors-coffee-and-contemplation-14u|"London Razors – Coffee and Contemplation" (14u)]]
- [[aliases/barrister-and-mann-passifloria-15u|"Barrister and Mann - Passifloria" (15u)]]
- [[aliases/aqua-di-gio-44u|"Aqua Di Gio" (44u)]]
- [[aliases/pacific-shave-co-caffeinated-aftershave-balm-27u|"Pacific Shave Co. - Caffeinated Aftershave Balm" (27u)]]
- [[aliases/stirling-falskally-15u|"Stirling Falskally" (15u)]]
- [[aliases/razorock-mission-15u|"RazoRock Mission" (15u)]]
- [[aliases/noble-otter-noc1-78u-noble-otter-noc1-36u-noble-otter-no1c-razor|"Noble Otter NOC1" (78u) + "Noble Otter (NOC1)" (36u) → Noble Otter NO1C razor]]
- [[aliases/likegrandpa-26u|"@likegrandpa" (26u)]]
- [[aliases/b-and-m-vanille-21u-8a|"B&M Vanille" (21u/8a)]]
- [[aliases/hom-almond-leather-bath-soap-266u-1a-author-scoped|"HoM Almond Leather Bath Soap" (266u/1a, author-scoped)]]
- [[aliases/as-suffix-aftershave-variant-convention|"AS" suffix = aftershave-variant convention]]
- [[aliases/maggard-v2oc-22u|"Maggard V2OC" (22u)]]
- [[aliases/stirling-oil-strings-bergamot-lavender-40u-ozark-mountain-35u-gentleman-33u|"Stirling … oil." strings (Bergamot Lavender 40u, Ozark Mountain 35u, Gentleman 33u, Arkadia 28u, Mountain Man 27u, Bay]]
- [[aliases/merkur-41c-89u-catalog-has-attested-unverified-entries-the-real-merkur-1904|"Merkur 41C" (89u; catalog has attested unverified entries) = the real Merkur "1904" open-comb, short hex handle (B&B]]
- [[aliases/parker-65r-15u-corroborated-unverified-entry-real-3-piece-engraved-black-oxide|"Parker 65R" (15u + corroborated unverified entry) = real 3-piece, engraved black-oxide handle (countryknives.com]]
- [[aliases/edwin-jagger-de86-66u-3a-edwin-jagger-de86rc-20u-edwin-jagger-de87-24u-5a-de86|"Edwin Jagger DE86" (66u/3a) / "Edwin Jagger DE86RC" (20u) / "Edwin Jagger DE87" (24u/5a) / "DE86" (19u) = real]]
- [[aliases/shavent-121u-2a-real-german-brand-shavent-munich-founded-2020-father-daughter|"Shavent" (121u/2a) = real German brand (Shavent, Munich; founded 2020; father-daughter Armin Lutz Seidel + Romy]]
- [[aliases/timor-30u-10a-real-solingen-blade-brand-loccitane-baux-real-loccitane-fragrance|"Timor" (30u/10a) = real Solingen blade brand; "L'Occitane Baux" = real L'Occitane fragrance; "Barrister & Mann Ferox"]]
- [[aliases/feather-super-79u-7a-in-blade-field-almost-surely-the-feather-artist-club|"Feather Super" (79u/7a) in blade field = almost surely the Feather Artist Club Professional Super (PS-20) blade, NOT]]
- [[aliases/routine-text-false-positives-never-products-never-aliases-shower-shower-cold|Routine-text false positives (never products, never aliases): "Shower"/"shower"/"Cold Water"/"Water"/"cold]]
- [[aliases/parker-111w-real-parker-model|"Parker 111W" = real Parker model]]
- [[aliases/brokenjaw622s-edwin-jagger-111w-2024-2026-3-strings-brand-misattribution|brokenjaw622's "Edwin Jagger 111W" (2024–2026, 3 strings) = brand misattribution]]
- [[aliases/blade-field-bare-feather-super-79u-7a-at-mining-201-rechecked-includes-razor|Blade-field bare "Feather Super" (79u/7a at mining; 201 rechecked = includes razor-field Alumigoose context)]]
- [[aliases/persona-super-personna-super-stainless-usa-made-accutec-verona|"Persona Super" = Personna Super Stainless (USA-made, AccuTec Verona)]]
- [[aliases/grooming-dept-otium-real-grooming-dept-scent|"Grooming Dept Otium" = REAL Grooming Dept scent]]
- [[aliases/merkur-super-blade-field-shorthand-for-the-merkur-super-platinum-de-blade|"Merkur Super" = blade-field shorthand for the Merkur Super Platinum DE blade (Solingen)]]
- [[aliases/single-author-zero-web-hit-typo|Single-author + zero-web-hit ≠ typo]]
- [[aliases/author-pin-rule-p-21-reaffirmed-in-miniature|Author-pin rule (P-21) reaffirmed in miniature]]
- [[aliases/miner-near-misses-that-must-not-be-trusted|Miner near-misses that must NOT be trusted]]
- [[aliases/hoffmans-x-aka-brushworx-the-collab-brush|"Hoffman's x AKA Brushworx" = the collab brush]]
- [[aliases/hoffman-base-a-posters-base-tagging-convention-not-a-maker-distinction|"(Hoffman Base)" = a poster's base-tagging convention, not a maker distinction]]
- [[aliases/amazons-burn-the-ships-hoffmans-burn-the-ships|Amazon's "Burn The Ships" ≠ Hoffman's "Burn the Ships"]]
- [[aliases/red-hollow-dead-hollow|"Red Hollow" ≠ "Dead Hollow"]]
- [[aliases/name-form-folds-one-brand-group|Name-form folds (one brand group)]]
- [[aliases/hoffmans-grooming-broken|"Hoffman's Grooming - Broken"]]
- [[aliases/catalog-actionable-see-lineages-md-entry-for-sourcing-1-the-two-unverified-a|Catalog-actionable (see lineages.md entry for sourcing): (1) the two unverified "A Date With Mrs. Claus" clusters]]
- [[aliases/colonel-conk-soaps-are-vdh-made-not-the-other-way-round-2026-11-06|Colonel Conk soaps are VDH-made, NOT the other way round (2026-11-06)]]
- [[aliases/prosaro-green-proraso-menthol-and-eucalyptus-green-2026-11-02|"Prosaro Green" → Proraso Menthol & Eucalyptus (Green) (2026-11-02)]]
- [[aliases/b-and-m-soa-10u-7a-soap-soapmakers-of-awesometown|"B&M SoA" (10u/7a, soap) → Soapmakers of Awesometown]]
- [[aliases/b-and-m-lpc-13u-5a-barrister-and-mann-lpc-7u-1a-lpc-etc-70-rows-2016-2021-le|"B&M LPC" (13u/5a) / "Barrister and Mann LPC" (7u/1a) / "LPC." etc. (70 rows 2016–2021) → Le Petit Chypré (Latha base)]]
- [[aliases/b-and-m-llc-9u-4a-2017-b-and-m-llc-b-and-m-llc-lime-lavender-cedarwood|"B&M LLC" (9u/4a, 2017) / "B&M LLC" / "B&M-LLC" → Lime, Lavender, Cedarwood]]
- [[aliases/barrister-and-mann-c2-6u-1a-b-and-m-c2-b-and-m-c2-edp-c2-as-citricuy|"Barrister and Mann - C2" (6u/1a) / "B&M C2" / "B&M C2 edp" / "C2 AS" → Citricuyá]]
- [[aliases/dr-jons-1803-12u-4a-dr-jons-1803-a-real-scent-never-fold-into-dr-jons-13|"Dr. Jon's 1803" (12u/4a) → Dr. Jon's 1803, a REAL scent (never fold into "Dr. Jon's 13"]]
- [[aliases/mercur-merker-34c-family-extensions-merker-34c-6u-1a|"Mercur/Merker 34C" family extensions: "Merker 34c" (6u/1a)]]
- [[aliases/caities-bubbles-berry-good-noah-13u-1a|"Caitie's Bubbles Berry Good Noah." (13u/1a)]]
- [[aliases/barrister-and-mann-dickens-revisted-aftershave-trythatsoap-13u-6a|"Barrister and Mann - Dickens Revisted - Aftershave" (13u/6a)]]
- [[aliases/chatillion-lux-sunrise-on-lasalle-13u-1a|"Chatillion Lux Sunrise on LaSalle" (13u/1a)]]
- [[aliases/summer-break-soaps-wood-shop-edp-13u-1a|"Summer Break Soaps Wood Shop EdP" (13u/1a)]]
- [[aliases/stirling-conifferous-12u-1a|"Stirling Conifferous" (12u/1a)]]
- [[aliases/karve-alum-sb-b-12u-1a-karve-brass-sb-a-8u-2a-karve-brass-sb-f-6u-1a-karve-alum|"Karve alum SB-B" (12u/1a) / "Karve Brass SB A" (8u/2a) / "Karve Brass SB F" (6u/1a) / "Karve alum SB-C" (6u/4a) →]]
- [[aliases/southern-witchcraft-fougere-nemeta-12u-4a|"Southern Witchcraft - Fougere Nemeta" (12u/4a)]]
- [[aliases/barrister-and-mann-chesire-balm-12u-1a|"Barrister and Mann - Chesire Balm" (12u/1a)]]
- [[aliases/zingariman-unscented-after-shave-balm-12u-1a|"ZingariMan – Unscented After Shave Balm" (12u/1a)]]
- [[aliases/barrister-and-mann-tuesday-aftershave-trythatsoap-12u-3a|"Barrister & Mann - Tuesday - Aftershave" (12u/3a)]]
- [[aliases/cl-rose-santal-as-13u-4a-dg-88-chestnut-st-as-11u-1a-cl-santal-auster-10u-6a-cl|"CL Rose Santal AS" (13u/4a) / "DG 88 Chestnut St AS" (11u/1a) / "CL Santal Auster" (10u/6a) / "CL Nefertiti" (11u/3a)]]
- [[aliases/sv-stella-alpina-12u-4a|"SV Stella Alpina" (12u/4a)]]
- [[aliases/personna-pdg-12u-2a|"Personna PDG" (12u/2a)]]
- [[aliases/maggard-lime-and-bergamot-11u-7a|"Maggard Lime and Bergamot" (11u/7a)]]
- [[aliases/balzano-11u-5a|"Balzano" (11u/5a)]]
- [[aliases/penhaligons-sartorial-11u-2a|"Penhaligons Sartorial" (11u/2a)]]
- [[aliases/personna-blues-11u-2a|"Personna Blues" (11u/2a)]]
- [[aliases/schick-pro-line-p-30-11u-1a-schick-pro-line-8u-2a-schick-pro-line-6u-1a-shick|"Schick Pro Line P-30" (11u/1a) / "Schick Pro Line" (8u/2a) / "Schick Pro-line" (6u/1a) / "Shick ProLine" (6u/1a)]]
- [[aliases/gillette-7o-clock-super-stainless-11u-1a|"Gillette 7o clock Super stainless" (11u/1a)]]
- [[aliases/astras-11u-2a|"Astras" (11u/2a)]]
- [[aliases/permasharps-11u-2a|"Permasharps" (11u/2a)]]
- [[aliases/wilkison-sword-11u-1a|"Wilkison Sword" (11u/1a)]]
- [[aliases/london-razos-mountain-laurel-edp-11u-1a|"London Razos - Mountain Laurel - EdP" (11u/1a)]]
- [[aliases/creed-adventus-11u-2a|"Creed - Adventus" (11u/2a)]]
- [[aliases/bic-chrome-platinium-11u-2a|"BIC Chrome Platinium" (11u/2a)]]
- [[aliases/gentlemens-nod-musashi-11u-1a|"Gentlemen's Nod – Musashi" (11u/1a)]]
- [[aliases/barrister-and-mann-vanille-11u-2a|"Barrister and Mann Vanille" (11u/2a)]]
- [[aliases/barrister-and-mann-limon-11u-1a-fragrance-latha-limon|"Barrister and Mann - Limon" (11u/1a, fragrance) → Latha Limon]]
- [[aliases/terre-du-hermes-10u-1a|"Terre du Hermes" (10u/1a)]]
- [[aliases/zingari-man-the-sea-farer-7u-1a|"Zingari Man - The Sea Farer" (7u/1a)]]
- [[aliases/soap-commander-honour-7u-1a|"Soap Commander Honour" (7u/1a)]]
- [[aliases/stirling-arcadia-7u-1a|"Stirling Arcadia" (7u/1a)]]
- [[aliases/declaration-grooming-la-petit-prairie-7u-1a|"Declaration Grooming La Petit Prairie" (7u/1a)]]
- [[aliases/stirling-unsented-balm-7u-1a|"Stirling - Unsented - Balm" (7u/1a)]]
- [[aliases/b-and-m-full-measure-of-men-7u-1a|"B&M - Full measure of men" (7u/1a)]]
- [[aliases/astra-s-p-7u-4a|"Astra s/p" (7u/4a)]]
- [[aliases/cella-bongiorno-al-sandalo-7u-4a|"Cella - Bongiorno al Sandalo" (7u/4a)]]
- [[aliases/voskhods-9u-3a|"Voskhods" (9u/3a)]]
- [[aliases/mickey-lee-soapworks-colonia-di-agrumes-7u-1a|"Mickey Lee Soapworks Colonia di Agrumes" (7u/1a)]]
- [[aliases/blacklands-vector-ac-9u-1a|"Blacklands Vector AC" (9u/1a)]]
- [[aliases/gc0-84p-9u-1a|"GC0.84P" (9u/1a)]]
- [[aliases/proraso-refrescante-aftershave-9u-1a|"Proraso - Refrescante - Aftershave" (9u/1a)]]
- [[aliases/sperahead-shaving-company-3-scots-9u-1a|"Sperahead Shaving Company – 3 Scots" (9u/1a)]]
- [[aliases/razorock-de1-9u-2a-razor-field|"Razorock de1" (9u/2a, razor field)]]
- [[aliases/chiseledface-summer-storm-aftershave-8u-1a|"Chiseledface Summer Storm Aftershave" (8u/1a)]]
- [[aliases/gillette-platnum-8u-1a|"Gillette Platnum" (8u/1a)]]
- [[aliases/astra-superior-platium-8u-1a|"Astra - Superior Platium" (8u/1a)]]
- [[aliases/apr-velours-noir-edt-8u-2a|"APR Velours Noir EdT" (8u/2a)]]
- [[aliases/summer-break-soaps-shhh-8u-1a|"Summer Break Soaps - Shhh!" (8u/1a)]]
- [[aliases/wolfman-mr2-8u-1a|"Wolfman MR2" (8u/1a)]]
- [[aliases/parker-solo-edge-8u-1a|"Parker Solo Edge" (8u/1a)]]
- [[aliases/reminiscence-patchouli-8u-1a|"Reminiscence- Patchouli" (8u/1a)]]
- [[aliases/noble-otter-nobc1-8u-1a|"Noble Otter (NOBC1)" (8u/1a)]]
- [[aliases/rouge-perfumery-mousse-illuminee-fragrantica-8u-1a|"Rouge Perfumery Mousse Illuminee" (8u/1a)]]
- [[aliases/stirling-sdm-8u-3a-aftershave-soap|"Stirling SDM" (8u/3a, aftershave/soap)]]
- [[aliases/wk-washingtons-blend-8u-2a|"WK Washington's Blend" (8u/2a)]]
- [[aliases/stirling-executive-man-oil-8u-1a|"Stirling Executive Man oil" (8u/1a)]]
- [[aliases/cf-orange-creamsicle-6u-2a|"CF Orange Creamsicle" (6u/2a)]]
- [[aliases/lasso-topanga-fougere-6u-1a|"LASSO Topanga Fougere" (6u/1a)]]
- [[aliases/merker-34c-6u-1a|"Merker 34c" (6u/1a)]]
- [[aliases/myrsol-aqua-balsamica-6u-3a|"Myrsol Aqua Balsamica" (6u/3a)]]
- [[aliases/black-ship-grooming-phillips-fougere-6u-1a|"Black Ship Grooming "Phillips Fougere"" (6u/1a)]]
- [[aliases/aqua-di-gio-6u-6a|"Aqua di Gio" (6u/6a)]]
- [[aliases/talbot-authors-ridge-6u-2a|"Talbot Author's Ridge" (6u/2a)]]
- [[aliases/ever-ready-stream-line-6u-1a|"Ever Ready Stream Line" (6u/1a)]]
- [[aliases/zingari-manthe-socialite-aftershave-6u-1a|"Zingari ManThe Socialite Aftershave" (6u/1a)]]
- [[aliases/stirling-soap-co-deep-blu-sea-eau-de-toilette-6u-1a|"Stirling Soap Co. - Deep Blu Sea - Eau de Toilette" (6u/1a)]]
- [[aliases/shannons-soap-indigo-oud-6u-2a|"Shannon's Soap - Indigo Oud" (6u/2a)]]
- [[aliases/loccitane-6u-1a-aftershave|"Loccitane" (6u/1a, aftershave)]]
- [[aliases/chatillon-lux-1904-edp-6u-4a|"Chatillon Lux - 1904 - EdP" (6u/4a)]]
- [[aliases/chatillon-lux-yuzu-rose-patchoulli-6u-1a|"Chatillon Lux - Yuzu/Rose/Patchoulli" (6u/1a)]]
- [[aliases/pinaud-clubman-aftershave-lotion-6u-1a|"Pinaud - Clubman Aftershave Lotion" (6u/1a)]]
- [[aliases/stirling-soap-co-6ix7even-6u-1a|"Stirling Soap Co. - 6ix7even" (6u/1a)]]
- [[aliases/barrister-mann-leviathannn-6u-1a|"barrister + mann LEVIATHANNN" (6u/1a)]]
- [[aliases/stirling-vanilla-sandlewood-6u-1a|"Stirling Vanilla Sandlewood." (6u/1a)]]
- [[aliases/sbsw-hook-6u-3a-storybook-soapworks-hook|"SBSW Hook" (6u/3a) → Storybook Soapworks Hook]]
- [[aliases/dg-ypr-6u-2a-soap-yuzu-rose-patchouli-ypr-author-scoped-abbreviation-cf-the|"DG YPR" (6u/2a, soap) → Yuzu/Rose/Patchouli ("YPR" author-scoped abbreviation, cf. the glossary YRP lead; 2 authors]]
- [[aliases/catiesbubbles-6u-1a-caties-bubbles-handle-as-brand-product-unpinned|"@catiesbubbles" (6u/1a) → Catie's Bubbles (handle-as-brand; product unpinned]]
- [[aliases/stirlingsoap-9u-1a|"@stirlingsoap" (9u/1a)]]
- [[aliases/likegrandpa-already-on-file-same-pattern|"@likegrandpa" already on file (same pattern)]]
- [[aliases/fatip-picollo-6u-2a|"Fatip Picollo" (6u/2a)]]
- [[aliases/edwin-jagger-89-6u-1a|"Edwin Jagger - 89" (6u/1a)]]
- [[aliases/razorock-mission-already-on-file-razo-rock-baby-smooth-9u-2a|"RazoRock Mission" already on file; "Razo Rock Baby Smooth" (9u/2a)]]
- [[aliases/shick-injector-already-on-file-shick-injector-blade-7u-1a-schick-injector|"Shick Injector" already on file; "Shick Injector blade." (7u/1a) → Schick Injector Blades; "Shick G4" (9u/1a) → Schick]]
- [[aliases/skinbracer-7u-3a|"Skinbracer" (7u/3a)]]
- [[aliases/pol-silver-7u-1a|"pol silver" (7u/1a)]]
- [[aliases/personna-lab-blues-7u-4a-personna-comfort-coated|"Personna Lab Blues" (7u/4a) → Personna Comfort Coated]]
- [[aliases/proraso-white-pre-10u-1a-proraso-white-pre-9u-1a-proraso-pre-9u-1a-preshave|"Proraso white Pre" (10u/1a) / "Proraso white pre" (9u/1a) / "Proraso Pre" (9u/1a, preshave) / "Proraso - Pre Shave]]
- [[aliases/royall-bay-rhum-57-7u-1a-royall-bay-rhum-57-variant-tag|"Royall Bay Rhum 57" (7u/1a) → Royall Bay Rhum ("57" variant tag]]
- [[aliases/highland-spring-soap-co-green-door-7u-2a-highland-springs-soap-co-green-door|"Highland Spring Soap Co. - Green Door" (7u/2a) → Highland Springs Soap Co. Green Door ("Spring" singular variant]]
- [[aliases/southern-witchcrafts-grapefruit-splash-8u-1a-sw-gravefruit-the-pun-name-is-the|"Southern Witchcrafts - Grapefruit splash" (8u/1a) → SW Gravefruit (the pun name is the product; "Grapefruit" is the]]
- [[aliases/sylva-7u-3a-fragrance-chatillon-lux-sylva-edp-retired-parfums-scent|"Sylva" (7u/3a, fragrance) → Chatillon Lux Sylva EdP (retired Parfums scent; thescentbase list corroborated by dataset]]
- [[aliases/caties-bubbles-maggard-razors-2023-meetup-10u-1a-the-2023-maggard-meetup|"Catie's Bubbles – Maggard Razors 2023 Meetup" (10u/1a) → the 2023 Maggard Meetup exclusive (2023-dated strings from 5]]
- [[aliases/hom-dg-cerberus-11u-1a|"HoM/DG - Cerberus" (11u/1a)]]
- [[aliases/chatillon-lux-88-chestnut-st-edc-7u-1a|"Chatillon Lux - 88 Chestnut St - EdC" (7u/1a)]]
- [[aliases/caties-bubbles-miracle-edp-7u-1a-fragrance|"Catie's Bubbles - Miracle EdP" (7u/1a, fragrance)]]
- [[aliases/razorock-what-the-puck-black-7u-1a|"Razorock 'what the puck' black" (7u/1a)]]
- [[aliases/merkur-42c-12u-4a-merkur-42c-7u-3a-real|"Merkur 42C" (12u/4a) / "Merkur 42c" (7u/3a) = REAL]]
- [[aliases/m-hle-r106-13u-1a-8u-1a-9u-1a-m-hle-r106-real|"Mühle R106" (13u/1a + 8u/1a + 9u/1a "Mühle R106") = REAL]]
- [[aliases/maggard-v3-maggards-v3-13u-3a|"Maggard V3" ("Maggards v3" 13u/3a)]]
- [[aliases/maggard-mr1-11u-2a-real-handle|"Maggard MR1" (11u/2a) = REAL handle]]
- [[aliases/parker-29l-8u-2a-real|"Parker 29L" (8u/2a) = REAL]]
- [[aliases/parker-91r-7u-2a-real|"Parker 91R" (7u/2a) = REAL]]
- [[aliases/weber-arc-13u-3a-real|"Weber ARC" (13u/3a) = REAL]]
- [[aliases/ej-de86-7u-1a-real|"EJ de86" (7u/1a) = REAL]]
- [[aliases/weishi-13u-8a-blade-razor-fields-real-brand|"Weishi" (13u/8a, blade/razor fields) = REAL brand]]
- [[aliases/merkur-15-c-7u-1a-real|"Merkur 15 c" (7u/1a) = REAL]]
- [[aliases/carbon-7u-4a-razor-field-carbon-shaving-co-razors|"Carbon" (7u/4a, razor field) = Carbon Shaving Co. razors]]
- [[aliases/yves-saint-laurent-y-10u-3a-real|"Yves Saint Laurent - Y" (10u/3a) = REAL]]
- [[aliases/gillette-mach3-8u-2a-real-cartridge|"Gillette Mach3" (8u/2a) = REAL cartridge]]
- [[aliases/shavent-11u-1a-razor-field|"Shavent." (11u/1a, razor field)]]
- [[aliases/ikon-11u-1a-razor-field-real-brand|"iKon" (11u/1a, razor field) = REAL brand]]
- [[aliases/zaza|"ZaZa"]]
- [[aliases/racer-racer-11u-2a-7u-1a-blade-field-real|"Racer"/"RACER" (11u/2a + 7u/1a, blade field) = REAL]]
- [[aliases/lada-7u-3a-blade-field-real|"lada" (7u/3a, blade field) = REAL]]
- [[aliases/solimo-6u-1a-blade-field-real|"Solimo" (6u/1a, blade field) = REAL]]
- [[aliases/green-mug-green-mug-13u-1a-10u-1a-bowl-field|"Green Mug"/"Green Mug -" (13u/1a + 10u/1a, bowl field)]]
- [[aliases/barrister-and-mann-ferox-10u-4a-6u-2a|"Barrister and Mann Ferox" (10u/4a + 6u/2a)]]
- [[aliases/star-13u-2a-blade-razor|"Star" (13u/2a, blade/razor)]]
- [[aliases/capri-10u-3a-aftershave|"Capri" (10u/3a, aftershave)]]
- [[aliases/hags-darkside-9u-1a-soap|"HAGS - Darkside" (9u/1a, soap)]]
- [[aliases/tallow-steel-1-up-9u-1a-soap|"Tallow + Steel – 1 Up" (9u/1a, soap)]]
- [[aliases/stirling-emp-9u-3a-fragrance|"Stirling - EMP" (9u/3a, fragrance)]]
- [[aliases/stirling-rose-10u-3a|"Stirling Rose" (10u/3a)]]
- [[aliases/stirling-soap-company-tsuka-10u-2a-fragrance|"Stirling Soap Company - Tsuka" (10u/2a, fragrance)]]
- [[aliases/bufflehead-a1a-10u-5a-soap|"Bufflehead A1A" (10u/5a, soap)]]
- [[aliases/eleven-5-8u-1a-soap|"Eleven - 5" (8u/1a, soap)]]
- [[aliases/cl-us-12u-1a-aftershave|"CL US" (12u/1a, aftershave)]]
- [[aliases/razorock-smile-8u-1a-razor|"RazoRock Smile" (8u/1a, razor)]]
- [[aliases/cb-v-7u-1a-aftershave-fragrance|"CB V" (7u/1a, aftershave/fragrance)]]
- [[aliases/att-g1-7u-1a|"ATT G1" (7u/1a)]]
- [[aliases/above-the-tie-atlas-s2-7u-2a|"Above The Tie Atlas S2" (7u/2a)]]
- [[aliases/through-the-fire-fine-craft-m-10u-1a|"Through the Fire Fine Craft - M" (10u/1a)]]
- [[aliases/shick-super-stainless-9u-1a-blade|"Shick super stainless" (9u/1a, blade)]]
- [[aliases/chicago-grooming-fomo-8u-1a-soap|"Chicago Grooming - Fomo" (8u/1a, soap)]]
- [[aliases/strike-gold-shave-tds-8u-1a|"Strike Gold Shave – TDS" (8u/1a)]]
- [[aliases/gillette-yellows-9u-1a-7-oclock-sharpedge-color-nickname-single-author|"Gillette yellows" (9u/1a) → 7 O'Clock SharpEdge (color nickname; single author]]
- [[aliases/gem-micro-magic-open-comb-1st-gen-13u-1a|"GEM Micro-Magic Open Comb (1st gen)" (13u/1a)]]
- [[aliases/stirling-rose-real-discontinued-scent|"Stirling Rose" = REAL discontinued scent]]
- [[aliases/emp-stirling-emp-its-own-scent|"EMP" / "Stirling - EMP" = its OWN scent]]
- [[aliases/stirling-tsuka-maker-attested-hanae-mori-dupe|"Stirling - Tsuka" = maker-attested Hanae Mori dupe]]
- [[aliases/zaza-10u-2a-blade-real-zaza-stainless-steel-de-blades|"ZaZa" (10u/2a, blade) = REAL — Zaza Stainless Steel DE blades]]
- [[aliases/razorock-smile-8u-1a-actually-22-rows-2-authors-2026-real|"RazoRock Smile" (8u/1a → actually 22 rows, 2 authors, 2026) = REAL]]
- [[aliases/hags-hags-artisan-shaving-products-brand-established|HAGS = HAGS Artisan Shaving Products — brand ESTABLISHED]]
- [[aliases/tallow-steel-1-up-real-1up-t-and-s-limited-edition|"Tallow + Steel – 1 Up" = REAL — "1UP", T&S Limited Edition]]
- [[aliases/cl-us-12u-2a-aftershave-chatillon-lux-unconditional-surrender-aftershave|"CL US" (12u/2a, aftershave) = Chatillon Lux "Unconditional Surrender" aftershave]]
- [[aliases/cb-v-7u-2a-aftershave-fragrance-caties-bubbles-v|"CB V" (7u/2a, aftershave/fragrance) = Catie's Bubbles "V"]]
- [[aliases/att-g1-7u-1a-razor-real|"ATT G1" (7u/1a, razor) = REAL]]
- [[aliases/att-atlas-s2-7u-2a-razor-real|"ATT Atlas S2" (7u/2a, razor) = REAL]]
- [[aliases/blackland-era-warning-2026-11-03|BLACKLAND-ERA WARNING (2026-11-03)]]
- [[aliases/eleven-5-8u-1a-soap-eleven-5-year-anniversary-edition|"Eleven - 5" (8u/1a, soap) = Eleven "5 Year Anniversary Edition"]]
- [[aliases/shick-super-stainless-9u-1a-blade-vintage-schick-super-stainless-de-blade-not|"Shick super stainless" (9u/1a, blade) = vintage SCHICK Super Stainless DE blade (NOT Shark)]]
- [[aliases/chicago-grooming-fomo-8u-1a-oleo-fomo-under-the-renamed-brand|"Chicago Grooming - Fomo" (8u/1a) = Oleo "FOMO" under the renamed brand]]
- [[aliases/capri-10u-3a-aftershave-folsom-and-co-capri|"Capri" (10u/3a, aftershave) = Folsom & Co. "Capri"]]
- [[aliases/star-de-razor-vintage-mid-century-star-de-not-the-kampfe-wedge-blade|"Star" DE razor = vintage mid-century "Star" DE (NOT the Kampfe wedge-blade)]]
- [[aliases/merkur-42c-closed-comb-scalloped-safety-bar-41c-open-comb|Merkur 42C = CLOSED COMB (scalloped safety bar); 41C = open comb (aliases)]]
- [[aliases/strike-gold-shave-tds-8u-1a-actually-40-rows-1-author|"Strike Gold Shave – TDS" (8u/1a→ actually 40 rows, 1 author)]]
- [[aliases/bufflehead-a1a-10u-5a-soap-2|"Bufflehead A1A" (10u/5a, soap) (aliases)]]
- [[aliases/through-the-fire-fine-craft-m-10u-1a-soap|"Through the Fire Fine Craft - M" (10u/1a, soap)]]
- [[aliases/grooming-dept-otium-note-pyramid|"Grooming Dept Otium" note pyramid]]
- [[aliases/m-hle-r106-r108-head-attributions|Mühle R106/R108 head attributions]]
- [[aliases/caties-bubbles-porch-drinks-soap-caties-bubbles-carnavis-and-richardson-collab|Catie's Bubbles "Porch Drinks" soap = Catie's Bubbles × Carnavis & Richardson collab; Chatillon Lux "Les]]
- [[aliases/tuscany-the-headline-audit-gap|TUSCANY = the headline audit gap]]
- [[aliases/royal-verified-entries-owed|ROYAL — verified entries owed]]
- [[aliases/red-eye-verified-entries-owed|RED EYE — verified entries owed]]
- [[aliases/agar-fragrance-entry-owed|AGAR fragrance — entry owed]]
- [[aliases/stirling-clubman-aftershave-entry-owed-missing|STIRLING CLUBMAN aftershave — entry OWED (missing)]]
- [[aliases/grapefruit-with-menthol-verified-promotion-owed|GRAPEFRUIT WITH MENTHOL — verified promotion owed]]
- [[aliases/bonaparte-verified-promotion-owed|BONAPARTE — verified promotion owed]]
- [[aliases/plumeria-verified-promotion-owed|PLUMERIA — verified promotion owed]]
- [[aliases/sunflower-fields-aftershave-note-only|SUNFLOWER FIELDS aftershave — note only]]
- [[aliases/anise-0-dataset-strings|Anise: 0 dataset strings]]
- [[aliases/banana-3-hits-3-authors-soap-field-2022-2023|Banana: 3 hits / 3 authors, soap field, 2022–2023]]
- [[aliases/ember-retired-as-a-stirling-scent|"Ember" RETIRED as a Stirling scent]]
- [[aliases/emp-loop-closed|EMP loop closed]]
- [[aliases/dunshire-is-mid-discontinuation|"Dunshire" is mid-discontinuation]]
- [[aliases/stirling-spice-maker-old-spice-homage|Stirling Spice (maker: Old Spice homage)]]
- [[aliases/the-scent-descriptions-page-is-the-makers-canonical-registry-keeps-discontinued|The scent-descriptions page is the maker's canonical registry (keeps discontinued scents listed). Recheck quarterly]]
- [[aliases/tffc-neroli-soleil|TFFC "Neroli Soleil"]]
- [[aliases/tffc-woody-wagon|TFFC "Woody Wagon"]]
- [[aliases/summer-break-soaps-hay-dirt-cedar|Summer Break Soaps "Hay/Dirt/Cedar"]]
- [[aliases/bufflehead-heirloom|Bufflehead "Heirloom"]]
- [[aliases/maker-pinned-ogallala-bay-rum-not-summer-break-soaps|Maker pinned: Ogallala Bay Rum, not Summer Break Soaps]]
- [[aliases/product|Product]]
- [[aliases/ogallala-brand-established|Ogallala brand established]]
- [[aliases/bonus-ballenclaugh-corroboration|Bonus — Ballenclaugh corroboration]]
- [[aliases/bonus-cannonball-launch-pinned|Bonus — Cannonball launch pinned]]
- [[aliases/merge-unverified-soap-ogallala-bay-rum-2018-nebraska-wet-shaving-club-exclusive|MERGE unverified/soap/ogallala-bay-rum-2018-nebraska-wet-shaving-club-exclusive +]]
- [[aliases/never-fold-nwsc-exclusive-strings-into-summer-break-soaps-rocketk455-was-the|NEVER fold NWSC-exclusive strings into Summer Break Soaps (rocketk455 was the member, not the maker) or into retail]]
- [[aliases/merge-brand-groups-ogallala-bay-rum-ogallala|Merge brand groups ogallala-bay-rum + ogallala]]
- [[aliases/fanzine-saponifications|Fanzine Saponifications]]
- [[aliases/cap-rw-a-genuine-kai-product-code-not-an-author-tag|(CAP-RW) = a GENUINE Kai product code, not an author tag]]
- [[aliases/sapphoo-red-chinese-replica-blade-never-fold-to-kai|Sapphoo Red = Chinese replica blade, never fold to Kai]]
- [[aliases/action-merge-the-lemonwald-kinghood-duplicate|ACTION — merge the Lemonwald/Kinghood duplicate]]
- [[aliases/action-strip-sample-repack-from-four-soap-entry-ids|ACTION — strip "-sample-repack" from four soap entry IDs]]
- [[aliases/rip-discontinued-tag-not-ischiapp-only|"(RIP)" = discontinued tag (NOT ischiapp-only)]]
- [[aliases/shade-schade-resolved-was-glossary-lead|SHaDE/SCHaDE RESOLVED (was glossary lead)]]
- [[aliases/baybarry-anecdotal-provenance-chain-confirmed|Baybarry anecdotal provenance chain confirmed]]
- [[aliases/benton-park-american-perfumer-never-maher-olfactive|"Benton Park" = AMERICAN PERFUMER, never Maher Olfactive]]
- [[aliases/tempo-rubato-discontinued-mo-standard|"Tempo Rubato" = discontinued MO standard]]
- [[aliases/barrel-aged-treachery-le-confirmed|"Barrel Aged Treachery" LE confirmed]]
- [[aliases/the-shave-repository-the-tales-of-the-forgotten|"The Shave Repository - The Tales of the Forgotten"]]
- [[aliases/grave-robber-soap-co-cleansing-fire|"Grave Robber Soap Co. - Cleansing Fire"]]
- [[aliases/central-texas-soaps-cowboy-spice-pasteurs-exclusive-pasteur-pharmacy|"Central Texas Soaps Cowboy Spice (Pasteur's Exclusive)" / "(Pasteur Pharmacy Collaboration)"]]
- [[aliases/lqv-chatillon-lux-la-quatri-me-ville|LQV → Chatillon Lux La Quatrième Ville]]
- [[aliases/moti-declaration-grooming-massacre-of-the-innocents|MOTI → Declaration Grooming Massacre of the Innocents]]
- [[aliases/mmbt-gem-micromatic-bullet-tip-flying-wing|MMBT → GEM Micromatic Bullet Tip (= Flying Wing)]]
- [[aliases/gls-gratiot-league-square|GLS = Gratiot League Square]]
- [[aliases/sbsw-storybook-soapworks|SBSW = Storybook Soapworks]]
- [[aliases/hc-and-c-hendrix-classics-and-co|HC&C = Hendrix Classics & Co]]
- [[aliases/mlsw-mickey-lee-soapworks|MLSW = Mickey Lee Soapworks]]
- [[aliases/bam-bm-barrister-and-mann|BaM / BM = Barrister and Mann]]
- [[aliases/br-barristers-reserve|BR = Barrister's Reserve]]
- [[aliases/gtb-chiseled-face-ghost-town-barber|GTB = Chiseled Face Ghost Town Barber]]
- [[aliases/gc0-84p-razorock-game-changer-0-84-plate|GC0.84P = RazoRock Game Changer 0.84 plate]]
- [[aliases/v2oc-maggard-v2-open-comb-head|V2OC = Maggard V2 open-comb head]]
- [[aliases/clux-chatillon-lux|CLux = Chatillon Lux]]
- [[aliases/asft-lucky-tiger-after-shave-face-tonic|ASFT = Lucky Tiger After Shave Face Tonic]]
- [[aliases/lpp-la-petite-prairie|LPP = La Petite Prairie]]
- [[aliases/cda-colonia-di-agrumi|CdA = Colonia di Agrumi]]
- [[aliases/sw-southern-witchcrafts|SW = Southern Witchcrafts]]
- [[aliases/yrp-ypr-yuzu-rose-patchouli|YRP / YPR = Yuzu Rose Patchouli]]
- [[aliases/rhino-zoologist-rhinoceros|Rhino → Zoologist Rhinoceros]]
- [[aliases/blackbeard-wsp-wet-shaving-products-blackbeard|Blackbeard → WSP (Wet Shaving Products) Blackbeard]]
- [[aliases/kool-kool-shave-cream|Kool → Kool Shave Cream]]
- [[aliases/herod-parfums-de-marly-herod|Herod → Parfums de Marly Herod]]
- [[aliases/treat-treet|Treat → Treet]]
- [[aliases/waking-dreams-waking-dream|Waking Dreams → Waking Dream]]
- [[aliases/reminisence-patchouli-reminiscence-patchouli|Reminisence Patchouli → Reminiscence Patchouli]]
- [[aliases/encre-noir-encre-noire|Encre Noir → Encre Noire]]
- [[aliases/sbs-roty-2022-2023-2024|SBS ROTY 2022 / 2023 / 2024]]
- [[aliases/caties-bubbles-maggard-meetup-2023-vs-2024|Catie's Bubbles Maggard Meetup 2023 vs 2024]]
- [[aliases/caties-bubbles-dftr-done-for-the-retirement-resolved-2026-11-05|Catie's Bubbles "DFTR" = "Done For The Retirement" (RESOLVED 2026-11-05)]]
- [[aliases/djt-vs-tds-are-companion-scents-never-fold-djt-tds|DJT vs TDS are companion scents, never fold DJT→TDS]]
- [[aliases/shavent|Shavent (aliases)]]
- [[aliases/gem-1924|GEM 1924]]
- [[aliases/att-se1|ATT SE1]]
- [[aliases/maggard-v3a-v3-mr1-mr6-mr18-mv3a|Maggard V3A / V3 / MR1 / MR6 / MR18 / Mv3a]]
- [[aliases/ikon-razors|iKon razors]]
- [[aliases/razorock-de1-baili-176|RazoRock DE1 = Baili 176]]
- [[aliases/att-h1-g1-atlas-s2|ATT H1 / G1 / Atlas S2]]
- [[aliases/b-and-m-ferox-royal-soa-lpc-c2-pp8|B&M Ferox / Royal / SoA / LPC / C2 / PP8]]
- [[aliases/tffc-m|TFFC "M"]]
- [[aliases/hags-darkside|HAGS Darkside]]
- [[aliases/t-and-s-1up|T&S 1UP]]
- [[aliases/razorock-smile|RazoRock Smile]]
- [[aliases/zaza-blades|ZaZa blades]]
- [[aliases/folsom-capri|Folsom Capri]]
- [[aliases/eleven-5|Eleven "5"]]
- [[aliases/dr-jons-1803-hex|Dr. Jon's 1803 / Hex]]
- [[aliases/cb-v-x|CB V / X]]
- [[aliases/cl-us|CL US]]
- [[aliases/pannacrema-nu-via-nera|PannaCrema Nuàvia Nera]]
- [[aliases/a-and-e-uno|A&E Uno]]
- [[aliases/bufflehead-a1a|Bufflehead A1A]]
- [[aliases/segal|Segal (aliases)]]
- [[aliases/solimo-amazon-kit-baili-db279-identification-conditional-corrected-2026-11-08|Solimo = Amazon kit, Baili DB279 identification CONDITIONAL (corrected 2026-11-08)]]
- [[aliases/carbon-razor-field-carbon-shaving-co|"Carbon" razor field = Carbon Shaving Co]]
- [[aliases/guard-catalog-caron-paris-carbon-shaving-co|GUARD [catalog]: Caron (Paris) ≠ Carbon Shaving Co]]
- [[aliases/carbon-le-variant-folding-catalog|Carbon LE/variant folding [catalog]]]
- [[aliases/canoe-dana-canoe|"Canoe" = Dana Canoe]]
- [[aliases/lv-orage-louis-vuitton-orage|"LV Orage" = Louis Vuitton Orage]]
- [[aliases/brut-faberg-brut|"Brut" = Fabergé Brut]]
- [[aliases/a-and-e-tobacco-road-soap-vs-splash-vs-edp-three-formats-route-carefully|A&E Tobacco Road soap vs splash vs EDP (three formats, route carefully)]]
- [[aliases/cb-v-edp-cb-miracle-edp|CB "V" EdP; CB "Miracle" EdP]]
- [[aliases/wk-washingtons-blend-soap|WK Washington's Blend soap]]
- [[aliases/cl-santal-auster|CL Santal Auster]]
- [[aliases/shannons-indigo-oud-soap|Shannon's Indigo Oud soap]]
- [[aliases/cf-orange-creamsicle-aftershave|CF Orange Creamsicle aftershave]]
- [[aliases/b-and-m-beaudelaire-aftershave|B&M Beaudelaire aftershave]]
- [[aliases/hom-tobacconist-and-dammusi-balms|HoM Tobacconist & Dammusi balms]]
- [[aliases/m-and-m-garda-siochana-soap|M&M Garda Siochana soap]]
- [[aliases/zingari-the-essentials-balm|Zingari "The Essentials" balm]]
- [[aliases/strop-shoppe-baker-street-vs-special-edition|Strop Shoppe Baker Street vs Special Edition]]
- [[aliases/b-and-m-limon-fragrance-environmental-gap380|B&M "Limon" fragrance (Environmental-Gap380)]]
- [[aliases/ethos-success|Ethos Success]]
- [[aliases/stirling-slant-matuhg-mpontiff|"Stirling Slant" (Matuhg, mpontiff]]
- [[aliases/magnet-razor-iamsms-5-introductionmajor655|"Magnet Razor" (iamsms ×5, IntroductionMajor655)]]
- [[aliases/tsm-salve-iamsms-tsm-the-shave-market|"TSM Salve" (iamsms; TSM = The Shave Market]]
- [[aliases/ooo-fahrenheit915-lucky-tiger-ooo|"OoO" (Fahrenheit915 "Lucky Tiger, OoO")]]
- [[aliases/rex-1955|"Rex 1955"]]
- [[aliases/wolfman-wr7|Wolfman WR7]]
- [[aliases/wcs-84|WCS 84]]
- [[aliases/pfte-115u-13a|"PFTE" (115u/13a)]]
- [[aliases/stirling-mita-133u-32a|"Stirling MITA" (133u/32a)]]
- [[aliases/tms-fougere|"TMS Fougere"]]
- [[aliases/tsm-foug-re-chatillon-lux-scent-named-for-the-shave-market-facebook-group|"TSM Fougère" = Chatillon Lux scent NAMED FOR The Shave Market (Facebook group)]]
- [[aliases/caties-bubbles-le-march-du-rasage-the-parallel-tsm-exclusive|Catie's Bubbles "Le Marché du Rasage" = the parallel TSM exclusive]]
- [[aliases/guard-tsm-the-shave-mercantile|GUARD: TSM ≠ The Shave Mercantile]]
- [[aliases/tms-fougere-2|"TMS Fougere" (aliases)]]
- [[aliases/method-note|Method note (aliases)]]
- [[aliases/ag-1889-aim-guerlain-1889-named-for-pattern-established|"AG 1889" = "Aimé Guerlain 1889" — named-for pattern, established]]
- [[aliases/typo-pairs-established|Typo pairs, established]]
- [[aliases/ag-1889-aftershave-skin-food-r-wetshaving-exclusive|"AG 1889 Aftershave Skin food (r/wetshaving exclusive)"]]
- [[aliases/method-note-2|Method note (aliases 2)]]
- [[aliases/magnet-razor-everyday-shaving-stinger|"Magnet Razor" → Everyday Shaving "Stinger"]]
- [[aliases/stinger-ambiguity-guard|"Stinger" ambiguity guard]]
- [[aliases/bare-everyday-razor-ambiguity|Bare "Everyday Razor" ambiguity]]
- [[aliases/stirling-slant|"Stirling Slant"]]
- [[aliases/ooo-oil-of-olay-complete|"OoO" → Oil of Olay Complete]]
- [[aliases/maker-side-title-browser-wayback-read-2026-11-05|Maker-side title (browser Wayback read 2026-11-05)]]
- [[aliases/correction-roller-bar-is-not-a-stinger-variant|CORRECTION — "roller bar" is NOT a Stinger variant]]
- [[aliases/price-timeline-established|Price timeline (established)]]
- [[aliases/twilley-role-refined|Twilley role, refined]]
- [[aliases/magnet-razor-guard-extended|"Magnet Razor" guard, extended]]
- [[aliases/method-note-3|Method note (aliases 3)]]
- [[aliases/glhf-workshop-scent-cluster-fragrance-format-maker-u-pridetwo|GLHF Workshop scent cluster (fragrance format; maker u/pridetwo]]
- [[aliases/aion-trap-gd-scent-vs-aion-skincare-brand|"Aion" TRAP — GD scent vs Aion Skincare brand]]
- [[aliases/b-and-m-cologne-russe|B&M "Cologne Russe"]]
- [[aliases/dr-jons-sakura-musk|Dr. Jon's "Sakura Musk"]]
- [[aliases/method-note-4|Method note (aliases 4)]]
- [[aliases/one-product-canonical-maker-name-succ-s-french-for-success-success-and-succes|ONE product: canonical maker name "Succès" (French for "success"). "Success" and "Succes" are poster spellings of the]]
- [[aliases/maker-side-confirmation-live-store-ethosgroomingessentials-com-products-json|Maker-side confirmation (live store, ethosgroomingessentials.com/products.json, complete ≤250-product read, page 2]]
- [[aliases/fold-rules|Fold rules]]
- [[aliases/f-base-is-a-real-maker-base-name-not-a-product-split|"F Base" is a real maker base name, not a product split]]
- [[aliases/maker-side-typo-noted-not-corrected|Maker-side typo, noted not corrected]]
- [[aliases/method-note-5|Method note (aliases 5)]]
- [[aliases/verdict-the-buyout-is-true-in-substance-wrong-as-framed|VERDICT: the buyout is TRUE IN SUBSTANCE, WRONG AS FRAMED]]
- [[aliases/correction-modern-minora-stainless-is-made-in-russia-ppi-not-egypt|CORRECTION: modern Minora Stainless is made in RUSSIA (PPI), NOT Egypt]]
- [[aliases/razor-fold-rules|Razor fold rules]]
- [[aliases/author-scoped-tags-never-expand-community-wide|Author-scoped tags, never expand community-wide]]
- [[aliases/method-note-6|Method note (aliases 6)]]
- [[aliases/soap-commander-gratitude|Soap Commander "Gratitude"]]
- [[aliases/mls-rubys-garden-dataset-attested-no-web-identity-not-rubys-green|MLS "Ruby's Garden" — dataset-attested, NO web identity; NOT Ruby's Green]]
- [[aliases/correction-2026-11-11-user-ruling-the-never-fold-line-above-is-retired|CORRECTION 2026-11-11 (user ruling — the "never fold" line above is RETIRED)]]
- [[aliases/joserra-noir-noir|Joserra "Noir Noir"]]
- [[aliases/abbate-y-la-mantia-vegano|Abbate y la Mantia "Vegano"]]
- [[aliases/reserve-beta-soapmakers-of-awesometown|"Reserve Beta" → Soapmakers of Awesometown]]
- [[aliases/rex-1955-2|"Rex 1955" (aliases)]]
- [[aliases/wcs-handle-codes|WCS handle codes]]
- [[aliases/method-note-item-15|Method note (item 15)]]
- [[aliases/accuforge-brand-retention-resolved-the-brand-survives-alongside-gem-pdg|AccuForge brand retention — RESOLVED: the brand SURVIVES alongside GEM PDG]]
- [[aliases/accutec-pro-premium-author-scoped-shorthand-not-a-product|"AccuTec Pro Premium" — author-scoped shorthand, NOT a product]]
- [[aliases/cc-lab-blue-dissenter-re-examined-catalog-guidance-unchanged-do-not-split|CC≠Lab Blue dissenter — re-examined; catalog guidance UNCHANGED (do not split)]]
- [[aliases/battle-brothers-watch-check-2026-11-05|Battle Brothers watch check 2026-11-05]]
- [[aliases/narrow-leads-spun-off|Narrow leads spun off]]
- [[aliases/bigfoot-shaves-kit-razor-baili-bd179-br179|Bigfoot Shaves kit razor = Baili BD179/BR179]]
- [[aliases/bigfoot-shaves-blades-maker-still-unpinned-do-not-fold-into-baili-bp007|Bigfoot Shaves blades — maker STILL UNPINNED; do NOT fold into Baili BP007]]
- [[aliases/dataset-re-verified-2026-11-05-full-corpus-field-level|Dataset re-verified 2026-11-05 (full corpus, field-level)]]
- [[aliases/new-leads-2|New leads (aliases 2)]]
- [[aliases/method-note-7|Method note (aliases 7)]]
- [[aliases/asylum-tallow-soaps-wsp-formula-t-established-by-maker-copy-fingerprint|Asylum tallow soaps = WSP Formula T — ESTABLISHED by maker-copy fingerprint]]
- [[aliases/tallow-line-map-5-scents-soap-125g-splash-100ml|Tallow-line map (5 scents × soap 125g + splash 100ml)]]
- [[aliases/correction-old-virginia-2017-only-was-wrong|CORRECTION: "Old Virginia (2017 only)" was wrong]]
- [[aliases/f-and-m-dataset-scope-corrected|F&M dataset scope corrected]]
- [[aliases/nicepack-s-l-corporate-identity-resolved-maker-side-primary|NicePack, S.L. — corporate identity RESOLVED (maker-side primary)]]
- [[aliases/narrow-leads|Narrow leads (aliases)]]
- [[aliases/method-note-8|Method note (aliases 8)]]
- [[aliases/dr-jons-sunday-funday-extravaganza-is-a-series-tag-strip-it-when-matching|Dr. Jon's "Sunday Funday Extravaganza" is a SERIES tag — strip it when matching]]
- [[aliases/sakura-musk-is-the-sole-attested-wcs-developed-dr-jons-scent|Sakura Musk is the SOLE attested WCS-developed Dr. Jon's scent]]
- [[aliases/west-coast-shaving-has-delisted-dr-jons-entirely-live-check-2026-11-07|West Coast Shaving has delisted Dr. Jon's entirely (live check 2026-11-07)]]
- [[aliases/razwar-dr-jons-scent-for-razwar-attested|"RazWar" — Dr. Jon's scent for razwar, attested]]
- [[aliases/typo-pair|Typo pair]]
- [[aliases/narrow-leads-2|Narrow leads (aliases 2)]]
- [[aliases/method-note-9|Method note (aliases 9)]]
- [[aliases/dg-milksteak-dirtyver-contemplation-established-carryovers-dataset-level|DG Milksteak Dirtyver + Contemplation — ESTABLISHED carryovers (dataset level)]]
- [[aliases/dg-slug-rule-never-read-a-dg-products-base-from-its-shopify-slug|DG slug rule — never read a DG product's base from its Shopify slug]]
- [[aliases/narrow-leads-3|Narrow leads (aliases 3)]]
- [[aliases/method-note-10|Method note (aliases 10)]]
- [[aliases/hom-cirrus-a-one-off-charity-commission-not-a-retail-scent-established|HoM "Cirrus" — a one-off charity commission, NOT a retail scent (established)]]
- [[aliases/hom-indigo-aftershave-exists-established-heavily-used|HoM "Indigo" aftershave EXISTS (established, heavily used)]]
- [[aliases/indigo-is-in-wind-down-at-the-maker-live-store-2026-11-07|Indigo is in wind-down at the maker (live store, 2026-11-07)]]
- [[aliases/ag-1889-delist-date-cdx-retry-one-capture-only-bracket-unchanged|AG 1889 delist-date CDX retry — one capture only, bracket unchanged]]
- [[aliases/narrow-leads-4|Narrow leads (aliases 4)]]
- [[aliases/method-note-11|Method note (aliases 11)]]
- [[aliases/duke-cannon-seneca-real-proper-cologne-launch-scent-established|Duke Cannon "Seneca" — REAL Proper Cologne launch scent (established)]]
- [[aliases/duke-cannon-fulton-the-launch-name-of-grant-rename-established|Duke Cannon "Fulton" = the launch name of Grant — RENAME, established]]
- [[aliases/duke-cannon-randolph|Duke Cannon "Randolph"]]
- [[aliases/oud-mukhallat-catalog-misbrand-corrected|"Oud Mukhallat" catalog misbrand CORRECTED]]
- [[aliases/method-note-12|Method note (aliases 12)]]
- [[aliases/classic-country-barber-classic-country-barbershop|"Classic Country Barber" → "Classic Country Barbershop"]]
- [[aliases/mochachino-is-an-intentional-misspelling-maker-attested|"Mochachino" is an INTENTIONAL misspelling (maker-attested)]]
- [[aliases/tsm-house-line-seven-soaps-one-vegan-base-music-city-suds-made|TSM house line — seven soaps, one vegan base, Music City Suds-made]]
- [[aliases/music-city-suds-has-its-own-shaving-line|Music City Suds has its OWN shaving line]]
- [[aliases/the-simple-life-tsms-house-line-name-lead-grade-membership|"The Simple Life" = TSM's house LINE name (lead-grade membership)]]
- [[aliases/no-tsm-exclusives-for-other-artisans-established-by-complete-store-read|No TSM exclusives for other artisans (established by complete-store read)]]
- [[aliases/narrow-leads-5|Narrow leads (aliases 5)]]
- [[aliases/method-note-13|Method note (aliases 13)]]
- [[aliases/coast-fragrance-and-shave-soaps-resolved-as-a-real-micro-brand-catalog|Coast Fragrance and Shave Soaps — RESOLVED as a real micro-brand [catalog]]]
- [[aliases/terra-and-tallow|Terra & Tallow]]
- [[aliases/method-note-14|Method note (aliases 14)]]
- [[aliases/correction|CORRECTION (aliases)]]
- [[aliases/sly-sloth-soaps-resolved-workshop-candidate-only-never-a-product|"Sly Sloth Soaps" — RESOLVED: workshop candidate only, never a product]]
- [[aliases/etsy-listing-names-as-evidence|Etsy listing names as evidence]]
- [[aliases/cdx-correction|CDX correction]]
- [[aliases/method-note-15|Method note (aliases 15)]]
- [[aliases/qcv-quatre-cent-vingt-resolved|"QCV" = Quatre Cent Vingt (RESOLVED)]]
- [[aliases/abbreviation-fold-rules-dataset-census-6-993-cb-rows|Abbreviation fold rules (dataset census, 6,993 CB rows)]]
- [[aliases/tonsorium-fougere-tonsorium-author-scoped-descriptor|"Tonsorium Fougere" = Tonsorium (author-scoped descriptor)]]
- [[aliases/guy-noir-cb-lead-do-not-fold-anywhere|"Guy Noir" (CB) — LEAD, do not fold anywhere]]
- [[aliases/wcs-chypre-oriental-cologne-cb-made-luxury-cream-established|WCS Chypre/Oriental/Cologne = CB-made Luxury Cream (established)]]
- [[aliases/promotion-gaps-no-verified-entry-in-any-format|Promotion gaps (no verified entry in any format)]]
- [[aliases/image-only-maker-names-cdx-batch-1-zero-dataset-strings|Image-only maker names (CDX batch 1, zero dataset strings)]]
- [[aliases/irish-cream-as-a-cb-name-poster-paraphrase-only|"Irish Cream" as a CB name = poster paraphrase only]]
- [[aliases/method-note-16|Method note (aliases 16)]]
- [[aliases/narrow-leads-6|Narrow leads (aliases 6)]]
- [[aliases/dfs-2017-l-and-l-groomings-damn-fine-shave-forum-limited-edition-established|"DFS 2017" = L&L Grooming's Damn Fine Shave forum limited edition (established)]]
- [[aliases/guard-dfs-2017-is-two-products-one-per-maker|GUARD — "DFS 2017" is TWO products, one per maker]]
- [[aliases/vegan-on-a-post-july-2016-l-and-l-dg-soap-string-pre-bison-puck-never-a|"Vegan" on a post-July-2016 L&L/DG soap string = pre-bison puck, never a parallel line]]
- [[aliases/cl-parfums-wind-down-recheck-2026-11-08-01-11-cst-no-change|CL Parfums wind-down recheck 2026-11-08 01:11 CST — NO CHANGE]]
- [[aliases/narrow-leads-7|Narrow leads (aliases 7)]]
- [[aliases/method-note-17|Method note (aliases 17)]]
- [[aliases/men-barbiere-brush-omega-made|Men-Ü Barbiere brush = Omega-made]]
- [[aliases/proraso-travel-boar-omega-50068-bambino-third-measurement|Proraso travel boar = Omega 50068 Bambino — third measurement]]
- [[aliases/imperial-barber-products-brand-pinned-see-lineages-md|Imperial Barber Products — brand pinned (see lineages.md)]]
- [[aliases/pereira-boar-semogue-rechecked-still-a-lead|Pereira boar = Semogue — rechecked, still a LEAD]]
- [[aliases/narrow-leads-8|Narrow leads (aliases 8)]]
- [[aliases/method-note-18|Method note (aliases 18)]]
- [[aliases/the-club-black-is-two-products-never-fold-across-them|"The Club Black" is TWO products — never fold across them]]
- [[aliases/brand-of-record-rule-for-the-line|Brand-of-record rule for the line]]
- [[aliases/the-club-scent-program-vip-exclusives-a-and-e-made|The Club scent program (VIP exclusives, A&E-made)]]
- [[aliases/premise-corrections|Premise corrections]]
- [[aliases/narrow-leads-9|Narrow leads (aliases 9)]]
- [[aliases/method-note-19|Method note (aliases 19)]]
- [[aliases/longer-handle-link-second-attested-still-single-author|Longer-handle link SECOND-ATTESTED, still single-author]]
- [[aliases/solimo-kit-db279-downgraded-to-conditional|Solimo-kit = DB279 DOWNGRADED to conditional]]
- [[aliases/dataset-re-census-full-corpus-240-951-rows-through-2026-11-06|Dataset re-census (full corpus, 240,951 rows through 2026-11-06)]]
- [[aliases/retail-route-exhausted-this-run|Retail route exhausted this run]]
- [[aliases/narrow-leads-10|Narrow leads (aliases 10)]]
- [[aliases/method-note-20|Method note (aliases 20)]]
- [[aliases/tek-is-canonical-maker-spelling|Tek is canonical (maker spelling)]]
- [[aliases/tech-without-b1-tek-as-a-loose-alias|"Tech" without B1 → Tek as a LOOSE alias]]
- [[aliases/b1-tech-the-b1-family-never-the-tek-entry|"B1 Tech" → the B1 family, NEVER the Tek entry]]
- [[aliases/sbs-guard|SBS guard]]
- [[aliases/el-jefe|El Jefe (aliases)]]
- [[aliases/narrow-leads-11|Narrow leads (aliases 11)]]
- [[aliases/the-coast-soap-scents-came-from-the-cologne-line-established|The Coast soap scents came from the cologne line (established)]]
- [[aliases/marrakech-oud-grasse-rose-cologne-only-zero-footprint|Marrakech (Oud) + Grasse (Rose) — cologne-only, zero footprint]]
- [[aliases/terra-soap-unscented-only-established|Terra soap = Unscented only (established)]]
- [[aliases/recipe-3|"Recipe #3"]]
- [[aliases/coast-tub-packaging|Coast tub packaging]]
- [[aliases/coast-soap-price-guard|Coast soap price guard]]
- [[aliases/method-note-21|Method note (aliases 21)]]
- [[aliases/indigo-splash-balm-delist-bracket-only-after-2025-11-05-before-2026-11-07|Indigo splash/balm delist — BRACKET only: after 2025-11-05, before 2026-11-07]]
- [[aliases/indigo-soap-the-may-2025-flicker|Indigo soap — the May-2025 flicker]]
- [[aliases/indigo-edp-discontinuation-bracket-2025-08-23-2026-08-27|Indigo EdP discontinuation — BRACKET: 2025-08-23 → 2026-08-27]]
- [[aliases/the-scents-only-live-sku-is-the-1-2oz-tusk-soap-sample|The scent's only live SKU is the 1/2oz Tusk soap sample]]
- [[aliases/method-note-22|Method note (aliases 22)]]
- [[aliases/program-list-corrected-30-scents-not-14|Program list CORRECTED — 30 scents, not 14]]
- [[aliases/fold-rules-club-a-and-e-migration-series|Fold rules — Club↔A&E migration series]]
- [[aliases/boo-one-scent-boo-is-punctuation|BOO = one scent; "BOO!!" is punctuation]]
- [[aliases/chalkys-charkys-midnight-special-one-authors-private-label|"Chalky's / Charky's Midnight Special" = one author's private label]]
- [[aliases/francisco-caties-bubbles-made-club-channel-dupe-paco-rabanne-pour-homme-1973|Francisco = Catie's Bubbles-made, Club-channel; dupe = Paco Rabanne Pour Homme (1973)]]
- [[aliases/charlatans-traipse-count-the-apostrophe-form|Charlatans Traipse — count the apostrophe form]]
- [[aliases/a-cold-day-in-hell-vs-a-cold-day-in-hell-2-two-products|A Cold Day In Hell vs A Cold Day...In Hell 2 — TWO products]]
- [[aliases/post-shave-serum-no-3-single-author-no-siblings|Post Shave Serum No 3 — single-author, no siblings]]
- [[aliases/collision-guards|Collision guards]]
- [[aliases/delisted-at-retail-set-live-nov-2026|Delisted-at-retail set (live Nov 2026)]]
- [[aliases/unverified-only-promotion-evidence-catalogmerged-json-oct-21-export|Unverified-only promotion evidence (catalogmerged.json, Oct 21 export)]]
- [[aliases/method-note-23|Method note (aliases 23)]]
- [[aliases/correction-the-recipe-is-aftershave-only-no-soap-entry-is-owed|CORRECTION — The Recipe is AFTERSHAVE-ONLY; no soap entry is owed]]
- [[aliases/pedro-fiasco-marzipan-a-scent-of-pedro-fiascos-legendary-soap|Pedro Fiasco "Marzipan" = a scent of Pedro Fiasco's Legendary soap]]
- [[aliases/method-note-24|Method note (aliases 24)]]
- [[aliases/maker-store-delist-brackets-aegrooming-com|Maker-store delist brackets (aegrooming.com)]]
- [[aliases/correction-amber-rose-began-at-the-club-2018-not-at-a-and-e-retail|CORRECTION — Amber Rose began at the Club (2018), not at A&E retail]]
- [[aliases/boca-negra-parfum-extrait-a-club-vip-fragrance-product-not-a-soap-splash-variant|Boca Negra Parfum Extrait = a Club VIP FRAGRANCE product, not a soap/splash variant]]
- [[aliases/gothic-quarter-barcelona-the-club-listing-name-a-and-e-retail-the-gothic-quarter|"Gothic Quarter Barcelona" = the Club-listing name; A&E retail = "The Gothic Quarter"]]
- [[aliases/method-note-25|Method note (aliases 25)]]
- [[aliases/hema-de-blades-rebranded-personna-resolved-established-era-split|HEMA DE blades = rebranded Personna — RESOLVED (established, era-split)]]
- [[aliases/everclear-blue-blades-a-separate-vintage-hema-house-brand-not-the-modern-blade|"Everclear Blue Blades" = a SEPARATE vintage HEMA house brand, not the modern blade]]
- [[aliases/correction-to-the-backlog|CORRECTION to the backlog]]
- [[aliases/hema-aftershave-balm|HEMA aftershave balm]]
- [[aliases/method-note-26|Method note (aliases 26)]]
- [[aliases/francisco-dupe-target-resolved-paco-rabanne-pour-homme-1973-jean-martel|Francisco dupe target RESOLVED — Paco Rabanne Pour Homme (1973, Jean Martel)]]
- [[aliases/collision-guard-francisco-is-a-three-way-namespace|Collision guard — "Francisco" is a three-way namespace]]
- [[aliases/method-note-27|Method note (aliases 27)]]
- [[aliases/gothic-quarter-a-and-e-side-wayback-verdict-zero-captured-maker-store-pages-ever|Gothic Quarter — A&E-side Wayback verdict: zero captured maker-store pages ever]]
- [[aliases/dirty-ginger-cream-slugs-both-real-parallel-listings|Dirty Ginger cream slugs — both real, parallel listings]]
- [[aliases/five-scent-late-capture-recheck-no-change|Five-scent late-capture recheck — no change]]
- [[aliases/method-note-28|Method note (aliases 28)]]
- [[aliases/singles-the-audits-zero-dataset-strings-yet-is-wrong|"Singles" — the audit's "zero dataset strings yet" is WRONG]]
- [[aliases/singles-line-maker-listing-evidence-on-file-club-store-live-2026-11-09|Singles line — maker-listing evidence on file (Club store, live 2026-11-09)]]
- [[aliases/method-note-29|Method note (aliases 29)]]
- [[aliases/imperial-travel-shave-brush-promotion-ready-two-sku-split|Imperial Travel Shave Brush — promotion-ready, two-SKU split]]
- [[aliases/pereira-metal-brush|Pereira metal brush]]
- [[aliases/method-note-30|Method note (aliases 30)]]
- [[aliases/charky-peter-charkaliss-nickname-established-daily-lather-2017|"Charky" = Peter Charkalis's nickname — ESTABLISHED (Daily Lather, 2017)]]
- [[aliases/chalky-engineeredshaves-typo-of-charky-established|"Chalky" = EngineeredShave's typo of "Charky" — ESTABLISHED]]
- [[aliases/method-note-31|Method note (aliases 31)]]
- [[aliases/the-wood-still-single-author-stays-unverified-catalog|"The Wood" — still single-author, stays unverified [catalog]]]
- [[aliases/the-wood-woods-and-spices-fold-rule-never-fold-catalog|"The Wood" ≠ "Woods & Spices" — fold rule: NEVER fold [catalog]]]
- [[aliases/wood-and-spice-singular-woods-and-spices-title-variant-catalog|"Wood & Spice" (singular) = "Woods & Spices" title variant [catalog]]]
- [[aliases/method-note-32|Method note (aliases 32)]]
- [[aliases/the-wood-listing-cdx-is-inconclusive-catalog|The Wood listing — CDX [] is INCONCLUSIVE [catalog]]]
- [[aliases/the-recipe-launch-still-unpinned-catalog|The Recipe launch — still unpinned [catalog]]]
- [[aliases/method-note-33|Method note (aliases 33)]]
- [[aliases/cherry-soda-cherry-cola-fold-catalog|"Cherry Soda" → Cherry Cola, FOLD [catalog]]]
- [[aliases/dirty-ginger-handle-rule-never-fold-on-handle-evidence-catalog|Dirty Ginger handle rule — NEVER fold on handle evidence [catalog]]]
- [[aliases/gothic-quarter-aftershave-merge-then-promote-catalog|Gothic Quarter aftershave — MERGE then PROMOTE [catalog]]]
- [[aliases/the-recipe-soap-entry-owed-aftershave-attestation-stale-catalog|The Recipe — soap entry OWED, aftershave attestation STALE [catalog]]]
- [[aliases/method-note-34|Method note (aliases 34)]]
- [[aliases/st-ha-maker-established-expansions|ST / HA — maker-established expansions]]
- [[aliases/stirling-stainless-stirling-stainless-de-stainless-handle-de-razor|"Stirling Stainless" / "Stirling Stainless DE" ≠ "Stainless Handle DE Razor"]]
- [[aliases/handle-name-trap-austin-dallas-fort-worth-are-shared-handle-names|Handle-name trap — Austin / Dallas / Fort Worth are shared handle names]]
- [[aliases/stirling-slant-fold-rules-restated|"Stirling Slant" — fold rules restated]]
- [[aliases/serial-strings-are-plate-batch-sequence|Serial strings are plate+batch+sequence]]
- [[aliases/method-note-35|Method note (aliases 35)]]
- [[aliases/hom-indigo-edp-page-removed-not-merely-discontinued|HoM Indigo EdP — page REMOVED, not merely discontinued]]
- [[aliases/indigo-soap-unavailable-on-2025-10-12-new-capture-read|Indigo soap — unavailable on 2025-10-12 (new capture read)]]
- [[aliases/splash-handle-pinned|Splash handle pinned]]
- [[aliases/method-note-36|Method note (aliases 36)]]
- [[aliases/vshod-custom-manchurian-shaving-brush-01-048|vshod "CUSTOM MANCHURIAN SHAVING BRUSH 01–048"]]
- [[aliases/guard-bare-custom-manchurian-is-not-the-vshod-line|GUARD — bare "Custom Manchurian" is NOT the vshod line]]
- [[aliases/cl-parfums-wind-down-watch-e-rechecked-2026-11-09-23-15-cst-no-change|CL Parfums wind-down watch (e) RECHECKED 2026-11-09 23:15 CST — NO CHANGE]]
- [[aliases/101-og1-certain-design-identity-chronology|"101" → OG1 (certain, design identity + chronology)]]
- [[aliases/102-stays-its-own-entry-x3-never-folds-into-102|"102" stays its own entry; X3 NEVER folds into 102]]
- [[aliases/el-jefe-ac-format-entry|"El Jefe" → AC-format entry]]
- [[aliases/sbs-design-gloss|SBS design gloss]]
- [[aliases/dual-comb-ikons-dual-function-head|"Dual Comb" = iKon's dual-function head]]
- [[aliases/b1-oss-vs-og1-guard|"B1 OSS" vs "OG1" guard]]
- [[aliases/black-birch-stout-maker-notes-on-file-entries-owed|"Black Birch Stout" — maker notes on file; entries owed]]
- [[aliases/pedro-fiascos-legendary-one-product-four-scent-variants|Pedro Fiasco's Legendary = ONE product, FOUR scent variants]]
- [[aliases/gothic-quarter-delist-date-wayback-route-closed-validated-negative|Gothic Quarter delist date — Wayback route CLOSED (validated negative)]]
- [[aliases/singles-5-products-amplifier-is-edp-only|"Singles" = 5 products, Amplifier is EdP-only]]
- [[aliases/re-verified-no-change|Re-verified, no change]]
- [[aliases/cb-metal-tags-are-attributes-never-entries-with-launch-brackets-now-pinned|CB metal tags are attributes, never entries — with launch brackets now pinned]]
- [[aliases/bison-ss-bison-stainless-bison-stainless-steel-razor-karve-bison-fold-as|"Bison SS" / "Bison Stainless" / "Bison Stainless Steel" → razor/karve-bison, FOLD as material attribute]]
- [[aliases/overlander-metal-scope-note|Overlander metal scope note]]
- [[aliases/method-note-37|Method note (aliases 37)]]
- [[aliases/re-verified-no-change-2|Re-verified, no change (aliases)]]
- [[aliases/foutere|"Foutere"]]
- [[aliases/bare-tsm-fold-rule-corrected|Bare "TSM" fold rule, corrected]]
- [[aliases/tsm-group-buy-commissioned-strings-fold-never-separate-entries|TSM group-buy / commissioned strings — fold, never separate entries]]
- [[aliases/tsm-custom-brushes-are-group-program-items-not-maker-lines|TSM custom brushes are group-program items, not maker lines]]
- [[aliases/re-verified-no-change-3|Re-verified, no change (aliases 2)]]
- [[aliases/cl-tsm-unconditional-surrender|"CL - TSM - Unconditional Surrender"]]
- [[aliases/clux-tsm-y-r-p-the-plain-chatillon-lux-yuzu-rose-patchouli-aftershave-entry|"CLux TSM Y/R/P" → the plain Chatillon Lux Yuzu/Rose/Patchouli aftershave entry]]
- [[aliases/method-the-group-other-scent-carryover-pattern|METHOD — the "GROUP - <other scent>" carryover pattern]]
- [[aliases/unconditional-surrender-date-guards|Unconditional Surrender date guards]]
- [[aliases/re-verified-no-change-4|Re-verified, no change (aliases 3)]]
- [[aliases/barrister-and-mann-tsm-2015-cologne-russe|"Barrister & Mann/TSM 2015 Cologne Russe"]]
- [[aliases/tsm-straight-by-daniel-arman-maker-level-only-no-entry-p-19|"TSM straight by Daniel Arman" → maker-level only, no entry (P-19)]]
- [[aliases/tsm-numbered-customs-series-map-corrected|TSM numbered Customs — series map corrected]]
- [[aliases/tsm-blue-with-synth-majorhawkicedagger-june-2020-3|"TSM Blue with synth" (majorhawkicedagger, June 2020 ×3)]]
- [[aliases/dg-trismegistus-tsm-group-buy|DG Trismegistus TSM group buy]]
- [[aliases/cologne-russe-launch-base-white-label-established|Cologne Russe launch base = White Label, ESTABLISHED]]
- [[aliases/cologne-russe-base-arc-scent-base-key-white-label-sep-2015|Cologne Russe base arc (scent+base key): White Label (Sep 2015)]]
- [[aliases/cologne-russe-delisted-feb-2024|Cologne Russe DELISTED Feb 2024]]
- [[aliases/method-note-38|Method note (aliases 38)]]
- [[aliases/full-measurement-of-man-the-full-measure-of-man-misspelling|"Full Measurement of Man" → "The Full Measure of Man" (misspelling)]]
- [[aliases/full-measure-of-a-man-third-name-variant-author-scoped|"Full Measure of a Man" — third name variant (author-scoped)]]
- [[aliases/bare-cool-reserve-cool|Bare "Cool" = Reserve Cool]]
- [[aliases/lavender-black-label-black-label-era-tag-not-a-variant|"Lavender (Black Label)" = Black Label era tag, not a variant]]
- [[aliases/lime-lavender-and-cedarwood-lavender|"Lime, Lavender, and Cedarwood" ≠ Lavender]]
- [[aliases/russe-cologne-russe-short-form-verified|"Russe" = Cologne Russe (short form, verified)]]
- [[aliases/re-verified-no-change-5|Re-verified, no change (aliases 4)]]
- [[aliases/behind-the-whatsis|"behind the whatsis"]]
- [[aliases/b-and-m-whatsis-excelsior-verified-soap-entry-excelsior-era-tag|"B&M Whatsis Excelsior" → verified soap entry (Excelsior-era tag)]]
- [[aliases/behold-the-whatsis-reborn-the-whatsis-family-lockharts-channel|"Behold the Whatsis! Reborn" → the Whatsis family (Lockhart's channel)]]
- [[aliases/whatsis-whatsis-capitalization-is-noise|"WhatsIs" / "whatsis" capitalization is noise]]
- [[aliases/fragrance-entry-flag-validators-not-a-fold|Fragrance-entry FLAG (validators, not a fold)]]
- [[aliases/dedup-flags-validators|Dedup flags (validators)]]
- [[aliases/method-note-39|Method note (aliases 39)]]
- [[aliases/re-verified-no-change-6|Re-verified, no change (aliases 5)]]
- [[aliases/correction-full-measure-of-a-man-is-not-author-scoped-not-2-rows|CORRECTION — "Full Measure of a Man" is NOT author-scoped, NOT 2 rows]]
- [[aliases/b-and-m-hand-and-body-soap-shaving-soap-never-fold-across-the-line|B&M Hand & Body Soap ≠ shaving soap (never fold across the line)]]
- [[aliases/b-and-m-samhain-verified-soap-barrister-and-mann-samhain-aftershave-entry-owed|B&M Samhain → verified soap/barrister-and-mann-samhain; aftershave entry OWED]]
- [[aliases/whatsis-7b-confirmed-madflava81s-2022-excelsior-is-template-carryover|Whatsis (7b) CONFIRMED — Madflava81's 2022 "(Excelsior)" is template carryover]]
- [[aliases/whatsis-7d-confirmed-whats-it-alias-is-on-the-verified-soap-entry|Whatsis (7d) CONFIRMED — "Whats It" alias IS on the verified soap entry]]
- [[aliases/method-note-40|Method note (aliases 40)]]
- [[aliases/re-verified-no-change-7|Re-verified, no change (aliases 6)]]
- [[aliases/sunny-lane-verified-soap-barrister-and-mann-sunny-lane|Sunny Lane → verified soap/barrister-and-mann-sunny-lane]]
- [[aliases/figarose-verified-soap-barrister-and-mann-figarose|Figarose → verified soap/barrister-and-mann-figarose]]
- [[aliases/correction-2|CORRECTION (aliases 2)]]
- [[aliases/method-note-41|Method note (aliases 41)]]
- [[aliases/re-verified-no-change-8|Re-verified, no change (aliases 7)]]
- [[aliases/sessions-series-canonical-series-title-maker|"Sessions Series" = canonical series title (maker)]]
- [[aliases/kanno-new-entry-owed-soap-aftershave-owed|Kanno → NEW entry owed (soap) + aftershave owed]]
- [[aliases/king-two-walters-waits-verified-sessions-soaps-aftershaves-owed|King / Two Walters / Waits → verified Sessions soaps; aftershaves owed]]
- [[aliases/little-walker-misspelling-of-little-walter-harmonica-player|"Little Walker" = misspelling of Little Walter (harmonica player)]]
- [[aliases/bare-king-is-ambiguous-never-auto-fold|Bare "King" is AMBIGUOUS — never auto-fold]]
- [[aliases/re-verified-no-change-9|Re-verified, no change (aliases 8)]]
- [[aliases/snippid-is-two-products-sharing-a-scent-name-format-disambiguates|"Snippid" is TWO products sharing a scent name — format disambiguates]]
- [[aliases/hom-mull-no-alias-work-needed|HoM "Mull" — no alias work needed]]
- [[aliases/re-verified-no-change-10|Re-verified, no change (aliases 9)]]
- [[aliases/correction-3|CORRECTION (aliases 3)]]
- [[aliases/hom-mull-community-first-impression-consensus-sweet-mulled-wine|HoM "Mull" — community first-impression consensus: SWEET mulled wine]]
- [[aliases/mull-false-positive-guards-for-the-matcher|"Mull" false-positive guards (for the matcher)]]
- [[aliases/method-note-42|Method note (aliases 42)]]
- [[aliases/re-verified-no-change-11|Re-verified, no change (aliases 10)]]
- [[aliases/sawdust-creations-name-forms-fold-rules|Sawdust Creations name forms — fold rules]]
- [[aliases/sawdust-false-positive-guard|"Sawdust" false-positive guard]]
- [[aliases/method-note-43|Method note (aliases 43)]]
- [[aliases/hom-mull-etymology-resolved-maker-attested|HoM "Mull" — etymology RESOLVED, maker-attested]]
- [[aliases/b-and-m-sessions-series|B&M Sessions Series]]
- [[aliases/bare-waits-soap-strings-fold-to-sessions-waits|Bare "Waits" soap strings fold to Sessions Waits]]
- [[aliases/hom-smash-dual-attribution-strings-perfumer-credit|HoM "Smash" — dual-attribution strings + perfumer credit]]
- [[aliases/hom-beloved-dating-correction|HoM "Beloved" — dating CORRECTION]]
- [[aliases/hom-dinosmores-spelling-variants|HoM "DinoS'mores" spelling variants]]
- [[aliases/hom-kryptonite-2-vs-kryptonite-validator-check-not-a-fold-rule|HoM "Kryptonite 2" vs "Kryptonite" — validator check, not a fold rule]]
- [[aliases/method-note-44|Method note (aliases 44)]]
- [[aliases/hom-kryptonite-2-is-a-distinct-product|HoM "Kryptonite 2" is a DISTINCT product]]
- [[aliases/the-verified-fragrance-house-of-mammoth-kryptonite-entry-is-the-v2-edp-under|The verified fragrance/house-of-mammoth-kryptonite entry is the v2 EdP under the v1 name]]
- [[aliases/kryptonite-v2-green-the-v2-soap-green-is-a-v2-marker|"Kryptonite V2 (green)" = the v2 soap; "green" is a v2 marker]]
- [[aliases/kryptonite-26mm-brush-strings-are-not-kryptonite-2|"Kryptonite 26mm" brush strings are NOT Kryptonite 2]]
- [[aliases/corrections-to-the-13-06-runs-kryptonite-2-entry-same-file-superseded|CORRECTIONS to the 13:06 run's Kryptonite 2 entry (same file, superseded)]]
- [[aliases/method-note-45|Method note (aliases 45)]]
- [[aliases/v2-splash-retail-listing-the-maker-page-archived|v2 splash retail listing = the maker page, archived]]
- [[aliases/v2-soap-retail-listing-the-same-slug-retitled|v2 soap retail listing = the SAME slug, retitled]]
- [[aliases/maggard-never-stocked-v2-weak-negative|Maggard never stocked v2 (weak negative)]]
- [[aliases/method-note-46|Method note (aliases 46)]]
- [[aliases/smash-merge-list-p-16-7-verified-entries-are-3-products|Smash — MERGE LIST (P-16): 7 verified entries are 3 products]]
- [[aliases/you-and-i-will-die-launched-october-4-2024|You & I (Will Die) launched October 4, 2024]]
- [[aliases/shire-2-launched-april-2023|Shire 2 launched April 2023]]
- [[aliases/beloved-launched-april-2022|Beloved launched April 2022]]
- [[aliases/kryptonite-v2-soap-delisted-from-the-live-store-bracket-oct-12-2025-nov-11-2026|Kryptonite v2 soap DELISTED from the live store (bracket Oct 12, 2025 – Nov 11, 2026)]]
- [[aliases/c-and-h-hom-you-and-i-will-die-brushes-entry-owed|C&H × HoM "You & I (Will Die)" brushes — entry owed]]
- [[aliases/method-note-47|Method note (aliases 47)]]
- [[aliases/fragrantica-house-of-mammoth-audit-full-table-9-pages|Fragrantica House of Mammoth audit — full table (9 pages)]]
- [[aliases/santa-noir-launch-nov-dec-2021|Santa Noir launch = Nov/Dec 2021]]
- [[aliases/f-d-o-launch-january-2022-full-line|Fú Dào launch = January 2022, full line]]
- [[aliases/tobacconist-launch-april-2021|Tobacconist launch = April 2021]]
- [[aliases/indigo-launch-december-2018-as-mood-indigo|Indigo launch = December 2018 as "Mood Indigo."]]
- [[aliases/embrace-launch-2021-everett-launch-spring-2024|Embrace launch = 2021; Everett launch = spring 2024]]
- [[aliases/dinosmores-entries-exist-no-gap|DinoS'mores entries exist — no gap]]
- [[aliases/method-notes|Method notes]]
- [[aliases/abbraccio-is-a-real-brush-distinct-from-embrace|"Abbraccio" is a REAL brush, distinct from Embrace]]
- [[aliases/embraced-putneycjs-pet-name-for-his-embrace-brush|"Embraced" = putneycj's pet name for his Embrace brush]]
- [[aliases/femur-lead-do-not-create-an-entry|"Femur" — LEAD, do NOT create an entry]]
- [[aliases/fu-dao-flare-the-fu-dao-brush-in-the-flare-handle-shape|"Fu Dao Flare" = the Fu Dao brush in the Flare handle shape]]
- [[aliases/c-and-h-house-handles-named-after-hom-scents-date-coin-disambiguate|C&H house handles named after HoM scents — date + coin disambiguate]]
- [[aliases/mango-wood-handle-material-never-a-scent-or-line|"Mango Wood" = handle material, never a scent or line]]
- [[aliases/grizzly-bay-shire-shire-2-second-brush-maker|Grizzly Bay Shire = Shire 2 (second brush maker)]]
- [[aliases/druidia-mammoth-tobacconist-is-not-a-c-and-h-hom-brush|Druidia × Mammoth Tobacconist is NOT a C&H × HoM brush]]
- [[aliases/mammoth-coin-numbers-xxxxmc-date-collab-brushes|Mammoth coin numbers (xxxxMC) date collab brushes]]
- [[aliases/fanchurian-version-brush-identity|Fanchurian version ≠ brush identity]]
- [[aliases/mammoth-tusk-lead-single-row|"Mammoth Tusk" — LEAD, single row]]
- [[aliases/watches-rechecked-this-run|Watches rechecked this run]]
- [[aliases/grizzly-bay-shire-shire-2-maker-side-copy-now-on-file|Grizzly Bay Shire = Shire 2 — maker-side copy now on file]]
- [[aliases/grisly-bay-grizzly-bay|"Grisly Bay" → Grizzly Bay]]
- [[aliases/everett-brush-no-maker-listing-exists-anywhere-checkable|Everett brush — no maker listing exists anywhere checkable]]
- [[aliases/abbraccio-is-also-a-c-and-h-house-handle-name|"Abbraccio" is ALSO a C&H house-handle name]]
- [[aliases/c-and-h-trifecta-used-gear-resale-bundle-soap-balm-edp-no-splash|C&H "trifecta" = used-gear resale bundle (soap + balm + EdP, no splash)]]
- [[aliases/mammoth-on-a-c-and-h-brush-can-be-the-material-woolly-mammoth-ivory-never-proof|"Mammoth" on a C&H brush can be the MATERIAL (woolly mammoth ivory), never proof of a HoM collab]]
- [[aliases/sdh-shd-letter-transposition-typo|"SDH" → SHD (letter-transposition typo)]]
- [[aliases/shire-v18-ownership-chain-two-units|Shire v18 ownership chain — two units]]
- [[aliases/hearth-and-alter-alter-and-hearth-misspellings-of-hearth-and-altar|"Hearth and Alter" / "Alter & Hearth" = misspellings of Hearth & Altar]]
- [[aliases/aftersauce-the-cajun-blades-aftershave-line-name|"Aftersauce" = The Cajun Blade's aftershave line name]]
- [[aliases/sterling-for-stirling-podcast-host-habit|"Sterling" for Stirling (podcast-host habit)]]
- [[aliases/darkfall-haku-press-slip-lead-not-a-product|"Darkfall" (Haku) — press-slip lead, not a product]]
- [[aliases/correction-the-never-default-to-v2-caution-is-superseded|CORRECTION — the "never default to v2" caution is SUPERSEDED]]
- [[aliases/shire-v1-v2-bare-string-rule-resolved-established-full-corpus-census|Shire v1/v2 bare-string rule — RESOLVED (established, full-corpus census)]]
- [[aliases/southern-witchcrafts-shire-2-aftershave-splash-author-scoped-misattribution|"Southern witchcrafts - Shire 2 - Aftershave splash" = author-scoped misattribution, never a SW product]]
- [[aliases/shire-2-v2-marker|"Shire (2)" = v2 marker]]
- [[aliases/seanpjohns-maggard-tub-identity-settled-by-sku-preference-is-subjective|seanpjohns' Maggard tub — identity settled by SKU, preference is subjective]]
- [[aliases/lead-c4-narrow-160-unearthed-shire-maker-side-meaning-unpinned|LEAD (c4-narrow-160): "Unearthed Shire" — maker-side meaning unpinned]]
- [[aliases/lead-c4-narrow-159-hom-uncool-shire-splash|LEAD (c4-narrow-159): HoM "uncool" Shire splash]]
- [[aliases/watches-rechecked-this-run-ah|Watches rechecked this run (ah]]
- [[aliases/uncool-homs-no-cooling-agent-tag|"(uncool)" = HoM's no-cooling-agent tag]]
- [[aliases/z-balm-fold-rules-cool-vs-uncool-established|Z balm fold rules — Cool vs Uncool (established)]]
- [[aliases/uncool-shire-splash-one-off-batch-no-entry-variant-owed-established|"uncool Shire splash" — one-off batch, NO entry/variant owed (established)]]
- [[aliases/correction-unearthed-shire-is-a-maker-drop-not-eldrormrs-pet-name|CORRECTION — "Unearthed Shire" is a maker drop, not EldrormR's pet name]]
- [[aliases/hom-splash-cooling-split-live-store-2026-11-16-maker-pages|HoM splash cooling split (live store 2026-11-16, maker pages)]]
- [[aliases/watches-rechecked-this-run-ai|Watches rechecked this run (ai]]
- [[aliases/hom-splash-cooling-table-per-scent-status-established|HoM splash cooling table — per-scent status, established]]
- [[aliases/hygge-flip-bracket-2025-02-24-2025-03-19-new-bottle-evidence|Hygge flip bracket (2025-02-24, 2025-03-19] — new-bottle evidence]]
- [[aliases/you-and-i-will-die-launched-cooled|You & I (Will Die) launched COOLED]]
- [[aliases/indigo-never-flipped-cooled-on-a-recently-bought-bottle-june-2025|Indigo never flipped; cooled on a recently-bought bottle June 2025]]
- [[aliases/rumble-cooled-firsthand-through-2026-05-30-formula-unpinned|Rumble — cooled firsthand through 2026-05-30, formula UNPINNED]]
- [[aliases/shire-soft-narrowing-only|Shire — soft narrowing only]]
- [[aliases/sonder-cooled-through-2025-08-10-never-flipped-delisted-nov-15-2026|Sonder cooled through 2025-08-10, never flipped; delisted Nov 15, 2026]]
- [[aliases/correction-z-splash-nov-2023-uncool-hint-is-void-misclassification|CORRECTION — Z-splash Nov-2023 "uncool" hint is VOID (misclassification)]]
- [[aliases/correction-ingredients-page-url|CORRECTION — ingredients-page URL]]
- [[aliases/leads|LEADS]]
- [[aliases/watches-rechecked-this-run-al-am-programmatic-diff-one-routine-flip|Watches rechecked this run (al → am, programmatic diff): ONE routine flip]]
- [[aliases/z-splash-flip-bracket-2024-10-11-2025-02-10|Z splash flip bracket (2024-10-11, 2025-02-10]]]
- [[aliases/z-splash-firsthand-cooling-history|Z splash firsthand cooling history]]
- [[aliases/rumble-no-new-bottle-evidence-exists-full-corpus-census-negative|Rumble — no new-bottle evidence exists (full-corpus census, NEGATIVE)]]
- [[aliases/correction-averted-marquis90-aug-11-2026-new-formula-is-armani-not-rumble|CORRECTION AVERTED — Marquis90 Aug 11, 2026 "new formula" is Armani, not Rumble]]
- [[aliases/leads-2|LEADS (aliases)]]
- [[aliases/watches-rechecked-this-run-ao-ap-programmatic-diff-seven-routine-flips|Watches rechecked this run (ao → ap, programmatic diff): SEVEN routine flips]]
- [[aliases/you-and-i-splash-flip-bracket-2024-11-10-2025-02-10|You & I splash flip bracket (2024-11-10, 2025-02-10]]]
- [[aliases/hygge-copy-bracket-2024-09-12-2025-02-10-maker-side|Hygge copy bracket (2024-09-12, 2025-02-10] — maker-side]]
- [[aliases/bulk-edit-signal-lead-grade|Bulk-edit signal (lead-grade)]]
- [[aliases/everett-voices-wayback-dead-confirmed-fresh-cdx|Everett/Voices — Wayback-dead CONFIRMED (fresh CDX)]]
- [[aliases/page-copy-asymmetry-method-note|Page-copy asymmetry (method note)]]
- [[aliases/live-split-re-verified-aq-snapshot-2026-11-16-same-6-5-3|Live split re-verified (aq snapshot, 2026-11-16): same 6/5/3]]
- [[aliases/leads-3|LEADS (aliases 2)]]
- [[aliases/watches-rechecked-this-run-ap-aq-programmatic-diff-one-routine-flip|Watches rechecked this run (ap → aq, programmatic diff): ONE routine flip]]
- [[aliases/mull-snippid-splash-cooling-status-resolved-launch-era-inference|Mull/Snippid splash cooling status — RESOLVED (launch-era inference)]]
- [[aliases/you-and-i-production-flip-tightening-negative-maker-bracket-stands|You & I production-flip tightening — NEGATIVE (maker bracket stands)]]
- [[aliases/leads-4|LEADS (aliases 3)]]
- [[aliases/watches-rechecked-this-run-aq|Watches rechecked this run (aq]]
- [[aliases/snippid-splash-uncool-upgraded-to-retailer-noted-launch-era-inference|Snippid splash uncool — UPGRADED to retailer-noted + launch-era inference]]
- [[aliases/maggard-hom-splash-inci-is-a-shared-template|Maggard HoM splash INCI is a shared template]]
- [[aliases/maker-ingredients-page-publishes-two-splash-formulas-established|Maker ingredients page publishes two splash formulas (established)]]
- [[aliases/mull-splash-no-change-c4-narrow-177-narrows-to-mull-only|Mull splash — NO CHANGE; (c4-narrow-177) narrows to Mull-only]]
- [[aliases/leads-5|LEADS (aliases 4)]]
- [[aliases/watches-rechecked-this-run-ar|Watches rechecked this run (ar]]
- [[aliases/notes-mining-slice-2026-11-15|Notes-mining slice ≥ 2026-11-15 (aliases)]]
- [[aliases/snippid-splash-uncool-now-retailer-established-second-independent-source|Snippid splash uncool — now retailer-established (second independent source)]]
- [[aliases/snipped-retailer-misspelling-of-snippid-at-the-razor-company|"Snipped" — retailer misspelling of Snippid at The Razor Company]]
- [[aliases/mull-splash-retailer-sweep-negative-text-routes-exhausted|Mull splash retailer sweep — NEGATIVE, text routes exhausted]]
- [[aliases/mull-splash-still-single-author-c4-narrow-178|Mull splash still single-author (c4-narrow-178)]]
- [[aliases/new-lead-c4-narrow-181-seaforth-house-of-mammoth-transition|NEW LEAD (c4-narrow-181): Seaforth → House of Mammoth transition]]
- [[aliases/watches-rechecked-this-run-as|Watches rechecked this run (as]]
- [[aliases/notes-mining-slice-2026-11-15-2|Notes-mining slice ≥ 2026-11-15 (aliases 2)]]
- [[aliases/rumble-splash-cooling-status-unpinned-established-catalog|Rumble splash cooling status: UNPINNED (established) [catalog]]]
- [[aliases/maggard-hom-slug-form|Maggard HoM slug form]]
- [[aliases/trap-avoided|Trap avoided]]
- [[aliases/terror-again-a-distinct-joint-credit-product|"Terror Again" = a DISTINCT joint-credit product]]
- [[aliases/oceana-revival-the-lockharts-made-oceana-reissue-oct-2026-zero-dataset-strings|"Oceana Revival" = the Lockhart's-made Oceana reissue (Oct 2026), zero dataset strings yet]]
- [[aliases/correction-to-the-2026-11-10-reborn-entry|CORRECTION to the 2026-11-10 Reborn entry]]
- [[aliases/lockharts-own-shaving-line-fold-rules-for-validators|Lockhart's own shaving line — fold rules for validators]]
- [[aliases/founders-reserve-dataset-trap-catalog|"Founder's Reserve" dataset trap [catalog]]]
- [[aliases/oceana-copy-error-trap-catalog|Oceana copy-error trap [catalog]]]
- [[aliases/terror-again-price-move-era-marker-catalog|Terror Again price move (era marker) [catalog]]]
- [[aliases/terror-again-dataset-shape-reconfirmed|Terror Again dataset shape (reconfirmed)]]
- [[aliases/wholly-raw-la-sup-rieure-dulci-tobacco-cream-intertextonics-2021-09-11|"Wholly Raw -La Supérieure Dulci Tobacco - Cream" (intertextonics, 2021-09-11)]]
- [[aliases/le-sup-rieure-hithardtactics-notes-2023-01-09-the-combination-of-the-le-sup|"Le Supérieure" (HitHardTactics notes, 2023-01-09; "the combination of the Le Supérieure cream")]]
- [[aliases/la-superieure-unaccented-hithardtactics-2022-11-30-dryfly3965-2023-07-27|"La Superieure" unaccented (HitHardTactics 2022-11-30, DryFly3965 2023-07-27)]]
- [[aliases/owed-soap-la-sup-rieure-dfs-2021-shaving-cream-maker-listing-live-no-catalog|OWED: soap La Supérieure DFS 2021 Shaving Cream (maker listing live, no catalog entry, no distinct dataset strings)]]
- [[aliases/flag-alias-hygiene-verified-soap-wholly-kaw-dulci-tobacco-carries-alias-wholly|FLAG (alias hygiene): verified soap/wholly-kaw-dulci-tobacco carries alias 'Wholly Kaw La Superieure Dulci Tobacco' and]]
- [[aliases/flag-possible-duplicate-verified-soap-wholly-kaw-dfs-2021-tobaccowala-maker|FLAG (possible duplicate): verified soap/wholly-kaw-dfs-2021-tobaccowala (maker soap page) vs verified]]
- [[aliases/note-catalog-ids-use-la-sup-rieure-accent-stripped-to-hyphen-the-soap-format|NOTE: catalog ids use "la-sup-rieure" (accent stripped to hyphen); the soap-format entries]]
- [[aliases/move-off-verified-soap-wholly-kaw-dulci-tobacco-onto-verified|MOVE off verified soap/wholly-kaw-dulci-tobacco onto verified]]
- [[aliases/move-off-verified-soap-wholly-kaw-peach-karma-onto-verified-soap-wholly-kaw-la|MOVE off verified soap/wholly-kaw-peach-karma onto verified soap/wholly-kaw-la-sup-rieure-peach-karma]]
- [[aliases/flag-check-different-nuance-verified-soap-wholly-kaw-agrumi-in-estate-carries|FLAG (check, different nuance): verified soap/wholly-kaw-agrumi-in-estate carries "WK cream prototype sample, Agrumi in]]
- [[aliases/merge-verified-soap-wholly-kaw-dfs-2021-into-verified-soap-wholly-kaw-dfs-2021|MERGE verified soap/wholly-kaw-dfs-2021 INTO verified soap/wholly-kaw-dfs-2021-tobaccowala]]
- [[aliases/trap-the-soaps-variant-is-named-cr-me-fra-che|TRAP: the soap's variant is named "Crème Fraîche"]]
- [[aliases/move|MOVE]]
- [[aliases/move-2|MOVE (aliases)]]
- [[aliases/move-3|MOVE (aliases 2)]]
- [[aliases/owed|OWED]]
- [[aliases/tts-cream-classification-rule-catalog|TTS cream-classification rule [catalog]]]
- [[aliases/cross-category-leak-rule-catalog|Cross-category leak rule [catalog]]]
- [[aliases/proraso-convention-catalog|Proraso convention [catalog]]]
- [[aliases/merge|MERGE]]
- [[aliases/split|SPLIT]]
- [[aliases/owed-2|OWED (aliases)]]
- [[aliases/tfs-soap-cream-label-split-rule-catalog|TFS soap/cream label-split rule [catalog]]]
- [[aliases/moon-soaps-loose-soap-note-catalog|Moon Soaps loose-"soap" note [catalog]]]
- [[aliases/name-is-not-format-correction-catalog|Name-is-not-format correction [catalog]]]
- [[aliases/fold-unverified-soap-taylor-of-old-bond-street-eton-puck-into-verified|FOLD unverified/soap/taylor-of-old-bond-street-eton-puck into verified]]
- [[aliases/keep-as-routing-aliases-on-the-cream-entries-loose-usage-no-split-taylor-of-old|KEEP as routing aliases on the cream entries (loose usage, no split): 'Taylor Of Old Bond Street - St. James - Soap']]
- [[aliases/the-gotham77-composites-tobs-scent-shaving-cream-w-williams-mug-shaving-soap-10|The gotham77 composites ('TOBS <scent> Shaving Cream w/Williams Mug Shaving Soap', 10 rows) are P-25 composites]]
- [[aliases/fold-speick-men-active-shaving-soap-teufelskraft-4-2021|FOLD "Speick Men Active shaving soap" (Teufelskraft ×4, 2021]]
- [[aliases/fold-speick-rasierseife-stick-soap-guy-3-2023-note|FOLD "Speick - Rasierseife - Stick - Soap" (guy ×3, 2023; note]]
- [[aliases/fold-speick-classic-soap-retrotime1987-2-2023-note|FOLD "Speick - Classic - Soap" (Retrotime1987 ×2, 2023; note]]
- [[aliases/fold-speick-soothing-lavender-worbx-2023-note|FOLD "Speick - Soothing Lavender" (worbx 2023; note]]
- [[aliases/fold-speick-shave-cream-soap-intertextonics-2024-note-take-it-easy-with-a-shave|FOLD "Speick - Shave Cream - Soap" (intertextonics 2024; note: "take it easy with a shave cream")]]
- [[aliases/speick-soap-blipsnchitz7-2-2024-note-regarding-the-speick-stick-the-stick-is|"Speick - - Soap" (blipsnchitz7 ×2; 2024 note: "Regarding the Speick stick... the stick is the way to go")]]
- [[aliases/speick-classic-soap-germany-partyman973-2-2023-speick-original-soap-igord-2|"Speick - Classic Soap Germany" (partyman973 ×2, 2023) + "Speick - Original - Soap" (igord ×2, 2024) → new classic Men]]
- [[aliases/create|CREATE]]
- [[aliases/create-2|CREATE (aliases)]]
- [[aliases/keep|KEEP]]
- [[aliases/no-action|NO ACTION]]
- [[aliases/catalog-guidance-catalog-2|Catalog guidance [catalog] (aliases 2)]]
- [[aliases/catalog-guidance-catalog-3|Catalog guidance [catalog] (aliases 3)]]
- [[aliases/the-three-ubaldjr-2019-prototype-strings-wholly-kaw-lavender-shaving-cream|The three UbaldJr 2019 prototype strings ("Wholly Kaw Lavender Shaving Cream prototype (aka "La Supérieure")"]]
- [[aliases/the-2019-12-28-tallow-tag-is-poster-grade-base-evidence-for-the-prototype-only|The 2019-12-28 "Tallow" tag is poster-grade base evidence for the PROTOTYPE only]]
- [[aliases/lav-sublime-concerto-lav-sublime-same-scent-one-entry|"Lav Sublime Concerto" = "Lav Sublime" (same scent, one entry)]]
- [[aliases/la-sup-rieure-as-a-bare-string-is-the-cream-lines-name-dulci-tobacco-peach|"La Supérieure" as a bare string is the CREAM line's name (Dulci Tobacco / Peach Karma / DFS 2021 creams); the WCS]]
- [[aliases/new-leads-307-wcs-la-sup-rieure-lavender-soap-inci-tub-label-photo-or-rendered|NEW LEADS: (307) WCS La Supérieure Lavender soap INCI (tub-label photo or rendered WCS listing]]
- [[aliases/the-la-sup-rieure-dfs-2021-shaving-cream-is-the-same-scent-as-the-dfs-2021|The La Supérieure DFS 2021 Shaving Cream is the SAME scent as the DFS 2021 / Tobaccowala soap (woody]]
- [[aliases/bare-dfs-2021-strings-stay-routed-to-the-soap-entry-in-practice-all-11-soap|Bare "DFS 2021" strings stay routed to the soap entry in practice (all 11 soap-field rows are soap; zero cream strings]]
- [[aliases/the-soap-variant-cr-me-fra-che-is-the-soap-variant-never-the-cream|The soap variant "Crème Fraîche" is the SOAP variant, never the cream]]
- [[aliases/new-leads-309-tag-subset-sweep-across-the-full-wk-maker-catalog-310-maggard|NEW LEADS: (309) tag-subset sweep across the full WK maker catalog; (310) Maggard products.json 403 wall (Nov 22)]]
- [[aliases/the-245-cream-same-scent-as-soap-fold-rule-is-re-confirmed-on-a-fresh-full|The (245) cream = same-scent-as-soap fold rule is RE-CONFIRMED on a fresh full-catalog pull (299 products, 2026-11-22)]]
- [[aliases/no-change-to-the-lav-sublime-concerto-lav-sublime-rule-the-bare-la-sup-rieure|No change to the "Lav Sublime Concerto" = "Lav Sublime" rule, the bare-"La Supérieure"-is-the-cream-line rule, or the]]
- [[aliases/new-lead-311-tbs-dns-death-watch|NEW LEAD: (311) TBS DNS-death watch]]
- [[aliases/251-resolved|(251) RESOLVED]]
- [[aliases/correction-to-the-246-count-catalog|CORRECTION to the 246 count [catalog]]]
- [[aliases/correction-to-the-244-census-v2-headline-numbers-catalog|CORRECTION to the 244 census v2 headline numbers [catalog]]]
- [[aliases/method-rule-standing|Method rule (standing)]]
- [[aliases/validator-alias-harvest-candidates-moon-soaps-amaretto-entry-moon-soaps|Validator alias-harvest candidates (Moon Soaps Amaretto entry): 'Moon Soaps - Amaretto Especiale - Soap' and 'Moon]]
- [[aliases/classic-almond-purissima|Classic Almond → Purissima]]
- [[aliases/traditional-almond-purissima-author-scoped|Traditional Almond → Purissima (author-scoped)]]
- [[aliases/rasozero-barbacco-do-not-fold|Rasozero Barbacco — DO NOT FOLD]]
- [[aliases/sweet-orange-twins-merge|Sweet Orange twins → merge]]
- [[aliases/ciotola-color-scent-map-catalog|Ciotola color → scent map [catalog]]]
- [[aliases/tfs-cream-form-strings-general-rule-catalog|TFS cream-form strings — general rule [catalog]]]
- [[aliases/tfs-red-soap|'TFS - Red - Soap']]
- [[aliases/tcheon-fung-sing-barber-soap-eructate-4-2022-2024|'Tcheon Fung Sing - Barber Soap' (Eructate ×4, 2022–2024)]]
- [[aliases/mondial-tfs-brand-fold|Mondial ≠ TFS brand fold]]
- [[aliases/razorock-la-famiglia-tfs-brand-fold-either|RazoRock La Famiglia ≠ TFS brand fold either]]
- [[aliases/tfs-80-years-anniversary|'TFS - 80 Years Anniversary']]
- [[aliases/divino|diVino]]
- [[aliases/tfs-rasozero-spiffero|'TFS Rasozero Spiffero']]
- [[aliases/tfs-rasozero-pelli-delicate-soap|'TFS Rasozero Pelli Delicate soap']]
- [[aliases/misspelling-harvest|Misspelling harvest]]
- [[aliases/firedragonmonkey-drh-twenty-nine-author-scoped-loose-usage|FireDragonMonkey / DRH Twenty Nine — AUTHOR-SCOPED loose usage]]
- [[aliases/gft-limes-soap-do-not-fold-into-the-cream-entry|GFT Limes soap — DO NOT FOLD into the cream entry]]
- [[aliases/gft-violet-cream-entry-owed-do-not-fold-into-the-soap-entry|GFT Violet cream — entry owed, DO NOT FOLD into the soap entry]]
- [[aliases/gft-almond-both-formats-owed-no-entry-exists|GFT Almond — both formats owed, NO entry exists]]
- [[aliases/drh-eucalyptus-cream-entry-owed-no-entry-exists|DRH Eucalyptus cream — entry owed, NO entry exists]]
- [[aliases/drh-cream-siblings-owed-244-reinterpretation|DRH cream siblings owed (244 reinterpretation)]]
- [[aliases/gft-gft-scent-cream-lead-only|GFT "GFT"-scent cream — lead only]]
- [[aliases/drh-rose-no-action|DRH Rose — no action]]
- [[aliases/gft-spanish-leather-no-action|GFT Spanish Leather — no action]]
- [[aliases/general-rule-from-this-run-catalog|General rule from this run [catalog]]]
- [[aliases/misspelling-harvest-2|Misspelling harvest (aliases)]]
- [[aliases/move-the-cream-aliases-to-the-existing-verified-cream-entry-3|MOVE the cream aliases to the existing verified cream entry (3)]]
- [[aliases/create-the-cream-entry-7|CREATE the cream entry (7)]]
- [[aliases/promote-an-existing-unverified-entry-1|PROMOTE an existing unverified entry (1)]]
- [[aliases/new-gap-musgo-real-orange-amber-cream|NEW GAP — Musgo Real Orange Amber cream]]
- [[aliases/count-rule-catalog|Count rule [catalog]]]
- [[aliases/era-rule-catalog|Era rule [catalog]]]
- [[aliases/format-caution-rule-catalog|Format-caution rule [catalog]]]
- [[aliases/merge-not-promote-unverified-soap-proraso-sensitive-shaving-cream-alias-proraso|MERGE (not promote): unverified/soap/proraso-sensitive-shaving-cream (alias 'Proraso Sensitive Shaving Cream', 1 use]]
- [[aliases/move-these-two-aliases-off-verified-soap-proraso-shaving-soap-in-a-bowl|MOVE these two aliases OFF verified soap/proraso-shaving-soap-in-a-bowl-sensitive-skin-5-2-oz-150-ml and ONTO verified]]
- [[aliases/routing-rule-refines-the-2026-11-01-bowl-entry-decision-bare-proraso-sensitive|Routing rule (refines the 2026-11-01 bowl-entry decision): bare 'Proraso Sensitive' -> bowl; explicit 'Shaving Cream']]
- [[aliases/no-change-to-verified-soap-proraso-white-generic-white-line-proraso-white-cream|NO CHANGE to verified soap/proraso-white (generic White line; 'Proraso White Cream']]
- [[aliases/crabtree-and-evelyn-west-indian-lime-cream-routing-confirmed-catalog|Crabtree & Evelyn West Indian Lime — cream routing confirmed [catalog]]]
- [[aliases/trap|Trap]]
- [[aliases/drh-eucalyptus-cream-promote-do-not-create|DRH Eucalyptus cream — PROMOTE, do not create]]
- [[aliases/drh-eucalyptus-never-a-soap-entry|DRH Eucalyptus — NEVER a soap entry]]
- [[aliases/the-2020-04-29-composite-row|The 2020-04-29 composite row]]
- [[aliases/gft-gft-scent-cream-create-do-not-fold|GFT "GFT"-scent cream — CREATE, do not fold]]
- [[aliases/gft-cream-never-fold-into-eucris|GFT cream — NEVER fold into Eucris]]
- [[aliases/gft-never-a-hard-soap-entry-on-this-evidence|GFT — NEVER a hard-soap entry on this evidence]]
- [[aliases/tts-is-not-a-gate-for-this-entry|TTS is not a gate for this entry]]
- [[aliases/eucris-trap-singleton-no-second-mis-route|Eucris trap — SINGLETON, no second mis-route]]
- [[aliases/almond-cream-create-do-not-fold|Almond cream — CREATE, do not fold]]
- [[aliases/violet-cream-correction-do-not-create|Violet cream — CORRECTION, do NOT create]]
- [[aliases/lime-fold-to-the-verified-limes-entry-alias-gap-lead-342|"Lime" — FOLD to the verified Limes entry (alias gap, lead 342)]]
- [[aliases/sandlewood-cocont-author-scoped-misspellings|"Sandlewood" / "Cocont" — author-scoped misspellings]]
- [[aliases/musgo-real-scent-entries-owed-fold-rules-for-validators|Musgo Real — scent entries OWED (fold rules for validators)]]
- [[aliases/musgo-real-not-products|Musgo Real — NOT products]]
- [[aliases/musgo-real-cologne-numbering-legacy-retailer-naming-not-maker-catalog|Musgo Real cologne numbering — LEGACY RETAILER naming, not maker [catalog]]]
- [[aliases/ach-brito-parent-company-not-a-separate-musgo-brand|Ach Brito = parent company, not a separate Musgo brand]]
- [[aliases/trumper-close-out-342-343-catalog|Trumper close-out (342)/(343) [catalog]]]
- [[aliases/c4-narrow-347-resolved|(c4-narrow-347) RESOLVED]]
- [[aliases/correction-to-the-326-347-premise-15-is-not-a-price-annotation|CORRECTION to the (326)/(347) premise — "| 15" is NOT a price annotation]]
- [[aliases/the-soap-day-number-family-25-entries-399-rows|The soap day-number family (25 entries, 399 rows)]]
- [[aliases/razor-30-39-rows-1924-16-rows|Razor /30 (39 rows) + /1924 (16 rows)]]
- [[aliases/blade-use-count-straight-width-family-10-entries-130-rows|Blade use-count / straight-width family (10 entries, 130 rows)]]
- [[aliases/day-count-fractions-1-row-each|Day-count fractions (1 row each)]]
- [[aliases/genuine-brand-less-entries-fold-never-delete|Genuine brand-less entries (fold, never delete)]]
- [[aliases/real-products-eaten-by-the-numeric-clusters-subset-rev-trap|Real products EATEN by the numeric clusters (subset-rev trap]]
- [[aliases/mechanism-read-in-catalog-matchall-py|Mechanism (read in catalog/matchall.py)]]
- [[aliases/recommendation-catalog-validators-matcher-owner-the-guard-is-a-build-decision|Recommendation [catalog] (validators + matcher owner; the guard is a build decision, not a learner ruling)]]
- [[aliases/c4-narrow-340-resolved|(c4-narrow-340) RESOLVED]]
- [[aliases/new-misspellings-harvested-catalog|New misspellings harvested [catalog]]]
- [[aliases/lav-sublime-concerto-lav-sublime-corroborated-not-new-catalog|Lav Sublime Concerto = Lav Sublime — corroborated, not new [catalog]]]
- [[aliases/dfs-2021-cream-same-scent-as-the-soap-catalog-now-reflects-it-catalog|DFS 2021 cream = same scent as the soap — catalog now reflects it [catalog]]]
- [[aliases/dfs-2021-soap-base-era-lead-c4-narrow-351-catalog|DFS 2021 soap base-era lead (c4-narrow-351) [catalog]]]
- [[aliases/wsp-olympus-fold-rules-from-the-328-design|WSP Olympus fold rules (from the (328) design)]]
- [[aliases/wsp-base-names-as-identity|WSP base names as identity]]
- [[aliases/stirling-olympus-wsp-olympus-aftershave-wrong-maker-token-resolved|'Stirling - Olympus' = WSP Olympus aftershave, wrong maker token — RESOLVED]]
- [[aliases/author-pattern-proof-the-scent-token-is-deliberate-and-the-maker-token-is-the|Author-pattern proof the scent token is deliberate and the maker token is the slip]]
- [[aliases/catalog-action|Catalog action]]
- [[aliases/shared-scent-name-guard|Shared scent-name guard]]
- [[aliases/new-narrow-lead-c4-narrow-358-stirling-tangerine-retirement|NEW NARROW LEAD (c4-narrow-358) — Stirling Tangerine retirement]]
- [[aliases/dataset-count-flag|Dataset-count flag]]
- [[aliases/resolved|RESOLVED]]
- [[aliases/c4-narrow-361-resolved|(c4-narrow-361) RESOLVED]]
- [[aliases/c4-narrow-360-resolved-cdx-healthy-again-delist-bracket-not-narrowed|(c4-narrow-360) RESOLVED — CDX healthy again; delist bracket NOT narrowed]]
- [[aliases/method-notes-2|Method notes (aliases)]]
- [[aliases/new-narrow-leads-c4-narrow-364|NEW NARROW LEADS: (c4-narrow-364)]]
- [[aliases/watches-six-routine-maggard-sell-outs-only-du-dv-programmatic-diff|Watches — SIX routine Maggard sell-outs only (du→dv, programmatic diff)]]
- [[aliases/rechecks|Rechecks (aliases)]]
- [[aliases/dataset-count-flag-2|Dataset-count flag (aliases)]]
- [[aliases/evidence-note-knowledge-work-c360stirlingtangerinewayback2026-11-23-txt|Evidence note: knowledge/work/c360stirlingtangerinewayback2026-11-23.txt; snapshots knowledge/work/c360/ (3 BigCommerce]]
- [[aliases/resolved-splash-returned-with-the-soap-same-jan-2021-re-launch-catalog|RESOLVED — splash returned with the soap, same Jan 2021 re-launch [catalog]]]
- [[aliases/watches-zero-flips-dv-dw-programmatic-diff|Watches — ZERO flips (dv→dw, programmatic diff)]]
- [[aliases/rechecks-2|Rechecks (aliases 2)]]
- [[aliases/dataset-count-flag-3|Dataset-count flag (aliases 2)]]
- [[aliases/new-narrow-leads-c4-narrow-366|NEW NARROW LEADS: (c4-narrow-366)]]
- [[aliases/evidence-note-knowledge-work-c365stirlingtangerinesplash2026-11-23-txt|Evidence note: knowledge/work/c365stirlingtangerinesplash2026-11-23.txt; snapshots knowledge/work/c365/ (5 collection]]
- [[aliases/366-resolved|(366) RESOLVED]]
- [[aliases/367-resolved|(367) RESOLVED]]
- [[aliases/watches-one-flip-only-dw-dx-programmatic-diff|Watches — ONE flip only (dw→dx, programmatic diff)]]
- [[aliases/rechecks-3|Rechecks (aliases 3)]]
- [[aliases/new-narrow-leads-c4-narrow-368|NEW NARROW LEADS: (c4-narrow-368)]]
- [[aliases/evidence-note-knowledge-work-c366c367stirlinghandlesreturnwave2026-11-24-txt|Evidence note: knowledge/work/c366c367stirlinghandlesreturnwave2026-11-24.txt; snapshots knowledge/work/c366c367/ (2]]
- [[aliases/368-resolved-real-shave-soap-genuine-zero-use-absence-catalog|(368) RESOLVED — REAL shave soap, genuine zero-use absence [catalog]]]
- [[aliases/369-still-open|(369) STILL OPEN]]
- [[aliases/370-still-open-tuscany-unscented-soap-page-capture-gaps|(370) STILL OPEN — Tuscany + Unscented soap-page capture gaps]]
- [[aliases/watches-zero-flips-dx-dy-programmatic-diff|Watches — ZERO flips (dx→dy, programmatic diff)]]
- [[aliases/rechecks-4|Rechecks (aliases 4)]]
- [[aliases/new-narrow-leads-c4-narrow-371|NEW NARROW LEADS: (c4-narrow-371)]]
- [[aliases/evidence-note-knowledge-work-c368stirlingsweetstuff2026-11-24-txt-snapshots|Evidence note: knowledge/work/c368stirlingsweetstuff2026-11-24.txt; snapshots knowledge/work/c368/ (Sep 2020 soap]]
- [[aliases/369-resolved|(369) RESOLVED]]
- [[aliases/370-resolved-tuscany-delisted-unscented-was-a-wrong-handle-catalog|(370) RESOLVED — Tuscany delisted, Unscented was a wrong handle [catalog]]]
- [[aliases/371-resolved|(371) RESOLVED]]
- [[aliases/372-resolved|(372) RESOLVED]]
- [[aliases/watches-zero-flips-dy-dz-programmatic-diff|Watches — ZERO flips (dy→dz, programmatic diff)]]
- [[aliases/rechecks-5|Rechecks (aliases 5)]]
- [[aliases/method-notes-3|Method notes (aliases 2)]]
- [[aliases/evidence-note-knowledge-work-c369stirlinghandleswomen2026-11-24-txt-snapshots|Evidence note: knowledge/work/c369stirlinghandleswomen2026-11-24.txt; snapshots knowledge/work/c369/ (13 CDX files incl]]
- [[aliases/almost-heaven|Almost Heaven]]
- [[aliases/sweet-stuff-availability-does-not-explain-it-genuine-zero-demand|Sweet Stuff — availability does NOT explain it; genuine zero-demand]]
- [[aliases/the-four-posted-scents-share-continuous-availability-a-hook|The four posted scents share continuous availability + a hook]]
- [[aliases/watches-dz-ea-two-maggard-flips|Watches dz→ea — two Maggard flips]]
- [[aliases/rechecks-6|Rechecks (aliases 6)]]
- [[aliases/new-narrow-leads-c4-narrow-374|NEW NARROW LEADS: (c4-narrow-374)]]
- [[aliases/method-notes-4|Method notes (aliases 3)]]
- [[aliases/375-resolved|(375) RESOLVED]]
- [[aliases/376-resolved|(376) RESOLVED]]
- [[aliases/watches-one-flip-ea-eb-programmatic-diff|Watches — ONE flip (ea→eb, programmatic diff)]]
- [[aliases/rechecks-7|Rechecks (aliases 7)]]
- [[aliases/new-narrow-leads-c4-narrow-377|NEW NARROW LEADS: (c4-narrow-377)]]
- [[aliases/method-notes-5|Method notes (aliases 4)]]
- [[aliases/evidence-note-knowledge-work-c375stirlingssmaggardahbc2026-11-24-txt-snapshots|Evidence note: knowledge/work/c375stirlingssmaggardahbc2026-11-24.txt; snapshots knowledge/work/c375/ (2 CDX controls +]]
- [[aliases/stirling-migration-date|Stirling migration date]]
- [[aliases/almost-heaven-scent-notes-harvested-catalog|Almost Heaven scent notes — HARVESTED [catalog]]]
- [[aliases/watches-three-maggard-sell-outs-only-eb-ec-programmatic-diff|Watches — THREE Maggard sell-outs only (eb→ec, programmatic diff)]]
- [[aliases/rechecks-8|Rechecks (aliases 8)]]
- [[aliases/dataset-count-flag-4|Dataset-count flag (aliases 3)]]
- [[aliases/new-narrow-leads-c4-narrow-380|NEW NARROW LEADS: (c4-narrow-380)]]
- [[aliases/382-resolved|(382) RESOLVED]]
- [[aliases/watches|Watches (aliases)]]
- [[aliases/rechecks-9|Rechecks (aliases 9)]]
- [[aliases/new-narrow-leads-c4-narrow-383|NEW NARROW LEADS: (c4-narrow-383)]]
- [[aliases/evidence-note-knowledge-work-c382stirlingspikes2026-11-24-txt-snapshots|Evidence note: knowledge/work/c382stirlingspikes2026-11-24.txt; snapshots]]
- [[aliases/384-resolved|(384) RESOLVED]]
- [[aliases/383-resolved|(383) RESOLVED]]
- [[aliases/watches-2|Watches (aliases 2)]]
- [[aliases/rechecks-10|Rechecks (aliases 10)]]
- [[aliases/new-narrow-lead-c4-narrow-385|NEW NARROW LEAD: (c4-narrow-385)]]
- [[aliases/evidence-note-knowledge-work-c384stirlingbeardoilc383cg2026-11-24-txt-watch|Evidence note: knowledge/work/c384stirlingbeardoilc383cg2026-11-24.txt; watch fetch script]]
- [[aliases/380-resolved-bigcommerce-death-date-pinned-correction-to-377-catalog|(380) RESOLVED — BigCommerce death date pinned; CORRECTION to (377) [catalog]]]
- [[aliases/381-resolved|(381) RESOLVED]]
- [[aliases/publishedat-caveat-new-catalog|PUBLISHEDAT CAVEAT (new, [catalog])]]
- [[aliases/watches-two-routine-sell-outs-only-ef-eg-programmatic-diff|Watches — TWO routine sell-outs only (ef→eg, programmatic diff)]]
- [[aliases/rechecks-11|Rechecks (aliases 11)]]
- [[aliases/dataset-count-flag-5|Dataset-count flag (aliases 4)]]
- [[aliases/new-narrow-leads-c4-narrow-386|NEW NARROW LEADS: (c4-narrow-386)]]
- [[aliases/evidence-note-knowledge-work-c380c381stirlingmigration3812026-11-24-txt|Evidence note: knowledge/work/c380c381stirlingmigration3812026-11-24.txt; snapshots knowledge/work/c380/ (CDX files + 3]]
- [[aliases/386-resolved|(386) RESOLVED]]
- [[aliases/387-resolved-as-a-correction|(387) RESOLVED as a CORRECTION]]
- [[aliases/watches-one-restock-only-eg-eh-programmatic-diff|Watches — ONE restock only (eg→eh, programmatic diff)]]
- [[aliases/rechecks-12|Rechecks (aliases 12)]]
- [[aliases/dataset-count-flag-resync-live-verified-mid-run|DATASET-COUNT FLAG — resync live-verified mid-run]]
- [[aliases/notes-mining-slice-2026-11-23|Notes-mining slice ≥ 2026-11-23]]
- [[aliases/new-narrow-leads-c4-narrow-388|NEW NARROW LEADS: (c4-narrow-388)]]
- [[aliases/method-notes-6|Method notes (aliases 5)]]
- [[aliases/388-resolved-as-negative|(388) RESOLVED as NEGATIVE]]
- [[aliases/389-rechecked-still-open-no-new-evidence|(389) RECHECKED — STILL OPEN, no new evidence]]
- [[aliases/watches-zero-flips-eh-ei-programmatic-diff|Watches — ZERO flips (eh→ei, programmatic diff)]]
- [[aliases/rechecks-13|Rechecks (aliases 13)]]
- [[aliases/dataset|DATASET (aliases)]]
- [[aliases/notes-mining-slice-2026-11-23-2|Notes-mining slice ≥ 2026-11-23 (aliases)]]
- [[aliases/new-narrow-lead-c4-narrow-390|NEW NARROW LEAD: (c4-narrow-390)]]
- [[aliases/method-notes-7|Method notes (aliases 6)]]
- [[aliases/390-resolved|(390) RESOLVED]]
- [[aliases/389-rechecked-still-open|(389) RECHECKED — STILL OPEN (aliases)]]
- [[aliases/watches-partial-this-run-waf-wall-see-method-notes|Watches — PARTIAL this run (WAF wall; see method notes)]]
- [[aliases/rechecks-14|Rechecks (aliases 14)]]
- [[aliases/dataset-2|DATASET (aliases 2)]]
- [[aliases/notes-mining-slice-2026-11-23-3|Notes-mining slice ≥ 2026-11-23 (aliases 2)]]
- [[aliases/new-narrow-leads-c4-narrow-391|NEW NARROW LEADS: (c4-narrow-391)]]
- [[aliases/method-notes-8|Method notes (aliases 7)]]
- [[aliases/evidence-note-knowledge-work-c390stirlingoilcollapse2026-11-24-txt-census|Evidence note: knowledge/work/c390stirlingoilcollapse2026-11-24.txt; census knowledge/work/c390stirlingbrandwide.py]]
- [[aliases/stirling-oil|Stirling oil (aliases)]]
- [[aliases/chicago-grooming|Chicago Grooming (aliases)]]
- [[aliases/black-ship-synthetic-brush|Black Ship synthetic brush (aliases)]]
- [[aliases/c4-narrow-392-waf-wall|(c4-narrow-392) WAF wall]]
- [[aliases/stirling-balm-oil-price-change-timing-389-still-open|Stirling balm/oil price-change timing (389) — STILL OPEN (aliases)]]
- [[aliases/c4-narrow-359-black-ship-endgame-watch-third-new-product-tonight-catalog|(c4-narrow-359) Black Ship endgame watch — THIRD NEW PRODUCT TONIGHT [catalog] (aliases)]]
- [[aliases/chatillon-lux-parfums-wind-down-watch-e-no-change-this-run|Chatillon Lux Parfums wind-down watch (e) — NO CHANGE this run (aliases)]]
- [[aliases/watches-full-fetch-restored-ej-ek-na-maggard-tbs-are-ei-ek-no-ej-data|Watches — FULL FETCH RESTORED (ej→ek; NA/Maggard/TBS are ei→ek, no ej data)]]
- [[aliases/rechecks-15|Rechecks (aliases 15)]]
- [[aliases/dataset-3|DATASET (aliases 3)]]
- [[aliases/notes-mining-slice-2026-11-23-4|Notes-mining slice ≥ 2026-11-23 (aliases 3)]]
- [[aliases/new-narrow-lead-c4-narrow-394|NEW NARROW LEAD: (c4-narrow-394)]]
- [[aliases/method-notes-9|Method notes (aliases 8)]]
- [[aliases/evidence-note-knowledge-work-c391pirhooilc385cgc393blackship2026-11-25-txt|Evidence note: knowledge/work/c391pirhooilc385cgc393blackship2026-11-25.txt; census knowledge/work/c391pirhooil.py (+]]
- [[aliases/stirling-tangerine-splash-return-pin-tightened-catalog|Stirling Tangerine splash — return pin tightened [catalog]]]
- [[aliases/c4-narrow-394-correction|(c4-narrow-394) CORRECTION]]
- [[aliases/evidence-note-knowledge-work|Evidence note: knowledge/work/c364c365c394stirlingmigrationtangerineblackship2026-11-25.txt]]
- [[aliases/figaro-monsieur-tfs-made-established-catalog|Figaro Monsieur = TFS-made, ESTABLISHED [catalog]]]
- [[aliases/two-figaro-rule-catalog|TWO-FIGARO RULE [catalog]]]
- [[aliases/matador-ambiguity-warning-catalog|MATADOR AMBIGUITY WARNING [catalog] (aliases)]]
- [[aliases/barbiere-di-figaro-bdf-figaro-monsieur-catalog|Barbiere di Figaro (BdF) ≠ Figaro Monsieur [catalog]]]
- [[aliases/misspelling-naming-notes|Misspelling/naming notes]]
- [[aliases/figaro-brand-group-one-group-catalog|Figaro brand group = ONE group [catalog]]]
- [[aliases/two-figaros-italian-vs-hungarian-never-fold-across-catalog|TWO FIGAROS — ITALIAN vs HUNGARIAN, never fold across [catalog]]]
- [[aliases/figaro-as-gel-edt-lotion-resolved-408-catalog|"Figaro AS Gel EDT Lotion" RESOLVED (408) [catalog]]]
- [[aliases/fitness-for-men-fitness-for-man-partially-resolved-406-catalog|"Fitness for Men" / "Fitness for Man" PARTIALLY RESOLVED (406) [catalog]]]
- [[aliases/razorock-classic-fold-rule-catalog|RazoRock Classic fold rule [catalog]]]
- [[aliases/bluice-catalog|Bluice [catalog]]]
- [[aliases/barbiere-di-figaro-bdf-figaro-monsieur-catalog-2|Barbiere di Figaro (BdF) ≠ Figaro Monsieur [catalog] (aliases)]]
- [[aliases/correction-italian-fern-is-tfs-never-bdf-catalog|CORRECTION — "Italian Fern" is TFS, never BdF [catalog]]]
- [[aliases/distinto-catalog|Distinto [catalog]]]
- [[aliases/mil-mil-76-mirato-catalog|Mil Mil 76 ↔ Mirato [catalog]]]
- [[aliases/figaro-as-gel-lotion-manufacture-lead-do-not-split-catalog|Figaro AS Gel Lotion manufacture — LEAD, do not split [catalog]]]
- [[aliases/411-elberel-biochimica-2004-still-single-source-catalog|(411) Elberel → Biochimica 2004 — still single-source [catalog]]]
- [[aliases/mirato-founding-year-do-not-cite-catalog|Mirato founding year — DO NOT CITE [catalog]]]
- [[aliases/arancio-amaro-cannella-e-arancio-amaro-catalog|"Arancio Amaro" = Cannella e Arancio Amaro [catalog]]]
- [[aliases/freschezza-polare-confirmed-catalog|Freschezza Polare confirmed [catalog]]]
- [[aliases/black-ship-bowls-dataset-strings-catalog|Black Ship bowls — dataset strings [catalog]]]
- [[aliases/tfs-cannella-jar-label-narrowed-not-settled-catalog|TFS Cannella jar label — NARROWED, not settled [catalog]]]
- [[aliases/2017-whollykaw-tfs-arancio-amaro-mis-routed-validator-fix-owed-catalog|2017 whollykaw "TFS Arancio Amaro" — MIS-ROUTED, validator fix owed [catalog]]]
- [[aliases/forte-version-suffix-not-a-line-catalog|"Forte" = version suffix, not a line [catalog]]]
- [[aliases/cannella-e-dropped-at-the-forte-relaunch-catalog|"Cannella e" dropped at the Forte relaunch [catalog]]]
- [[aliases/linea-intenso-originale-vs-linea-intenso-nuovo-catalog|"Linea Intenso Originale" vs "Linea Intenso Nuovo" [catalog]]]
- [[aliases/correction-catalog|CORRECTION [catalog] (aliases)]]
- [[aliases/nuovo-bn-soap-title-trap-catalog|Nuovo BN soap title trap [catalog]]]
- [[aliases/nuovo-dataset-scope-catalog|Nuovo dataset scope [catalog]]]
- [[aliases/linea-intenso-plus-vs-linea-intenso-integrale-catalog|"Linea Intenso Plus" vs "Linea Intenso Integrale" [catalog]]]
- [[aliases/mattino-pomeriggio-sera-catalog|Mattino / Pomeriggio / Sera [catalog]]]
- [[aliases/torino-forti-sensazioni-catalog|"Torino Forti Sensazioni" [catalog]]]
- [[aliases/one-shot-catalog|"One Shot" [catalog]]]
- [[aliases/mattino-correction-catalog|Mattino — CORRECTION [catalog]]]
- [[aliases/rasozero-red-barbacco-lead-author-scoped-catalog|"Rasozero Red" → Barbacco (LEAD, author-scoped) [catalog]]]
- [[aliases/rasozero-function-variant-names-catalog|Rasozero function-variant names [catalog]]]
- [[aliases/razozero-agrumella-razorock-agrumella-lead-catalog|"Razozero agrumella" / "Razorock agrumella" (LEAD) [catalog]]]
- [[aliases/rasozero-spittero-catalog|"Rasozero 'Spittero'" [catalog]]]
- [[aliases/traditional-almond-ciotola-rossa-catalog|"Traditional Almond" = Ciotola Rossa [catalog]]]
- [[aliases/tfs-80-catalog|"TFS 80" [catalog]]]
- [[aliases/barbacco-dataset-scope-catalog|Barbacco dataset scope [catalog]]]
- [[aliases/barba-color-scents-catalog|Barba color scents [catalog]]]
- [[aliases/soap-opera-credenal-calypso-catalog|Soap Opera / Credenal / Calypso [catalog]]]
- [[aliases/yolo-kathmandu-catalog|YOLO / Kathmandu [catalog]]]
- [[aliases/tfs-mastro-miche|"TFS Mastro Miche"]]
- [[aliases/bare-mastro-miche-soap-strings|Bare "Mastro Miche" soap strings]]
- [[aliases/spellings-mastro-miche-tesc-mastro-mich-b-and-b-accent-same-brand|Spellings: "Mastro Miche" (TESC) = "Mastro Michè" (B&B accent) = same brand]]
- [[aliases/false-positives-on-the-substring-mastro-karve-ischiapp-frankenrazor-and-mastro|FALSE POSITIVES on the substring: "Mastro Karve" (IschiaPP Frankenrazor) and "Mastro Livi" (razor/brush) are NOT Mastro]]
- [[aliases/mastro-mich-revisited-rive-gauche-shaving-stick-b-and-b-666073-revisited-is|"Mastro Michè Revisited Rive Gauche Shaving Stick" (B&B 666073): "Revisited" is likely the poster's wording, not a line]]
- [[aliases/figaro-tfs-made-still-a-lead-strengthened-catalog|Figaro = TFS-made — STILL A LEAD, strengthened [catalog]]]
- [[aliases/tfs-figaro-strings-lead-grade-fold-catalog|"TFS Figaro" strings — LEAD-grade fold [catalog]]]
- [[aliases/personaggi-trap-catalog|Personaggi trap [catalog]]]
- [[aliases/tfs-75th-witch-hazel-and-oak-entry-owed-catalog|TFS 75th Witch Hazel & Oak — entry owed [catalog]]]
- [[aliases/founding-year-ripple-catalog|Founding-year ripple [catalog]]]
- [[aliases/tfs-80th-anniversary-aftershave-entry-owed-catalog|TFS 80th Anniversary aftershave — entry owed [catalog]]]
- [[aliases/tfs-80th-soap-launch-june-2025-catalog|TFS 80th soap — launch June 2025 [catalog]]]
- [[aliases/retailer-copy-caution-catalog|Retailer-copy caution [catalog]]]
- [[aliases/tfs-80th-anniversary-aftershave-scent-pyramid-settled-catalog|TFS 80th Anniversary aftershave — scent pyramid SETTLED [catalog]]]
- [[aliases/tfs-80th-aftershave-catalog|TFS 80th aftershave [catalog]]]
- [[aliases/tfs-75th-anniversary-witch-hazel-and-oak-aftershave-catalog|TFS 75th Anniversary Witch Hazel & Oak aftershave [catalog]]]
- [[aliases/tfs-witch-hazel-catalog|"TFS Witch Hazel" [catalog]]]
- [[aliases/vecchia-torino-by-tcheon-fung-sing|"Vecchia Torino by Tcheon Fung Sing"]]
- [[aliases/tfs-red-tfs-almond-tfs-original-catalog|"TFS Red" / "TFS Almond" / "TFS original" [catalog]]]
- [[aliases/tfs-dopobarba-80-anniversario-catalog|"TFS dopobarba 80 anniversario" [catalog]]]
- [[aliases/tfs-almond|"TFS Almond"]]
- [[aliases/tcheon-fung-sing-tfs-red|"Tcheon Fung Sing - TFS Red"]]
- [[aliases/tfs-witch-hazel-tcheon-fung-sing-witch-hazel-catalog|"TFS Witch Hazel" / "Tcheon Fung Sing - Witch Hazel" [catalog]]]
- [[aliases/soap-opera-credental-catalog|"Soap Opera Credental" [catalog]]]
- [[aliases/goron-spice-lead-catalog|"Goron Spice" (LEAD) [catalog]]]
- [[aliases/vecchia-torino-edt-vs-edp-catalog|Vecchia Torino EdT vs EdP [catalog]]]
- [[aliases/goron-spice-stirling-maggard-meetup-2026-scent-established-catalog|"Goron Spice" = Stirling Maggard Meetup 2026 scent (established) [catalog]]]
- [[aliases/format-note-catalog|Format note [catalog]]]
- [[aliases/aftershave-caveat-catalog|Aftershave caveat [catalog]]]
- [[aliases/name-traps-catalog-established-maker-pages-live-2026-12-02|Name traps [catalog] (established, maker pages live 2026-12-02)]]
- [[aliases/478-b-and-m-storefront-not-returned-catalog|(478) B&M storefront NOT returned [catalog] (aliases)]]
- [[aliases/374-resolved-as-a-scent-watch-catalog-established-dataset-census-2026-12-03-242|(374) RESOLVED as a scent watch [catalog] (established, dataset census 2026-12-03, 242,242 rows/max 2026-12-01)]]
- [[aliases/notes-mining-2026-12-01|Notes-mining >=2026-12-01]]
- [[aliases/new-leads-3|New leads (aliases 3)]]
- [[aliases/515-narrowed-not-resolved-catalog-lead|(515) narrowed, NOT resolved [catalog] (lead)]]
- [[aliases/507-rechecked|(507) rechecked]]
- [[aliases/new-leads-4|New leads (aliases 4)]]
- [[aliases/toque-and-toucan-caprificus-catalog-lead-single-author|Toque and Toucan Caprificus [catalog] (lead, single-author)]]
- [[aliases/468-credental-launch-year-catalog-lead-narrowed|(468) Credental launch year [catalog] (lead, narrowed)]]
- [[aliases/dataset-catalog|Dataset [catalog]]]
- [[aliases/name-collision-established|Name collision (established)]]
- [[aliases/name-collision-established-2|Name collision (established) (aliases)]]
- [[aliases/misspelling-established-dataset|Misspelling (established, dataset)]]
- [[aliases/lssc-little-sugar-soap-co-established-dataset|LSSC = Little Sugar Soap Co. (established, dataset)]]
- [[aliases/form-descriptors-not-products-established|Form descriptors, not products (established)]]
- [[aliases/barbershop-beta-warning-established|Barbershop beta warning (established)]]
- [[aliases/bare-name-resolution-established|Bare-name resolution (established)]]
- [[aliases/misspelling-established-dataset-2|Misspelling (established, dataset) (aliases)]]
- [[aliases/brand-name-variants-established|Brand-name variants (established)]]
- [[aliases/form-descriptors-not-products-established-2|Form descriptors, not products (established) (aliases)]]
- [[aliases/bismarck-2-bismarck-established|"Bismarck 2" = "Bismarck" (established)]]
- [[aliases/measured-width-trap-established|Measured-width trap (established)]]
- [[aliases/bare-bismarck-ambiguity-warning-catalog|Bare "Bismarck" ambiguity warning [catalog]]]
- [[aliases/misspelling-lead|Misspelling (lead)]]
- [[aliases/bay-rum-citrus-bay-rum-catalog-established-learned-2026-12-05|Bay Rum ≠ Citrus Bay Rum [catalog] — established, learned 2026-12-05]]
- [[aliases/brand-name-variants-catalog-established|Brand-name variants [catalog] — established]]
- [[aliases/brand-name-variants-catalog-established-learned-2026-12-05|Brand-name variants [catalog] — established, learned 2026-12-05]]
- [[aliases/nirvana-collision-catalog-established-lead|Nirvana collision [catalog] — established/lead]]
- [[aliases/dark-man-darkman-catalog-established|Dark Man = DARKMAN [catalog] — established]]
- [[aliases/parentheses-are-part-of-the-name-catalog-established|Parentheses are part of the name [catalog] — established]]
- [[aliases/misspellings-variants-catalog-established-dataset|Misspellings/variants [catalog] — established (dataset)]]
- [[aliases/brand-name-variants-catalog-established-learned-2026-12-05-2|Brand-name variants [catalog] — established, learned 2026-12-05 (aliases)]]
- [[aliases/ole-fife-old-fife-as-typed-same-product-catalog|Ole Fife ≠ Old Fife as typed, same product [catalog]]]
- [[aliases/pink-floyd-collision-warning-catalog-established|Pink Floyd collision warning [catalog] — established]]
- [[aliases/kusafiri-capitalization-catalog-established|KuSaFiRi capitalization [catalog] — established]]
- [[aliases/grand-valley-vetiver-vetiver-catalog-established-learned-2026-12-05|Grand Valley Vetiver = Vetiver [catalog] — established, learned 2026-12-05]]
- [[aliases/collision-warning-catalog-established|Collision warning [catalog] — established]]
- [[aliases/brand-form-variants-catalog-established-dataset-catalog|Brand-form variants [catalog] — established (dataset/catalog)]]
- [[aliases/scent-name-spellings-catalog-established|Scent-name spellings [catalog] — established]]
- [[aliases/nord-razors-freyja-nord-razors-freyja-catalog|"Nord Razors Freyja" / "Nord Razors - Freyja" [catalog]]]
- [[aliases/spelling-trap-lead|Spelling trap — lead]]
- [[aliases/uruknet-urkunet-catalog-established-learned-2026-12-05|"Uruknet" = Urkunet [catalog] — established, learned 2026-12-05]]
- [[aliases/edition-naming-catalog-established-maker-2026|Edition naming [catalog] — established (maker, 2026)]]
- [[aliases/brand-forms-catalog-established-learned-2026-12-05|Brand forms [catalog] — established, learned 2026-12-05]]
- [[aliases/english-translation-aliases-catalog-lead-learned-2026-12-05|English-translation aliases [catalog] — lead, learned 2026-12-05]]
- [[aliases/base-descriptors-catalog-established|Base descriptors [catalog] — established]]
- [[aliases/iberian-shave-catalog-established-trap|Iberian Shave [catalog] — established trap]]
- [[aliases/brand-forms-catalog-established-learned-2026-12-05-2|Brand forms [catalog] — established, learned 2026-12-05 (aliases)]]
- [[aliases/form-warning-catalog-established|Form warning [catalog] — established]]
- [[aliases/the-end-catalog-established|The End [catalog] — established]]
- [[aliases/la-faulx-not-le-faulx-catalog-established-learned-2026-12-05|La Faulx, not Le Faulx [catalog] — established, learned 2026-12-05]]
- [[aliases/num-ro-7-forms-catalog-established|Numéro 7 forms [catalog] — established]]
- [[aliases/brand-forms-catalog-established-learned-2026-12-06|Brand forms [catalog] — established, learned 2026-12-06]]
- [[aliases/tinat-catalog-established|TINAT [catalog] — established]]
- [[aliases/caravaggio-catalog-established|Caravaggio [catalog] — established]]
- [[aliases/pun-near-miss-names-catalog-established-existence-lead-details|Pun/near-miss names [catalog] — established existence, lead details]]
- [[aliases/shave-soap-vs-bar-soap-catalog-established-learned-2026-12-06|Shave soap vs bar soap [catalog] — established, learned 2026-12-06]]
- [[aliases/balm-strings-catalog-established|Balm strings [catalog] — established]]
- [[aliases/brand-model-forms-catalog-established-learned-2026-12-06|Brand/model forms [catalog] — established, learned 2026-12-06]]
- [[aliases/era-decides-the-model-catalog-established-learned-2026-12-06|Era decides the model [catalog] — established, learned 2026-12-06]]
- [[aliases/bare-mj-collision-catalog-established|Bare "MJ" collision [catalog] — established]]
- [[aliases/kopparkant-vs-kopperkant|Kopparkant vs Kopperkant]]
- [[aliases/bare-apex-ambiguity|Bare "Apex" ambiguity]]
- [[aliases/bare-atelier|Bare "Atelier"]]
- [[aliases/anbbas-forms-catalog-established-learned-2026-12-06|Anbbas forms [catalog] — established, learned 2026-12-06]]
- [[aliases/arga-nove-arganove-catalog-established-identity-single-dataset-row|Arga Nove = Arganove [catalog] — established identity, single dataset row]]
- [[aliases/mmgp-expansion-catalog-established-learned-2026-12-06|MMGP expansion [catalog] — established, learned 2026-12-06]]
- [[aliases/orange-county-orange-county-darling-catalog-established|"Orange County" = Orange County Darling [catalog] — established]]
- [[aliases/norse-spice-is-asgaard-casino-line-catalog-established|Norse Spice is Asgaard Casino line [catalog] — established]]
- [[aliases/cresta-run-to-catch-a-fox-catalog-lead|Cresta Run / To Catch a Fox [catalog] — lead]]
- [[aliases/murray-collisions-catalog-established|Murray collisions [catalog] — established]]
- [[aliases/forms-catalog-established-learned-2026-12-06|Forms [catalog] — established, learned 2026-12-06]]
- [[aliases/citrus-ceder-vs-cedar-catalog-established|Citrus Ceder vs Cedar [catalog] — established]]
- [[aliases/bay-rum-crisp-bay-rum-catalog-established|"Bay Rum" = Crisp Bay Rum [catalog] — established]]
- [[aliases/smokin-vs-smoky-catalog-lead|Smokin' vs Smoky [catalog] — lead]]
- [[aliases/bonsai-desperado-sample-catalog-established-from-dataset|Bonsai! / Desperado Sample [catalog] — established from dataset]]
- [[aliases/wax-and-soapy-water-catalog-lead|Wax and Soapy Water [catalog] — lead]]
- [[aliases/brand-forms-catalog-established-learned-2026-12-06-2|Brand forms [catalog] — established, learned 2026-12-06 (aliases)]]
- [[aliases/coeur-de-vetiver-spellings-catalog-established-from-dataset|Coeur de Vetiver spellings [catalog] — established from dataset]]
- [[aliases/triple-milled-puck-descriptors-catalog|"(triple milled)" / "Puck" descriptors [catalog]]]
- [[aliases/la-poire-fran-aise-catalog|La Poire Française [catalog]]]
- [[aliases/brand-forms-catalog-established-learned-2026-12-06-3|Brand forms [catalog] — established, learned 2026-12-06 (aliases 2)]]
- [[aliases/material-suffixes-catalog-established|Material suffixes [catalog] — established]]
- [[aliases/bare-model-names-catalog|Bare model names [catalog]]]
- [[aliases/catalog-split-catalog-established|Catalog split [catalog] — established]]
- [[aliases/alpha-collisions-catalog-established-learned-2026-12-06|"Alpha" collisions [catalog] — established, learned 2026-12-06]]
- [[aliases/outlaw-is-both-razor-and-brush-catalog-established|Outlaw is both razor and brush [catalog] — established]]
- [[aliases/futura-traps-catalog-lead|Futura traps [catalog] — lead]]
- [[aliases/brand-form-variants-catalog-established|Brand-form variants [catalog] — established]]
- [[aliases/singular-vs-plural-catalog-established-learned-2026-12-07|Singular vs plural [catalog] — established, learned 2026-12-07]]
- [[aliases/shaving-revolution-same-maker-hardware-label-catalog-established|Shaving Revolution = same maker, hardware label [catalog] — established]]
- [[aliases/soap-forms-catalog-established-lead|Soap forms [catalog] — established/lead]]
- [[aliases/beard-wash-in-preshave-catalog-established|Beard wash in preshave [catalog] — established]]
- [[aliases/misspellings-nicknames-catalog|Misspellings/nicknames [catalog]]]
- [[aliases/two-unrelated-gatsbys-catalog-established-learned-2026-12-07|Two unrelated Gatsbys [catalog] — established, learned 2026-12-07]]
- [[aliases/catalog-split-catalog-established-2|Catalog split [catalog] — established (aliases)]]
- [[aliases/gatsby-after-shave-water-catalog-established-learned-2026-12-13|Gatsby After Shave Water [catalog] — established, learned 2026-12-13 (aliases)]]
- [[aliases/mandom-after-shave-lotion-catalog-established-learned-2026-12-13|Mandom After Shave Lotion [catalog] — established, learned 2026-12-13]]
- [[aliases/bare-renew-lotion-catalog-lead-attribution-established-product|Bare "Renew Lotion" [catalog] — lead attribution, established product]]
- [[aliases/renew-collisions-never-fold-catalog-established|Renew collisions, never fold [catalog] — established]]
- [[aliases/generic-cluster-swallow-catalog-established|Generic-cluster swallow [catalog] — established]]
- [[aliases/hssc-highland-springs-soap-co-catalog-established|HSSC = Highland Springs Soap Co. [catalog] — established]]
- [[aliases/eclipse-forms-catalog-established|Eclipse forms [catalog] — established]]
- [[aliases/brand-forms-catalog-established-learned-2026-12-07|Brand forms [catalog] — established, learned 2026-12-07]]
- [[aliases/charcoal-lavender-forms-catalog-established|Charcoal Lavender forms [catalog] — established]]
- [[aliases/eucalyptus-and-tea-tree-vs-eucalyptea-catalog-lead|Eucalyptus & Tea Tree vs Eucalyptea [catalog] — lead]]
- [[aliases/blue-turtle-vs-tortuga-azul-congelada-catalog-lead|Blue Turtle vs Tortuga azul congelada [catalog] — lead]]
- [[aliases/martinis-in-the-forest-catalog-established-as-attested-string-only|Martinis In The Forest [catalog] — established as attested string only]]
- [[aliases/m3teorite-spelling-catalog-established-learned-2026-12-07|M3teorite spelling [catalog] — established, learned 2026-12-07]]
- [[aliases/adjustable-m3teorite-catalog-established|Adjustable ≠ M3teorite [catalog] — established]]
- [[aliases/plate-language-catalog-established|Plate language [catalog] — established]]
- [[aliases/ac-label-abbreviation-catalog-established-learned-2026-12-07|'AC' label abbreviation [catalog] — established, learned 2026-12-07]]
- [[aliases/misspellings-catalog-established|Misspellings [catalog] — established]]
- [[aliases/rum-runner-collision-catalog-established|Rum Runner collision [catalog] — established]]
- [[aliases/reserve-stock-fresh-cut-timber-catalog|Reserve Stock / Fresh Cut Timber [catalog]]]
- [[aliases/fragrance-field-pink-peppercorn-catalog-lead|Fragrance-field Pink Peppercorn [catalog] — lead]]
- [[aliases/bare-paragon-catalog-established-learned-2026-12-07|Bare "Paragon" [catalog] — established, learned 2026-12-07]]
- [[aliases/knot-style-names-catalog-established|Knot-style names [catalog] — established]]
- [[aliases/loose-knot-strings-catalog-established|Loose-knot strings [catalog] — established]]
- [[aliases/ale-alejo-alejandro-balbis-catalog-established-learned-2026-12-07|Ale = Alejo = Alejandro Balbis [catalog] — established, learned 2026-12-07]]
- [[aliases/bracket-use-counts-catalog-established|Bracket use-counts [catalog] — established]]
- [[aliases/composite-halves-catalog-established|Composite halves [catalog] — established]]
- [[aliases/valentini-valentino-valente-catalog-established-learned-2026-12-07|Valentini ≠ Valentino/Valente [catalog] — established, learned 2026-12-07]]
- [[aliases/bull-nose-catalog-lead|Bull Nose [catalog] — lead]]
- [[aliases/roman-kamlash-raido-star-raido-star-blades-raido-razors-catalog|Roman Kamlash = Raido Star = Raido Star Blades = Raido Razors [catalog]]]
- [[aliases/loan-use-annotations-catalog-established|Loan/use annotations [catalog] — established]]
- [[aliases/mm24-catalog-established-learned-2026-12-07|MM24 [catalog] — established, learned 2026-12-07]]
- [[aliases/opus-brushworks-opus-brush-co-opus-brush-works-bare-opus-brush-field-catalog|Opus Brushworks = Opus Brush Co = Opus Brush Works = bare Opus (brush field) [catalog]]]
- [[aliases/botti-boti-catalog-lead|Botti = Boti [catalog] — lead]]
- [[aliases/parfvm-parfvm-shopee-ph-catalog-lead-learned-2026-12-08|Parfvm = PARFVM (Shopee PH) [catalog] — lead, learned 2026-12-08]]
- [[aliases/parfvm-natvm-parfvm-catalog-established|PARFVM ≠ NATVM PARFVM [catalog] — established]]
- [[aliases/link-trap-catalog-established|Link trap [catalog] — established]]
- [[aliases/lustray-clubman-lustray-pinaud-lustray-catalog|Lustray = Clubman Lustray = Pinaud Lustray [catalog]]]
- [[aliases/blue-spice-spice-catalog-established|Blue Spice ≠ Spice [catalog] — established]]
- [[aliases/flydear-flydear-fly-dear-catalog-established-learned-2026-12-08|FlyDear = Flydear = Fly Dear [catalog] — established, learned 2026-12-08]]
- [[aliases/flydear-flying-eagle-catalog-established|FlyDear ≠ Flying Eagle [catalog] — established]]
- [[aliases/rhinoceros-xr-rhinoceros-a77-catalog-lead|Rhinoceros XR ≠ Rhinoceros A77 [catalog] — lead]]
- [[aliases/green-goblin-is-two-unrelated-products-catalog|Green Goblin is two unrelated products [catalog]]]
- [[aliases/hellbent-cherry-contains-no-cherry-catalog-established-learned-2026-12-08|Hellbent Cherry contains no cherry [catalog] — established, learned 2026-12-08]]
- [[aliases/the-is-part-of-several-scent-names-catalog-established|"The" is part of several scent names [catalog] — established]]
- [[aliases/croap-splash-aftershave-suffixes-are-form-tags-catalog-established|Croap/Splash/Aftershave suffixes are form tags [catalog] — established]]
- [[aliases/kepkinh-kerkinh-kerkini-catalog-established-learned-2026-12-08|KEPKINH = KERKINH = Kerkini [catalog] — established, learned 2026-12-08]]
- [[aliases/frosty-lemon-s-forms-catalog-established|Frosty Lemon(s) forms [catalog] — established]]
- [[aliases/greek-mythology-scent-collision-warning-catalog-established|Greek-mythology scent collision warning [catalog] — established]]
- [[aliases/traps-catalog-established-learned-2026-12-08|Traps [catalog] — established, learned 2026-12-08]]
- [[aliases/flag-and-sail-flag-and-sail-catalog-established-learned-2026-12-08|Flag & Sail = Flag and Sail [catalog] — established, learned 2026-12-08]]
- [[aliases/huntley-huntlee-catalog-lead|Huntley ≠ Huntlee [catalog] — lead]]
- [[aliases/bare-flag-and-sail-is-variant-ambiguous-catalog-lead|Bare Flag & Sail is variant-ambiguous [catalog] — lead]]
- [[aliases/rk-stainless-steel-henson|RK Stainless Steel (Henson)]]
- [[aliases/ccc|CCC]]
- [[aliases/translucent-ark-soft-ark-trans-ark|Translucent ARK / Soft ARK / Trans ARK]]
- [[aliases/siliski-soaps-catalog-established-learned-2026-12-08|Siliski Soaps [catalog] — established, learned 2026-12-08]]
- [[aliases/collab-order-flips-catalog-established-learned-2026-12-09|Collab order flips [catalog] — established, learned 2026-12-09]]
- [[aliases/bar-soap-shave-soap-catalog-established|Bar soap ≠ shave soap [catalog] — established]]
- [[aliases/wafflecone-catalog-established|Wafflecone [catalog] — established]]
- [[aliases/olfactif-olfactive-maher-olfactive-catalog|Olfactif ≠ Olfactive ≠ Maher Olfactive [catalog]]]
- [[aliases/sentier-vs-sentiers-des-pins-catalog-lead-learned-2026-12-09|Sentier vs Sentiers des Pins [catalog] — lead, learned 2026-12-09]]
- [[aliases/form-annotation-splits-catalog-established|Form/annotation splits [catalog] — established]]
- [[aliases/typed-forms-catalog-established-learned-2026-12-09|Typed forms [catalog] — established, learned 2026-12-09]]
- [[aliases/knot-name-traps-catalog-established|Knot-name traps [catalog] — established]]
- [[aliases/edge-by-griffiths-is-honing-credit-not-a-blade-catalog|"Edge By Griffiths" is honing credit, not a blade [catalog]]]
- [[aliases/griffith-traps-catalog|Griffith traps [catalog]]]
- [[aliases/bbs-is-three-unrelated-things-catalog-established-learned-2026-12-09|BBS is three unrelated things [catalog] — established, learned 2026-12-09]]
- [[aliases/brand-variant-spellings-catalog-established|Brand-variant spellings [catalog] — established]]
- [[aliases/holy-gail-holy-grail-catalog-established|Holy Gail = Holy Grail [catalog] — established]]
- [[aliases/wd-the-dog-catalog-established-learned-2026-12-09|WD / "the Dog" [catalog] — established, learned 2026-12-09]]
- [[aliases/provenance-maker-catalog-established|Provenance ≠ maker [catalog] — established]]
- [[aliases/oaken-labs-plural-folds-catalog-established-learned-2026-12-09|"Oaken Labs" plural folds [catalog] — established, learned 2026-12-09]]
- [[aliases/toner-alcohol-free-aftershave-strings-catalog-lead|Toner / alcohol-free aftershave strings [catalog] — lead]]
- [[aliases/before-moonrise-a-shaving-scent-yet-catalog-established-absence|Before Moonrise ≠ a shaving scent (yet) [catalog] — established absence]]
- [[aliases/brand-spellings-all-fold-catalog-established-learned-2026-12-09|Brand spellings all fold [catalog] — established, learned 2026-12-09]]
- [[aliases/dsc-ambiguity-catalog-established|DSC ambiguity [catalog] — established]]
- [[aliases/captain-captains-choice-catalog-established|Captain ≠ Captain's Choice [catalog] — established]]
- [[aliases/deity-name-renames-catalog-established-learned-2026-12-09|Deity-name renames [catalog] — established, learned 2026-12-09]]
- [[aliases/brand-spellings-fold-catalog-established|Brand spellings fold [catalog] — established]]
- [[aliases/format-tokens-catalog-lead|Format tokens [catalog] — lead]]
- [[aliases/peirce-not-pierce-catalog-established-learned-2026-12-09|Peirce, not Pierce [catalog] — established, learned 2026-12-09]]
- [[aliases/american-glide-shave-oil-american-crew-ultra-gliding-shave-oil-author-scoped|"American Glide shave oil" = American Crew Ultra Gliding Shave Oil (author-scoped) [catalog]]]
- [[aliases/shave-oil-typed-forms-fold-catalog-established|Shave-oil typed forms fold [catalog] — established]]
- [[aliases/balm-strings-are-ambiguous-catalog-lead|Balm strings are ambiguous [catalog] — lead]]
- [[aliases/brand-parse-catalog-established-learned-2026-12-09|Brand parse [catalog] — established, learned 2026-12-09]]
- [[aliases/typed-forms-fold-catalog-established|Typed forms fold [catalog] — established]]
- [[aliases/spelling-variants-fold-catalog-established-learned-2026-12-10|Spelling variants fold [catalog] — established, learned 2026-12-10]]
- [[aliases/name-number-pairs-catalog-established|Name = number pairs [catalog] — established]]
- [[aliases/brand-of-record-traps-catalog-established|Brand-of-record traps [catalog] — established]]
- [[aliases/preshave-string-catalog-established-usage|Preshave string [catalog] — established usage]]
- [[aliases/generic-string-trap-catalog-established-learned-2026-12-10|Generic-string trap [catalog] — established, learned 2026-12-10]]
- [[aliases/misspelling-catalog-established|Misspelling [catalog] — established]]
- [[aliases/brand-name-forms-catalog-lead|Brand-name forms [catalog] — lead]]
- [[aliases/brand-forms-fold-catalog-established-learned-2026-12-10|Brand forms fold [catalog] — established, learned 2026-12-10]]
- [[aliases/numbered-scents-catalog-established-usage|Numbered scents [catalog] — established usage]]
- [[aliases/collab-form-catalog-established|Collab form [catalog] — established]]
- [[aliases/brand-forms-fold-catalog-established-learned-2026-12-10-2|Brand forms fold [catalog] — established, learned 2026-12-10 (aliases)]]
- [[aliases/cream-vs-soap-catalog-established-extends-nov-2026-note|Cream vs soap [catalog] — established, extends Nov-2026 note]]
- [[aliases/amaretto-naming-catalog-established-usage-fold-lead-683|Amaretto naming [catalog] — established usage, fold lead (683)]]
- [[aliases/trade-winds-spelling-catalog-established-usage|Trade Winds spelling [catalog] — established usage]]
- [[aliases/balm-vs-splash-catalog-established-usage|Balm vs splash [catalog] — established usage]]
- [[aliases/sorrento-tobacco-leaf-catalog-lead|Sorrento / Tobacco Leaf [catalog] — lead]]
- [[aliases/spellings-fold-catalog-established-learned-2026-12-10|Spellings fold [catalog] — established, learned 2026-12-10]]
- [[aliases/thayers-concoction-is-not-a-product-catalog-established-census|"Thayer's Concoction" is NOT a product [catalog] — established census]]
- [[aliases/catalog-duplicates-catalog-established|Catalog duplicates [catalog] — established]]
- [[aliases/language-variants-catalog-established-learned-2026-12-10|Language variants [catalog] — established, learned 2026-12-10]]
- [[aliases/ambiguity-warnings-catalog-established|Ambiguity warnings [catalog] — established]]
- [[aliases/composite-contamination-catalog-established-census|Composite contamination [catalog] — established census]]
- [[aliases/brand-forms-catalog-established-census-learned-2026-12-10|Brand forms [catalog] — established census, learned 2026-12-10]]
- [[aliases/product-name-traps-catalog-established|Product-name traps [catalog] — established]]
- [[aliases/composite-contamination-catalog-established-census-2|Composite contamination [catalog] — established census (aliases)]]
- [[aliases/format-word-variants-fold-catalog-established-usage-learned-2026-12-10|Format-word variants fold [catalog] — established usage, learned 2026-12-10]]
- [[aliases/traps-catalog-established|Traps [catalog] — established]]
- [[aliases/brand-forms-catalog-established-learned-2026-12-10|Brand forms [catalog] — established, learned 2026-12-10]]
- [[aliases/typed-meant-catalog-established-from-dataset-census-2026-12-10|Typed→meant [catalog] — established from dataset census 2026-12-10]]
- [[aliases/preshave-forms-fold-catalog-established-usage-learned-2026-12-10|Preshave forms fold [catalog] — established usage, learned 2026-12-10]]
- [[aliases/soap-field-forms-catalog-lead|Soap-field forms [catalog] — lead]]
- [[aliases/traps-catalog-established-2|Traps [catalog] — established (aliases)]]
- [[aliases/brand-forms-catalog-established-learned-2026-12-10-2|Brand forms [catalog] — established, learned 2026-12-10 (aliases)]]
- [[aliases/glide-name-variants-catalog-established|Glide name variants [catalog] — established]]
- [[aliases/sweet-tobacco-catalog-established|Sweet Tobacco [catalog] — established]]
- [[aliases/brand-forms-catalog-established-usage-learned-2026-12-10|Brand forms [catalog] — established usage, learned 2026-12-10]]
- [[aliases/traps-catalog-established-3|Traps [catalog] — established (aliases 2)]]
- [[aliases/string-forms-catalog-established-usage-learned-2026-12-11|String forms [catalog] — established usage, learned 2026-12-11]]
- [[aliases/iron-horse-series-catalog-lead|"Iron Horse Series" [catalog] — lead]]
- [[aliases/traps-catalog-established-4|Traps [catalog] — established (aliases 3)]]
- [[aliases/string-forms-fold-catalog-established-usage-learned-2026-12-11|String forms fold [catalog] — established usage, learned 2026-12-11]]
- [[aliases/g21-catalog-lead|"G21" [catalog] — lead]]
- [[aliases/typos-catalog-established-usage|Typos [catalog] — established usage]]
- [[aliases/brand-forms-fold-catalog-established-usage-learned-2026-12-11|Brand forms fold [catalog] — established usage, learned 2026-12-11]]
- [[aliases/traps-catalog-established-5|Traps [catalog] — established (aliases 4)]]
- [[aliases/bowl-string-forms-catalog-established-usage|Bowl string forms [catalog] — established usage]]
- [[aliases/brand-forms-catalog-established-learned-2026-12-11|Brand forms [catalog] — established, learned 2026-12-11]]
- [[aliases/traps-catalog|Traps [catalog]]]
- [[aliases/brand-forms-catalog-established-learned-2026-12-11-2|Brand forms [catalog] — established, learned 2026-12-11 (aliases)]]
- [[aliases/brand-forms-fold-catalog-established-usage-learned-2026-12-11-2|Brand forms fold [catalog] — established usage, learned 2026-12-11 (aliases)]]
- [[aliases/traps-catalog-established-6|Traps [catalog] — established (aliases 5)]]
- [[aliases/typos-forms-catalog-established-learned-2026-12-11|Typos/forms [catalog] — established, learned 2026-12-11]]
- [[aliases/collisions-catalog|Collisions [catalog]]]
- [[aliases/brand-forms-fold-catalog-established-usage-learned-2026-12-11-3|Brand forms fold [catalog] — established usage, learned 2026-12-11 (aliases 2)]]
- [[aliases/collisions-catalog-established|Collisions [catalog] — established]]
- [[aliases/misspellings-fold-catalog-established-usage-learned-2026-12-11|Misspellings fold [catalog] — established usage, learned 2026-12-11]]
- [[aliases/collisions-catalog-established-2|Collisions [catalog] — established (aliases)]]
- [[aliases/misspellings-fold-catalog-established-usage-learned-2026-12-11-2|Misspellings fold [catalog] — established usage, learned 2026-12-11 (aliases)]]
- [[aliases/collisions-catalog-established-3|Collisions [catalog] — established (aliases 2)]]
- [[aliases/typed-meant-catalog-established-learned-2026-12-11|Typed→meant [catalog] — established, learned 2026-12-11]]
- [[aliases/collision-warning-catalog-established-2|Collision warning [catalog] — established (aliases)]]
- [[aliases/fuller-catalog-established-learned-2026-12-11|Fuller [catalog] — established, learned 2026-12-11]]
- [[aliases/material-words-fold-catalog|Material words fold [catalog]]]
- [[aliases/albera-blue-spruce-catalog-established|Albera = Blue Spruce [catalog] — established]]
- [[aliases/apollo-le-intense-homages-catalog-lead|Apollo / Le Intense homages [catalog] — lead]]
- [[aliases/eleven-cedarwood-toner-catalog-established|"Eleven - Cedarwood - Toner" [catalog] — established]]
- [[aliases/dfs-2019-five-catalog-established|DFS 2019 / Five [catalog] — established]]
- [[aliases/on-atlas-edc-old-navy-atlas-catalog-established-learned-2026-12-12|"ON - Atlas - EdC" = Old Navy Atlas [catalog] — established, learned 2026-12-12]]
- [[aliases/kindred-spirits-kindred-goods-typo-catalog-established|"Kindred Spirits" = Kindred Goods typo [catalog] — established]]
- [[aliases/atlas-collision-warnings-catalog-established|Atlas collision warnings [catalog] — established]]
- [[aliases/dana-navy-catalog-lead|"Dana Navy" [catalog] — lead]]
- [[aliases/uruknet-urkunet-misspelling-catalog-established|"Uruknet" = Urkunet misspelling [catalog] — established]]
- [[aliases/uomo-ouomo-ouma-oumo-misspellings-catalog-established|"Uomo" / "Ouomo" / "Ouma" = Oumo misspellings [catalog] — established]]
- [[aliases/shd-is-brand-scoped-catalog-established|SHD is brand-scoped [catalog] — established]]
- [[aliases/mother-lode-is-not-an-oumo-product-name-catalog-established|Mother Lode is not an Oumo product name [catalog] — established]]
- [[aliases/wilkinson-sword-oumo-catalog-lead-single-author|"Wilkinson Sword OUMO" [catalog] — lead, single-author]]
- [[aliases/st-3-false-positives-catalog-established|"ST-3" false positives [catalog] — established]]
- [[aliases/pigsy-vs-pigsy-2-catalog-established|"Pigsy" vs "Pigsy-2" [catalog] — established]]
- [[aliases/1dg-6dg-are-one-owners-inventory-numbers-not-a-brand-catalog|"1DG"–"6DG" are one owner's inventory numbers, not a brand [catalog]]]
- [[aliases/dg-colorways-are-attributes-never-batch-markers-catalog-established|DG colorways are attributes, never batch markers [catalog] — established]]
- [[aliases/d3-b3-typo-catalog-lead|"D3" = B3 typo [catalog] — lead]]
- [[aliases/bofk-pots-abbreviations-catalog|"BofK" / "PoTS" abbreviations [catalog]]]
- [[aliases/dorco-titan-uncoated-de-dorco-titan-catalog-established|"Dorco Titan (Uncoated)" → DE/dorco-titan [catalog] — established]]
- [[aliases/dorco-titan-stainless-de-dorco-titan-catalog-established|"Dorco Titan Stainless" → DE/dorco-titan [catalog] — established]]
- [[aliases/use-count-forms-de-dorco-titan-catalog-established|Use-count forms → DE/dorco-titan [catalog] — established]]
- [[aliases/localized-names-preventive-fold-catalog-established|Localized names — preventive fold [catalog] — established]]
- [[aliases/print-variant-trap-catalog-established|Print-variant trap [catalog] — established]]
- [[aliases/dorco-platinum-hq-red-de-dorco-st300-catalog|"Dorco Platinum HQ Red" → DE/dorco-st300 [catalog]]]
- [[aliases/dorelco-darco-prime-catalog-already-in-the-catalog|"Dorelco" / "Darco" Prime [catalog] — already in the catalog]]
- [[aliases/spelling-variants-catalog-established-usage|Spelling variants [catalog] — established usage]]
- [[aliases/martinovs-trap-catalog-lead|"Martinovs" trap [catalog] — lead]]
- [[aliases/trotter-barber-catalog-established|"Trotter Barber" [catalog] — established]]
- [[aliases/spelling-variants-catalog-established|Spelling variants [catalog] — established]]
- [[aliases/nocturnal-gold-catalog-lead|Nocturnal Gold [catalog] — lead]]
- [[aliases/new-leads-5|New leads (aliases 5)]]
- [[aliases/rocnel-master-collection-2026-rocnel-mc-entry-catalog-established|"Rocnel - Master Collection 2026" → Rocnel MC entry [catalog] — established]]
- [[aliases/rocnel-sailor-master-collection-rsmc-mc-entry-catalog|"Rocnel Sailor Master Collection" / "RSMC" → MC entry [catalog]]]
- [[aliases/maker-names-catalog-established|Maker names [catalog] — established]]
- [[aliases/rocnel-master-class-2026-catalog-established-trap|"Rocnel Master Class 2026" [catalog] — established trap]]
- [[aliases/weight-trap-catalog-established|Weight trap [catalog] — established]]
- [[aliases/bare-master-collection-catalog-caution|Bare "Master Collection" [catalog] — caution]]
- [[aliases/new-leads-6|New leads (aliases 6)]]
- [[aliases/series-2-type-2-catalog-established|"Series 2" = "Type 2" [catalog] — established]]
- [[aliases/mc-aluminium-catalog-established-spelling-variant|"MC Aluminium" [catalog] — established spelling variant]]
- [[aliases/correction-catalog-2|CORRECTION [catalog] (aliases 2)]]
- [[aliases/se50-10th-anniversary-catalog-established-maker-page|"SE50 10th Anniversary" [catalog] — established (maker page)]]
- [[aliases/new-leads-7|New leads (aliases 7)]]
- [[aliases/correction-catalog-mc-aluminium-aluminum-mc-is-not-an-mc|CORRECTION [catalog] — "MC Aluminium"/"Aluminum MC" is NOT an MC]]
- [[aliases/rocnel-aluminum-series-catalog-established-maker-page|"Rocnel Aluminum Series" [catalog] — established (maker page)]]
- [[aliases/new-leads-8|New leads (aliases 8)]]
- [[aliases/rocnel-sailor-2022l-catalog-established-dataset-maker|"Rocnel Sailor 2022L" [catalog] — established (dataset + maker)]]
- [[aliases/correction-catalog-2022-mc-ring-is-brass-not-gold-plated|CORRECTION [catalog] — 2022 MC ring is BRASS, not gold-plated]]
- [[aliases/rocnel-elite-2022-catalog-established-maker-page|"Rocnel Elite 2022" [catalog] — established (maker page)]]
- [[aliases/no-2024-mc-catalog-established-negative-multi-route|NO 2024 MC [catalog] — established (negative, multi-route)]]
- [[aliases/new-leads-9|New leads (aliases 9)]]
- [[aliases/2-100-2023-mc-trap-established-b-and-b-p-27-649716|"$2,100 2023 MC" trap — established (B&B p.27 + 649716)]]
- [[aliases/2025-copper-mc-price|2025 copper MC price]]
- [[aliases/no-new-string-folds-this-run|No new string folds this run]]
- [[aliases/new-leads-10|New leads (aliases 10)]]
- [[aliases/troycraft-catalog-established-dataset-b-and-b-facebook-page|"TroyCraft" [catalog] — established (dataset + B&B + Facebook page)]]
- [[aliases/false-friend-catalog|FALSE FRIEND [catalog]]]
- [[aliases/new-leads-11|New leads (aliases 11)]]
- [[aliases/2023-hybrid-2023-mc-catalog|"2023 hybrid" ≠ 2023 MC [catalog]]]
- [[aliases/hybrid-markings-catalog|Hybrid markings [catalog]]]
- [[aliases/no-new-string-folds-this-run-2|No new string folds this run (aliases)]]
- [[aliases/new-lead|New lead (aliases)]]
- [[aliases/mellon-catalog-established-dataset-census-2026-12-13-242-662-rows|"Mellon" [catalog] — established (dataset census 2026-12-13, 242,662 rows)]]
- [[aliases/stirling-bf2026-first-strings-catalog|Stirling BF2026 first strings [catalog]]]
- [[aliases/tfs-80th-anniversary-aftershave-first-owner-sighting-pinned-catalog|TFS 80th Anniversary aftershave — first-owner sighting pinned [catalog]]]
- [[aliases/80th-pyramid-juice-vs-copy-question-opened-761-catalog|80th pyramid — juice-vs-copy question opened (761) [catalog]]]
- [[aliases/kosmosman-gr-inci-trap-760-catalog|kosmosman.gr INCI trap (760) [catalog]]]
- [[aliases/stirling-mellon-soap|Stirling Mellon soap]]
- [[aliases/80th-anniversary-aftershave-sv-vs-tfs-trap-catalog|"80th Anniversary aftershave" — SV vs TFS trap [catalog]]]
- [[aliases/tfs-80th-as-pyramid-761|TFS 80th AS pyramid (761)]]
- [[aliases/468-credenal-2021-still-undated-catalog|(468) Credenal 2021 — still undated [catalog]]]
- [[aliases/saponificio-varesino-80th-anniversary|Saponificio Varesino 80th Anniversary]]
- [[aliases/sv-tfs-80th-guard-completed-catalog|SV/TFS 80th guard, completed [catalog]]]
- [[aliases/narrow-lead-764-catalog|Narrow lead (764) [catalog]]]
- [[aliases/gatsby-v2-established-learned-2026-12-13-catalog|Gatsby V2 — established, learned 2026-12-13 [catalog]]]
- [[aliases/gatsby-splash-strings-catalog|Gatsby splash strings [catalog]]]
- [[aliases/attestation-correction-catalog|Attestation correction [catalog]]]
- [[aliases/768-correction-distinct-v2-splash-product-established-catalog|(768) CORRECTION — distinct V2 splash product ESTABLISHED [catalog]]]
- [[aliases/v1-vs-v2-splash-are-different-formulas-not-a-relabel-catalog|V1 vs V2 splash are different formulas, not a relabel [catalog]]]
- [[aliases/771-1-gatsby-soap-page-real-slug-found-catalog|(771) #1 Gatsby soap page — real slug found [catalog]]]
- [[aliases/770-v2-delist-staged-death-splash-still-loads-catalog|(770) V2 delist — staged death, splash still loads [catalog]]]
- [[aliases/769-trythatsoap-still-open-new-failure-mode-catalog|(769) TryThatSoap — still open, new failure mode [catalog]]]
- [[aliases/772-resolved-v2-soap-delist-confirmed-catalog|(772) RESOLVED — V2 soap delist CONFIRMED [catalog] (aliases)]]
- [[aliases/staged-delist-picture-now-complete-catalog|Staged-delist picture now complete [catalog]]]
- [[aliases/watches-catalog|Watches [catalog] (aliases)]]
- [[aliases/dataset-4|Dataset (aliases)]]
- [[aliases/765-resolved-japan-discontinuation-date-pinned-august-2021-catalog|(765) RESOLVED — Japan discontinuation date PINNED: August 2021 [catalog]]]
- [[aliases/767-resolved-lambaar12s-market-is-japan-not-malaysia-catalog|(767) RESOLVED — Lambaar12's market is Japan, not Malaysia [catalog]]]
- [[aliases/766-still-open-narrowed-regional-end-of-sale-catalog|(766) STILL OPEN, NARROWED — regional end-of-sale [catalog] (aliases)]]
- [[aliases/watches-catalog-2|Watches [catalog] (aliases 2)]]
- [[aliases/dataset-5|Dataset (aliases 2)]]
- [[aliases/fendrihan-gatsby-after-shave-water|Fendrihan Gatsby After-Shave Water]]
- [[aliases/watches-catalog-3|Watches [catalog] (aliases 3)]]
- [[aliases/766-still-open-narrowed-regional-end-of-sale-catalog-2|(766) STILL OPEN, NARROWED — regional end-of-sale [catalog] (aliases 2)]]
- [[aliases/watches-catalog-4|Watches [catalog] (aliases 4)]]
- [[aliases/761-still-open-narrowed|(761) STILL OPEN, NARROWED]]
- [[aliases/468-resolved-credental-launch-year-2021-confirmed-catalog|(468) RESOLVED — Credental launch year 2021 CONFIRMED [catalog] (aliases)]]
- [[aliases/watches-catalog-5|Watches [catalog] (aliases 5)]]
- [[aliases/dataset-6|Dataset (aliases 3)]]
- [[aliases/761-still-open-search-exhausted|(761) STILL OPEN, SEARCH EXHAUSTED (aliases)]]
- [[aliases/769-still-open-trythatsoap-recheck-catalog|(769) STILL OPEN — TryThatSoap recheck [catalog] (aliases)]]
- [[aliases/watches-catalog-6|Watches [catalog] (aliases 6)]]
- [[aliases/dataset-7|Dataset (aliases 4)]]
- [[aliases/touque-and-toucan-catalog-established-retailer-evidence-learned-2026-12-14|Touque and Toucan [catalog] (established, retailer evidence, learned 2026-12-14)]]
- [[aliases/touque-and-toucan-catalog-correction-learned-2026-12-14|Touque and Toucan [catalog] (correction, learned 2026-12-14)]]
- [[aliases/wolf-whiskers-st-resolved-as-unexpanded-2016-caveat-closed-catalog|"Wolf Whiskers ST" — RESOLVED as UNEXPANDED, 2016 caveat closed [catalog]]]
- [[aliases/watches-catalog-7|Watches [catalog] (aliases 7)]]
- [[aliases/769-still-open-trythatsoap-recheck-catalog-2|(769) STILL OPEN — TryThatSoap recheck [catalog] (aliases 2)]]
- [[aliases/dataset-8|Dataset (aliases 5)]]
- [[aliases/389-still-open-no-intermediate-snapshot-catalog|(389) STILL OPEN — no intermediate snapshot [catalog] (aliases)]]
- [[aliases/watches-catalog-8|Watches [catalog] (aliases 8)]]
- [[aliases/769-still-open-trythatsoap-recheck-catalog-3|(769) STILL OPEN — TryThatSoap recheck [catalog] (aliases 3)]]
- [[aliases/dataset-9|Dataset (aliases 6)]]
