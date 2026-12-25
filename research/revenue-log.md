# Revenue log

Dated record of revenue improvements (what changed and why). Newest at the bottom.

- 2026-12-13: Golden rule added to CLAUDE.md; weekly revenue review scheduled.

## 2026-12-13: revenue review (manual, in chat)
- Demand: New Year peak starts Dec 15. Credence Research: sauna+plunge combos are the fastest-growing segment (~8.3%/yr) and $1K-5K chiller tubs the fastest price band; Plunge advertises bundle savings of up to $6,500; warehouse clubs adding chilled tubs. CPSC recalled DIY Cold Plunge sauna heater kits (Mar 26, 2026).
- Google autocomplete "cold plunge vs": cold shower, sauna, ice bath, hot tub, cryotherapy.
- Money: 8 live guides = affiliate application time (needs Raheel). Until approved, outbound clicks earn nothing.
- Changed: added priority topics below to topic-log.md.

## 2026-12-13 (computer on): Search Console + Bing Webmaster check
- Google: 14 indexed, 0 not indexed; 4 impressions (avg position 3.3), 0 clicks in 28 days.
- Sitemaps submitted and read on both Google and Bing. Bing: 0 impressions yet. Nothing to fix; next check at the weekly review.

## 2026-12-13: launch boost guide (contrast therapy)
- Published the sauna + cold plunge bundle comparison (priority #2). Why: combos are the fastest-growing segment, the New Year peak starts Dec 15, and the contrast-therapy hub had no guides. Finding worth reusing in deals posts: Plunge bundles equal the sum of separate sale prices; Coldture's Contrast Recovery is a real $1,999 off.

- 2026-12-14: Bing demand check (computer on). Added priorities from search volumes; see CLAUDE.md 'Demand check' and topic-log.md.

## 2026-12-16 Affiliate networks started
- Awin: publisher application submitted (stillwaterandsteam.com primary); decision emailed to raheelsohail@gmail.com. Other five sites to be added inside the account after approval.
- impact.com: partner account created (individual, publisher, website, product and service reviews). stillwaterandsteam.com verified with the impact-site-verification meta tag in templates/base.html (keep it). Profile saved from the auto-generated text.
- impact.com Marketplace auto-screen: Declined for now (new account, little traffic). It does not block brand programs: apply to each brand through its own impact.com sign-up link or accept invitations. Retry the Marketplace after the sites have real traffic.

## 2026-12-16 Correction: Awin approved, impact.com declined
- Awin publisher ID 3190435 is APPROVED (16 Dec). All six sites are listed under Promotional Spaces.
- impact.com partner application (account 8466218) was DECLINED; Marketplace blocked. Paused, revisit later. The earlier note that the decline "does not block brand programs" was wrong.
- Awin join requests sent (Raheel approved the list in chat): Sunlighten, Sweat Kingdom, JNH Lifestyles, Ice Barrel, Plunge Chill, Aquavoss, Segway (Navimow), Bluetti US, EcoFlow, Xlaserlab.
- Skipped: RecoSauna (not on Awin), Heat Healer (listed, but Awin link status is red; revisit).
- Next: check Awin Pending/Joined tabs and Gmail for approvals; after each approval add a /go/<brand> redirect in static/_redirects, swap links, test, log here.

## 2026-12-16: weekly revenue review
Found:
- Demand: Google and Bing autocomplete were both refused by WebFetch again (suggestqueries.google.com and api.bing.com), so this week's wording comes from WebSearch result titles. Red light (26.4K Bing) and massage chairs (9.1K) are still the biggest gaps: 2 red light guides, 0 massage chair guides, and no tool for either until today.
- Competitors: for "best red light therapy panel under $500" the top specialist page (lighttherapyinsiders.com) lists 3 panels with no table, no calculator and no measured numbers on the page; the rest are Amazon list sites. Nobody shows price per square inch, per LED or per watt. For "will a massage chair fit through my door", easymassagechair.com gives no inches at all; Human Touch's support page has per-model doorway widths nobody has tabulated.
- News: CPSC recall 26-784 (Sep 17, 2026) covers about 41,580 Sauna360 infrared/hybrid saunas (Finnleo, Helo, Radiant Health, Tylo, Saunatec), many sold at Costco, $6,000-$13,000. Earlier 2026 recalls: Lifepro and Tzumi sauna blankets, Giantex/Costway portable steam saunas, DIY Cold Plunge heater kits. No red light panel or massage chair recall found.
- Programs (read today, nothing applied for):
  - Human Touch: on Awin, merchant 102823, 3% rising to 8% for high performers, 90-day cookie (https://ui.awin.com/merchant-profile/102823; the copy we could read was dated Sep 29, 2026, so confirm inside Awin). Best fit for the empty massage chair hub.
  - Furniture For Life (OHCO, Positive Posture, KOYO, Panasonic chairs): on Awin, merchant 131229, 30-day cookie, rate not public (https://ui.awin.com/merchant-profile/131229; copy dated Oct 25, 2026).
  - Osaki Titan: FlexOffers, 4% per sale, cookie not stated (https://www.flexoffers.com/affiliate-programs/osaki-titan-massage-chair-affiliate-program/). Not on Awin as far as we could find.
  - Mito Red Light: direct program on Social Snowball, 10% devices, 20% skincare, 7-day cookie, paid 60 days after purchase, $200 minimum and 2 sales, no brand-term PPC, coupon sites go through impact.com (https://mitoredlight.com/pages/affiliate-program-agreement). Short cookie: lean on comparison pages close to the purchase.
  - PlatinumLED (Affiliatly), Joovv (LeadDyno), Omnilux (Superfiliate): direct programs according to another publisher's disclosure page (https://redlightverified.pages.dev/disclosure/); rates and cookies not verified. CurrentBody (sells masks) is on Awin, 2-10%, 45-day per the same page; not verified on Awin.
  - Hooga: no program page found. humantouch.com/affiliate has no program details; use the Awin listing.
Changed:
- New tool /red-light-panel-calculator/ (src/pages/red-light-panel-calculator.html): compares two panels on price per square inch, per LED, per watt and yearly electricity, with 7 panels preloaded and a static comparison table. Why: red light is the largest demand on the site and had no tool; competitors have no such table. All prices and specs checked Dec 16 on the linked pages. Left out BioMax 900 (two wattage figures on the page), Joovv Solo (VA only) and MitoMIN (page not re-read today).
- Linked it from tools.html, the home page tool cards, the red light hub, the panel vs mask guide and the sauna with red light guide.
- topic-log.md: new priority block for red light and massage chairs with sourced numbers (Human Touch doorway widths, Hooga and Mito sub-$500 specs) so the daily task can start from them.
- CLAUDE.md affiliate section: added the program terms above.
Watch next week:
- Awin approvals (Sunlighten, Sweat Kingdom, JNH, Ice Barrel, Plunge Chill, Aquavoss) and add /go/ redirects as they land.
- First massage chair guide live; then build the fit checker once 3+ brands' doorway and wall figures are sourced.
- Re-check the calculator's seven prices at the next review (Mito showed an EARLYBLACK banner; prices may move after the holidays).
- Not re-checked today: the Dec 11 guide's $189 HG300 price on the Hooga store page (Recovery for Athletes shows $199). Check at that guide's refresh.

## 2026-12-16 Second batch of Awin join requests (Raheel approved in chat)
Sent and pending: Anthbot US, PowerSmart, CHASING Cleaner, Hookii (lawn/pool); AlorAir Crawlspace (home power; AlorAir dehumidifiers already approved); Human Touch, Furniture For Life Massage Chairs (stillwater); Anycubic US, Elegoo, Layerline, Creality, Bambu Lab (laser/3D printers); Frizzlife, Weddell Water US, Water Anywhere, Kind Water (water filters). Not found in the US Awin list: WYBOT, Levoit/Vesync. Not on Awin (need Raheel's OK before applying elsewhere): Carl's Place, Shop Indoor Golf, Aquasana, US Water Systems, Osaki, OMTech, Mito Red Light.

## 2026-12-17 Awin approvals seen in My Programs
Approved: Plunge Chill (mid 122418, a separate brand from Plunge; domain not yet confirmed, so no /go/ link yet), AlorAir Crawlspace (mid 104549), Alorair the dry air (124284), Frizzlife (117015), Kind Water (123784), Anycubic US (129417). Awin stats shown: Plunge Chill EPC USD 5.49, approval 41%, avg payment 84 days. To wire: open Plunge Chill in Awin Link Builder, read its profile URL, add /go/plungechill and use it in cold-plunge guides where Plunge Chill is a real pick (do not add a pick only for commission).

## 2026-12-17 Awin approval check (scheduled)
Of the ten requests sent 2026-12-16: Plunge Chill approved (mid 122418, domain plungechill.com, 10% base rising to 20% by annual sales, 30-day cookie, US only; terms forbid trademark bidding in paid ads). Wired /go/plungechill in static/_redirects (default landing page plungechill.com). No guide links to a Plunge Chill product page yet, so nothing swapped; add it only where Plunge Chill is a real pick, not for commission. Still pending on Awin: Sunlighten, JNH Lifestyles, Aquavoss, Segway, EcoFlow (plus Weddell Water, Creality, CHASING, Hookii, Furniture For Life, 10 more on page 2). Sweat Kingdom, Ice Barrel, Bluetti US, Xlaserlab not seen in Pending page 1 or Joined; check page 2 and Rejected next run. Also approved today (not in the ten): Kind Water, Frizzlife, Alorair, AlorAir Crawlspace, Anycubic US.
Awin dashboard check 2026-12-17 (pending list pages 1 and 2, Joined, Rejected): of the ten, Plunge Chill approved; still Pending: Sunlighten, JNH Lifestyles, Aquavoss, Segway, EcoFlow, Ice Barrel, Bluetti US, Xlaserlab. Sweat Kingdom appears in no list (Pending, Joined or Rejected), so its request was probably never sent or it is not on Awin US; confirm before assuming. Rejected: Water Anywhere only (not one of the ten).

## 2026-12-17 Red light affiliate decision (Raheel chose "apply to a brand that fits a review site")
- Mito Red Light skipped for now: its creator path (Social Snowball) needs an Instagram login and we have no Instagram; its publisher path runs on impact.com, where we were declined. Revisit when an Instagram account exists. Guides keep linking Mito untracked.
- Applied on Awin: Clearlight (merchant 101701) for stillwaterandsteam.com, status Pending Approval. Terms read today: 5% base for editorial media, 90-day cookie, applies to red light towers, mask, domes and mats (not its infrared saunas or the Clearlight Plunge), no coupon, cashback or code sites. Only worth a /go/ link where a Clearlight red light product is a real pick in a spec comparison.
- Not applied: Lumaflex (Awin 86703, 10%+, 30-day) shows a payment-risk flag on Awin (insufficient prepayment funds), so recheck later. Omnilux (Awin 125974, 10%, 30-day) is mostly face masks, a weak fit for panel guides. Joovv (LeadDyno) and PlatinumLED (Affiliatly) are direct programs per third-party sites only; verify terms on the brand pages before applying.
- Health-claim rule stands: spec-only comparisons (irradiance, wavelengths, panel size, EMF, flicker, warranty, price), no benefit claims even though some brand pages make them.

## 2026-12-17 Hydragun applied (Awin 87021)
Applied for stillwaterandsteam.com, status Pending Approval. Terms on the Awin page: up to 5%, 30-day cookie, ~59-day average payment, average order over $650, US region. Products: HeatPod sauna blanket, Supertub cold plunge, massage gun. Fits cold plunge and sauna blanket guides; spec-only, no health claims. Rate is modest (about $30 a sale), so low priority for new guides until approved and click data exists.

## 2026-12-17 Amazon Associates: decision to wait (revisit in weekly review)
Amazon's rate page (stored copy Dec 16): Home Improvement, Home, Sports, Tools 3%; Kitchen 4.5%; Health and Personal Care 1%; all other 4%. Cookie 24 hours (cart items can extend it). New accounts need 3 qualifying sales in 180 days or are closed. Required line: "As an Amazon Associate I earn from qualifying purchases". Email-link and price-display rules not verified (policies page did not load). Decision: do not join until a guide gets steady clicks on a product no brand program covers and traffic makes 3 sales in 180 days realistic; Raheel does the tax and sign-in. Brand programs on Awin/CJ pay 5%+ with longer cookies.

## 2026-12-17 Inflatable hot tub guide: program lead
Wave Spas (wavespas.com/en-us) appears to run on Awin: coolinflatables.com links to it through an awin1.com redirect. Terms not read. It's our mild-winter pick on price and warranty, so check the Awin listing at the next dashboard session. Links are untracked for now.

## 2026-12-18 Pinterest API access rejected (Social Poster app)
Pinterest emailed hello@homepowerandair.com at 08:38 UTC: "we weren't able to approve your request for API access", no reason given; appeals go through a ticket under Pinterest API and Developer Tools. Decision (Raheel agreed): do not reapply, do not appeal, and do not create new Pinterest developer or business accounts (ban-evasion risk). Pinterest stays a side channel: when Chrome is on, queue 1-2 pins a day per account using Pinterest's own publish-later option, and Raheel presses Schedule on each. No Buffer. Revenue effort goes to guides and affiliate links (EcoFlow and Clearlight approved on Awin, not yet wired, need a Chrome click-test).


## 2026-12-18 EcoFlow and Clearlight wired (click-tested in Chrome)
Awin terms read on the merchant pages today. EcoFlow (59181): 5% base, page also says 5-8%; 7-day cookie; US, CA, ES, IT, EU, ZA stores only. Clearlight (101701): 5% base, 90-day cookie, media only (no coupon/cashback/code sites). Clearlight does NOT pay on Sanctuary 1-5, Sanctuary Outdoor OD2/OD5, Premieur IS-1-3, custom builds or the Plunge; it pays on the Red Light Therapy towers (Personal, Core, Full Body), Mask, CURVE Dome, Amethyst PEMF mat, HALO ONE, SUN ONE, AROMA ONE, VRT and UV Wands.
Links tested: /go/ecoflow, /go/ecoflow-delta-3-plus, /go/ecoflow-delta-pro-3, /go/ecoflow-delta-pro-ultra (Home Power) and /go/clearlight-red-light-towers (Stillwater, not used in a guide yet; the Sanctuary sauna guide pick earns nothing, so do not send it through the link). Each landed on the right page with source=aw and our publisher ID 3190435. Swapped the three EcoFlow links in best-power-station-for-home-backup to /go/ and removed a stray ?aff=149 tag that was not ours.
Fix: five build.py files now add rel="sponsored nofollow noopener" to every /go/ link (waterfilterbuyer already did).


## 2026-12-18 Pinterest posting method decided
Tested Pinterest's Create Pin tools in Chrome. Save-from-URL accepts our /pins/<slug>.jpg image but locks the destination link to the image URL, so it is not usable. The regular Create Pin page has "Publish at a later date" but needs the image uploaded from the computer. Decision (Raheel: "follow your lead"): no daily Pinterest routine; keep Pinterest as an occasional batch only, and put effort into guides and affiliate approvals. Created the board "Home Backup Power and Mini Split Guides" on the Home Power and Air Pinterest account; no pins are published.

## 2026-12-18 Awin approvals check and /go/ click-test
Awin 18 Dec: Plunge Chill approved; click-tested /go/plungechill, lands on plungechill.com. Pending: Weddell Water, JNH Lifestyles, Sunlighten, Hydragun, Sweat Kingdom Saunas, Human Touch, Furniture For Life. Use Plunge Chill only where it is a real pick.

## 2026-12-21 Awin approvals check (scheduled)
Gmail: BLUETTI US approved (welcome mail Dec 21). Weddell Water (US) rejected Dec 21. EcoFlow and Plunge Chill were already approved and wired. No mail yet for Sunlighten, Sweat Kingdom, JNH, Ice Barrel, Aquavoss, Segway Navimow, Xlaserlab. Chrome is signed out of Awin, so Bluetti's tracking link is not copied; /go/bluetti not yet added. Raheel emailed once to sign in.

## 2026-12-22: Mito Red Light route checked
Mito's partnerships page (read 22 Dec) sends review sites and publishers to impact.com (Press/Media/Editorial, and Publishers/Deal/Coupon partners); the Social Snowball sign-up is for individual creators and influencers. Impact has already declined us on other programs, and the Social Snowball route needs a new account with terms and a password (Raheel's step) and is meant for personal creators, so we are NOT applying there for the site. Next step if wanted: apply through the Impact page for Mito Red Light LLC once our Impact status is clear; otherwise link Mito plain. Mito's terms say a discount code alone earns no commission and coupon sites get removed: never publish Mito codes unless supplied by Mito.

## 2026-12-23: weekly revenue review
Found:
- Autocomplete: WebFetch refused both suggest URLs again (suggestqueries.google.com and api.bing.com). The topic bank is 7 days old or less, so no STALE BANK line; today's wording is from search-result titles and is saved in topic-log.md.
- Red light calculator, all seven prices re-read today: no change. Hooga HG300 $199 (orig. $210), 12.2 x 8.2 in, 60 LEDs, 80 W (https://recoveryforathletes.com/products/hooga-hg300-red-light-therapy-device). MitoPRO 300X $449, 750X $749, 1500X $1,299; sizes, LED counts and watts unchanged; no compare-at price and the EARLYBLACK banner is gone (https://www.mitoredlight.com/products/mitopro-x-series). BioMax 300 $659, 450 $799, 600 $1,049; BioMax 900 still shows 380w/490w; page promotes open-box stock, "BIOMAX For Less" (https://platinumtherapylights.com/products/biomax-rlt).
- Cold plunge prices moved after Black Friday. Plunge Pod Gen 2 with Pro Chiller is $5,940, $1,050 off $6,990 (https://plunge.com/products/evolve-pod, https://plunge.com/pages/post-black-friday-promotion); it was $4,890 on Dec 12. Plunge Air $4,665, $825 off $5,490 (https://plunge.com/products/plunge-air); Pro Chiller alone $3,490 (https://www.plunge.com/products/pro-chiller). Coldture Classic + Chiller Pro bundle $3,599.10, "10% off everything", regular $3,999, no end date shown (https://coldture.com/en-us/products/classic-cold-plunge-tub-bundle). Unchanged: Sun Home Vertical $3,799 and Horizontal $3,999 ("Year-End Blowout" banner; https://sunhomesaunas.com/products/sun-home-cold-plunge-vertical, https://sunhomesaunas.com/products/polar-plunge), IcePod Pro + Standard Chiller $728 on the IcePod page and $693 on the chiller page, Chiller Bundle + Chiller 2.0 $1,298 (https://www.recoveryforathletes.com/products/the-ice-pod, https://www.recoveryforathletes.com/products/the-pod-chiller), Ice Barrel 300 $1,449 (https://icebarrel.com/product/ice-barrel-300), Penguin barrel chiller $2,199.99 (https://www.recoveryforathletes.com/products/penguin-chillers-barrel-cold-therapy-chiller), Cryospring $4,990 with a "Sold out" label (https://www.recoveryforathletes.com/products/cryospring-cold-hot-plunge-system).
- Massage chairs: the best specialist page for "best massage chairs under $3,000" (massagechairplanet.com, Aug 9, 2026) lists 7 chairs in a 3-column table with no doorway width, wall clearance, height range, weight limit, warranty years or delivery cost. It has a chair-finder quiz; we have no massage chair tool or guide. The rest of the results are monthly-dated list sites.
- Programs (public pages read, nothing applied for): RealRelax on Awin, merchant 106233, up to 5%, 30-day cookie (https://ui.awin.com/merchant-profile/106233, stored copy Oct 18, 2026). Lifevibe on Awin, merchant 124072, up to 7%, 30-day cookie (https://ui.awin.com/merchant-profile/124072). RENPHO on Awin, 128901, 15%, 30-day, massage guns and small massagers, not chairs (https://ui.awin.com/merchant-profile/128901). None beats Human Touch's 90-day cookie; all are budget-chair or accessory brands.
- News: no new CPSC recall found for saunas, plunges, red light panels or massage chairs since Sauna360 (Sep 17). One we hadn't logged: Watkins Manufacturing recalled jets in about 32,900 Highlife Collection hot tubs, announced Feb 12, 2026 (https://www.aol.com/news/hair-suction-hazard-triggers-huge-184235931.html). CES 2027 opens Jan 6; Bodyfriend and Ceragem are showing new massage chairs, no US prices yet (https://view.asiae.co.kr/en/article/2026122021000410521).
- Demand: HSA/FSA wording is all over the sauna and plunge results (withflex.com, hsastore.com, havenofheat.com, truemed.com, saunabox.com) and January is when new FSA money arrives. Logged as a candidate topic with strict rules; not researched yet.
Changed:
- /red-light-panel-calculator/: dates moved to Dec 23, with a line saying nothing changed and that Mito's code banner is gone. Why: CLAUDE.md asks for the seven prices to be current at each weekly review. No numbers or script changed. Tested in Chromium at 390px, no console errors.
- /guides/best-cold-plunge-with-chiller-under-5000/ refreshed (the main New Year money page): Coldture $3,999 to $3,599.10 (now the cheapest hard tub and still the pick), Plunge Pod $4,890 to $5,940 (kept in the table, marked over budget; guide now counts 8 setups), Plunge Air about $4,390 to $4,665; price per gallon, 5-year cost, FAQ and the chart redrawn; "What changed" line added; title cut from 105 to 54 characters ("Best cold plunge with chiller under $5,000: 8 compared"). Not re-read today, and said so in the guide: winter and warranty help pages, owner reviews, the Penguin + Ice Barrel bundle price, the EIA rate.
- Topic order: topic-log.md has a new PRIORITY block and CLAUDE.md's Demand check has a dated update. Why: massage chairs (9.1K Bing impressions) still have 0 guides and five of the last nine guides were hot tubs, off season. Until the massage chair hub has 4 guides, every other new guide is a massage chair guide; Friday stays red light; no new hot tub guides before Feb 15.
- CLAUDE.md affiliate section: RealRelax and Lifevibe Awin terms added.
Watch next week:
- sauna-and-cold-plunge-bundle still prices the Plunge Pod at $4,890 in its bundle math; cold-plunge-warranty-compared and costco-vs-direct list Coldture at $3,999 (still its regular price). Re-check the bundle guide first.
- Whether Coldture's 10% sale and Sun Home's Year-End Blowout end after Jan 1; re-read the under-$5,000 guide's prices if they do.
- First massage chair guide live; Human Touch and Furniture For Life approvals on Awin.
- CES the week of Jan 6 for chairs with a US price.


## 2026-12-25 (guide run)
- Published "Mito Red Light vs PlatinumLED vs Hooga: 11 panels compared". Why: brand-vs-brand queries have buying intent and weak, stale SERPs; all three brands run affiliate programs (Mito 10% direct via Social Snowball, PlatinumLED direct, Hooga unknown) and the panels are $599-$1,399, so the commission per sale is 2-6x the under-$500 guide. Links are plain brand links until a program approves us. Linked from the under-$500 guide (FAQ and closing) and the panel vs mask guide.
- Money idea for Raheel's next affiliate batch: PlatinumLED and Mito pay on $1,000+ panels; this guide is the landing page for both. Apply when the 8-10 guide threshold for red light is reviewed.
