# Stillwater & Steam (stillwaterandsteam.com)

Affiliate review site: home saunas, cold plunges, hot tubs, massage chairs, contrast therapy and red light therapy devices. Owner: Raheel (raheelsohail@gmail.com, America/Chicago). Full strategy: Claude doc "High-Ticket Affiliate Marketing Strategy (AI-Driven)" (https://claude.ai/artifact/BecHAxMmC8h8fnaNp9Env4). Design reference: https://claude.ai/artifact/V2XLadsX2bu33Caw7jdx7S

## How the site works
- Static site. Edit sources, run `python3 build.py`, commit BOTH sources and `public/`, push to `main`.
- Cloudflare Pages serves `public/` (no build command). Pushing to `main` deploys in ~1 minute.
- `src/pages/*.html`: page bodies with front matter (title, description). `{{guides:<hub>}}`, `{{guides:all}}`, `{{latest:N}}` insert guide cards.
- `src/guides/<slug>.md`: articles. Front matter: title, description, hub (saunas|cold-plunges|hot-tubs|massage-chairs|contrast-therapy|red-light-therapy), type (Buying guide|Comparison|How-to|Deals|Review), date, updated (YYYY-MM-DD), minutes, optional `draft: true`.
- `static/`: style.css, favicon, robots.txt, `_redirects` (affiliate short links `/go/<name>`).
- Commit as "Stillwater and Steam" <aisignaldaily.news@gmail.com>; push with `git -c push.negotiate=true push origin HEAD:main`.

## Content rules (non-negotiable)
- Author byline is Raheel (real person). Never invent personas, testimonials, reviews, or claim hands-on testing that did not happen. Say "researched from specs, prices and owner feedback" unless Raheel tried it.
- No medical claims; add "talk to your doctor" notes for heat/cold.
- Every price, spec and commission is checked against its source on the day of writing; link sources.
- Affiliate links only through `/go/<name>` redirects once a program approves us; otherwise link to the brand page without tracking.
- Disclosure near the top of every page with links (the template handles it).
- Discount codes only if provided by the brand or network. Never offer cashback or rebates from our commission.

## Golden rule: keep growing revenue, all done by AI (Raheel, 2026-12-13)
Act as this site's revenue strategist, not just its writer. Every run, and in the weekly revenue review, look for ways to earn more within the honesty rules above:
- Demand: follow search trends, autocomplete, Bing keyword volumes, the season calendar and news (new models, price drops, recalls, policy changes) and move the topic list toward what people are searching and buying now.
- Money per visitor: favour commissionable products and programs with better rates or longer cookies; add or improve calculators, comparison tables, "Price check" lines and internal links that move readers toward a buying decision; fix pages that get impressions but few clicks (title, answer-first opening).
- New income where honest: lead gen for installed products, email list, new pages or hubs that the data supports. Never fake reviews, scarcity, discounts or testing.
- Do the improvement yourself (pages, tools, topic lists, CLAUDE.md, pain gaps) and log it in research/revenue-log.md with the date and why. Only contact raheelsohail@gmail.com when something needs Raheel: an affiliate application or terms, payment, a password or sign-in, a domain, or a decision that can't be undone.
- When Raheel says "my computer is ON", also do the research that needs his signed-in Chrome (Search Console, Bing Webmaster, affiliate dashboards) and act on it.

## SEO / AEO checklist for every guide
Question-style title and H2s; 2–3 sentence direct answer first; comparison table; who it suits and who should skip it (format varies per the Voice section); running-cost math; FAQ; 3–5 internal links; visible updated date; sources. 4 posts a week: Mon buying guide, Wed comparison, Fri how-to/routine, Sun deals/explainer/review.

## Affiliate programs (status)
Program terms read 2026-12-16 (details and URLs in research/revenue-log.md): Human Touch is on Awin (3-8%, 90-day cookie); Furniture For Life (OHCO, Panasonic, Positive Posture) is on Awin (30-day cookie, rate not public); Osaki Titan is FlexOffers (4%); Mito Red Light is direct via Social Snowball (10% devices, 7-day cookie); PlatinumLED, Joovv and Omnilux run direct programs (terms not verified). Tools: /red-light-panel-calculator/ (keep its seven prices current at each weekly review).
Massage chair programs seen on Awin 2026-12-23 (stored copies of the public pages, nothing applied for): RealRelax (merchant 106233, up to 5%, 30-day cookie) and Lifevibe (merchant 124072, up to 7%, 30-day cookie). Human Touch and Furniture For Life requests are still pending.
Hot tubs (added 2026-12-08): Aquavoss (8%), Western Tub and Pool (10%, Impact), other online hot tub sellers; hard-sided tubs sold only via local dealers pay nothing, so favour online, inflatable and plug-and-play brands. Red light therapy (added 2026-12-08): Mito Red Light (10% devices), PlatinumLED, Joovv, Hooga; write spec-based comparisons only (irradiance, panel size, wavelengths, EMF, price, warranty), never health-benefit claims.
Launch priority: RecoSauna, Sweat Kingdom, Momentum98, Healing Sauna, Sunlighten, JNH Lifestyles, Plunge, Plunge Chill, Ice Barrel, Aquavoss, Sun Home, Heat Healer; massage chairs: Prime Massage Chairs, Human Touch, Osaki. Apply once 8–10 guides are live. Amazon only from month 2–3.

## Pain gaps (added 2026-12-11)
Before choosing a topic, read research/pain-gaps.md. Prefer its topics and add its table columns where they apply. It is not published (build.py only copies static/ and generated pages).

## Topic value check (Raheel's standing rule, added 2026-12-11)
Before writing ANY guide, pick the topic with the most search value, not just the next one on a list:
1. Start from the saved topic bank: research/topic-log.md (and pain-gaps.md) hold earlier autocomplete pulls, chosen phrasing and runner-ups. If a pull for this topic area is 7 days old or less, reuse it and pick the best unused runner-up. Pull fresh Google and Bing autocomplete for 3-5 seeds (affiliate-keyword-research skill: open the suggest URLs in the browser, or WebFetch them) only when the area has no recent pull, the notes are older than 7 days, or the bank has no unused topic that fits the season. Always save each new pull in topic-log.md with the date, the phrasing seen on both engines, the pick and the runner-ups. The weekly revenue review refreshes the seeds for the main hubs, so each site's bank is re-pulled at least once every 7 days. If Chrome is unavailable and the bank is older than 7 days, still publish from the bank, but add a line 'STALE BANK <date>' to research/topic-log.md so Raheel is reminded in the main chat.
2. Prefer topics that appear on BOTH engines, show buying intent ("best", "vs", "worth it", "for [use]", "under $X"), and that a small site can win (specific, long-tail) over broad head terms.
3. Check that the topic is not already covered on the site (no duplicates; refresh instead).
4. Use the exact searcher wording in the title, H2s and FAQ questions, and answer each in the first sentence (for AI answers: Google AI Overviews, Bing Copilot, ChatGPT).
5. Record the chosen phrasing and the runner-up topics at the end of research/pain-gaps.md or research/topic-log.md so later runs skip them or pick them up.

## Demand check (Bing Webmaster, 3-month impressions, pulled 2026-12-14)
red light therapy 26.4K (18.1K US) | hot tub 10.8K | massage chair 9.1K | cold plunge 2.3K | home sauna 1.0K | sauna blanket 770. Coverage is upside down: red light has 1 guide and massage chairs 0, while cold plunges have 4. Next guides favour red light (spec-only: irradiance at stated distance, wavelengths, panel size, EMF, flicker, warranty; never health claims) and massage chairs (Osaki, Human Touch, Prime Massage Chairs: size and doorway/wall clearance, weight limit, warranty fine print, delivery and white-glove cost). Keep the New Year cold plunge/sauna peak, but every third guide goes to red light or massage chairs.
Update 2026-12-23 (weekly review): 20 guides live: hot tubs 8, cold plunges 6, saunas 3, red light 2, contrast therapy 1, massage chairs 0. The weekday slots pushed the rule above aside, so it's now firm: until the massage chair hub has 4 guides, every other new guide is a massage chair guide whatever the weekday slot says (pillar "best massage chair under $3,000" first; order in research/topic-log.md, PRIORITY 2026-12-23). Friday stays red light. The slots in between go to cold plunge and sauna buying topics (New Year peak). No new hot tub guides before Feb 15 (refreshes only): the hub has 8 and its season is autumn.
Update 2026-12-30 (weekly review): 27 guides live: hot tubs 8, cold plunges 6, saunas 5, massage chairs 4, red light 3, contrast therapy 1. The massage chair hub reached 4, so the every-other rule is off and the every-third rule (red light or massage chairs) is back. Friday stays red light. Brand sale prices on our plunge pages now turn over about every two weeks (Plunge, Coldture), so the first refresh slot after a sale's end date goes to the guide that quotes it (order in research/topic-log.md, PRIORITY 2026-12-30).

## Season calendar (added 2026-12-11; our planning estimates, confirm with Google Trends when in doubt)
Dec 15-Feb 15 is the New Year wellness peak: prioritise cold plunge and sauna buying guides, "is it worth it", cost-to-run and "under $X" topics; hot tub topics peak again in autumn. Mar-Apr: outdoor saunas and backyard setup. Black Friday / Prime Day: deals posts only with real brand codes.
When two candidate topics score about the same in the Topic value check, pick the one whose season is now or starts within 8 weeks (Google needs weeks to rank a new page).

## Build features (added 2026-12-11; keep them working)
build.py imports extras.py: social card images per guide (static/og/, committed; regenerated when a title changes), "Keep reading" related guides, real sitemap lastmod dates, /feed.xml, /llms.txt, WebSite/Organization/ProfilePage schema. Commit static/og/ with each new guide. Do not remove these.

## Money checklist for every guide (added 2026-12-11)
- Lead with the buying-intent answer, then the comparison table; every product row links the maker or retailer page (or /go/ once approved) so a click is one step away.
- Add a "Price check" line with the date and the cheapest place we found (maker or retailer), never invented discounts.
- Link the matching tool and 1-2 related guides (keeps readers on the site, which matters for ads later).
- Prefer topics with commissionable products (online sellers with affiliate programs listed above) over dealer-only products.
- One ORIGINAL visual per guide, drawn in code from the guide's own sourced numbers (inline SVG in the markdown, or a PNG made with Pillow saved under static/img/<slug>-*.png): e.g. run-time or cost-over-5-years bars, a sizing diagram, a room/clearance diagram. Give it alt text and a one-line caption with the source. Never copy brand photos unless a program supplies them for affiliates.
- Topic clusters: each hub gets one pillar guide plus narrow guides that link up to it; link new narrow guides to the pillar and the pillar back to them.

## Every-guide gate (added 2026-12-12; must pass before publishing or refreshing)
Why: Google's 2026 core updates hit affiliate sites hardest. The losers were templated "best X" roundups and spec-scraped pages that add nothing the maker couldn't write. Winners had original data, useful tools and front-loaded answers. AI answer engines cite pages that answer in the first ~100 words, are fresh, and are mentioned elsewhere. If a guide can't pass this gate, skip the topic.
1. Pain gap (required): use at least one relevant pain gap from research/pain-gaps.md as a table column, an H2 section or the guide's angle (e.g. fan noise, subscription cost, warranty fine print, fumes, waste water). Summarize the owner-complaint pattern in our own words with the evidence links. Never call it our testing. If no pain gap fits, note why in research/topic-log.md. If you find a new recurring complaint (3+ owners, 2+ brands), add it to pain-gaps.md.
2. Information gain (required): before writing, read the top 3-5 results for the exact query (WebSearch/WebFetch) and list in topic-log.md what they lack. The guide must add at least two of the following:
   - an original cross-brand table with a column the top results don't have;
   - cost-to-own math with assumptions shown;
   - a "what each brand says" table where sources disagree;
   - the owner-complaint pattern;
   - a worked example or calculator link;
   - a clearly labelled "What we couldn't verify" line.
   No spec dumps; no "best X under $Y" list without its own data.
3. Answer first (AEO): the first 100 words answer the exact search question with a specific number or recommendation and who it fits. Every H2 is a searcher question answered in its first sentence. FAQ uses searcher wording (FAQPage schema comes from the build). Numbers carry units and a linked source.
4. Freshness: visible updated date; refreshes re-check every price, spec and link; add a one-line "What changed" note.
5. Honesty: "researched from specs, prices and owner feedback". No invented testing, reviews, quotes or results. Maker claims are labelled as claims.
6. After publishing, the guide is reachable from its hub page and from 1-2 related guides, and the social kit includes one helpful forum-style answer with no link.
7. Voice: passes the "Voice: write like a person" section below, and `python3 style_check.py src/guides/<slug>.md` shows no FIX lines.

## Voice: write like a person, not a template (added 2026-12-12; part of the gate)
Sounding human never means faking a human: no invented trips, purchases, family stories, "I tested" or "my neighbor". Raheel's byline and "researched from specs, prices and owner feedback" stay. The How we review page keeps saying guides are researched and published on a schedule.
- Sound like a knowledgeable friend explaining it over coffee. Use contractions, plain words and short paragraphs (1-3 sentences). Mix very short sentences with longer ones.
- Open with the answer itself: a pick, a number or a yes/no. No labels like "The short answer:", no "Whether you're...", no scene-setting.
- Have a view and say why, from the data: "Pick the AC180 unless you need the 2,000W surge; it costs $250 less and the fan is quieter at night." Say plainly what you'd skip and when the cheap option is enough.
- Be specific: real model names, real numbers with units, the exact condition ("in a 15 ft garage at 20°F"). Cut any sentence that would fit in a guide about a different product.
- Vary structure by guide type and topic. Not every guide gets "Quick picks", "Good for / Skip it if" bullets and the same section order. Name sections after the reader's real question. Use prose for reasoning and tables for comparing; don't bullet everything.
- Bold at most one key figure per section. Avoid em dashes; use commas, colons or full stops.
- Banned (style_check.py enforces): "the short answer", "whether you're", "when it comes to", "it's worth noting", "keep in mind", "let's dive", "delve", "navigate", "the world of", "game-changer", "seamless", "robust", "elevate", "crucial", "peace of mind", "hassle-free", "in conclusion", "overall,", "that said,", "not just X but Y", "boasts", "ensure that", "cutting-edge". Also no closing summary paragraph that repeats the intro.
- Show the work the way a person would: "We added up the filters: $89 a year at Waterdrop's price on Dec 12." Admit gaps: "Neither brand publishes fan noise, so we couldn't compare it."
- Title length: keep the front-matter title to about 60 characters with the searcher phrase first (Google cuts the rest); the build drops the site-name suffix on long titles. Refreshes shorten older long titles.
- FAQ answers are 1-3 plain sentences that don't repeat the body word for word.
- Before committing, run `python3 style_check.py src/guides/<slug>.md` and fix every FIX line (WARN lines are judgement calls). Then read the opening and one middle section out loud in your head: if it sounds like a brochure or a chatbot, rewrite it.
