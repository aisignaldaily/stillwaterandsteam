# Stillwater & Steam (stillwaterandsteam.com)

Affiliate review site: home saunas, cold plunges, massage chairs, contrast therapy. Owner: Raheel (raheelsohail@gmail.com, America/Chicago). Full strategy: Claude doc "High-Ticket Affiliate Marketing Strategy (AI-Driven)" (https://claude.ai/artifact/BecHAxMmC8h8fnaNp9Env4). Design reference: https://claude.ai/artifact/V2XLadsX2bu33Caw7jdx7S

## How the site works
- Static site. Edit sources, run `python3 build.py`, commit BOTH sources and `public/`, push to `main`.
- Cloudflare Pages serves `public/` (no build command). Pushing to `main` deploys in ~1 minute.
- `src/pages/*.html`: page bodies with front matter (title, description). `{{guides:<hub>}}`, `{{guides:all}}`, `{{latest:N}}` insert guide cards.
- `src/guides/<slug>.md`: articles. Front matter: title, description, hub (saunas|cold-plunges|massage-chairs|contrast-therapy), type (Buying guide|Comparison|How-to|Deals|Review), date, updated (YYYY-MM-DD), minutes, optional `draft: true`.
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
Launch priority: RecoSauna, Sweat Kingdom, Momentum98, Healing Sauna, Sunlighten, JNH Lifestyles, Plunge, Plunge Chill, Ice Barrel, Aquavoss, Sun Home, Heat Healer; massage chairs: Prime Massage Chairs, Human Touch, Osaki. Apply once 8–10 guides are live. Amazon only from month 2–3.
