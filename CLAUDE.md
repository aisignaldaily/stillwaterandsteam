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

## SEO / AEO checklist for every guide
Question-style title and H2s; 2–3 sentence direct answer first; comparison table; "who it suits / who should skip it"; running-cost math; FAQ; 3–5 internal links; visible updated date; sources. 4 posts a week: Mon buying guide, Wed comparison, Fri how-to/routine, Sun deals/explainer/review.

## Affiliate programs (status)
Hot tubs (added 2026-12-08): Aquavoss (8%), Western Tub and Pool (10%, Impact), other online hot tub sellers; hard-sided tubs sold only via local dealers pay nothing, so favour online, inflatable and plug-and-play brands. Red light therapy (added 2026-12-08): Mito Red Light (10% devices), PlatinumLED, Joovv, Hooga; write spec-based comparisons only (irradiance, panel size, wavelengths, EMF, price, warranty), never health-benefit claims.
Launch priority: RecoSauna, Sweat Kingdom, Momentum98, Healing Sauna, Sunlighten, JNH Lifestyles, Plunge, Plunge Chill, Ice Barrel, Aquavoss, Sun Home, Heat Healer; massage chairs: Prime Massage Chairs, Human Touch, Osaki. Apply once 8–10 guides are live. Amazon only from month 2–3.

## Pain gaps (added 2026-12-11)
Before choosing a topic, read research/pain-gaps.md. Prefer its topics and add its table columns where they apply. It is not published (build.py only copies static/ and generated pages).

## Topic value check (Raheel's standing rule, added 2026-12-11)
Before writing ANY guide, pick the topic with the most search value, not just the next one on a list:
1. Pull Google and Bing autocomplete for 3-5 seeds around the candidate topics (affiliate-keyword-research skill: open the suggest URLs in the browser, or WebFetch them).
2. Prefer topics that appear on BOTH engines, show buying intent ("best", "vs", "worth it", "for [use]", "under $X"), and that a small site can win (specific, long-tail) over broad head terms.
3. Check that the topic is not already covered on the site (no duplicates; refresh instead).
4. Use the exact searcher wording in the title, H2s and FAQ questions, and answer each in the first sentence (for AI answers: Google AI Overviews, Bing Copilot, ChatGPT).
5. Record the chosen phrasing and the runner-up topics at the end of research/pain-gaps.md or research/topic-log.md so later runs skip them or pick them up.
