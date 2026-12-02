---
name: local-seo
description: Local SEO for location-based clients — Google Business Profile audit, local rank grid, reviews and review responses, NAP citation consistency, location pages and local AI visibility. Use for "local SEO", "Google Business Profile", "map pack", "near me", "reviews", "citations".
argument-hint: "[location or keyword]"
user-invocable: true
---

# Local SEO

Target: `$ARGUMENTS`. Follow `../../references/workspace.md`.

1. **GBP audit** (OpenSEO `get_business_profile`, `get_business_updates`,
   `get_google_business_questions`, or manual): primary/secondary categories
   (`list_business_categories`), name compliance, hours, services, products, photos, posts
   cadence, Q&A, attributes, booking links.
2. **Rankings:** `get_local_rank_grid` / `get_local_serp_results` for 3–5 money keywords;
   identify weak areas of the grid and who wins there (`search_local_businesses`).
3. **Reviews:** `get_business_reviews` → rating, volume and velocity vs top 3 competitors,
   themes in positive/negative reviews, response rate. Draft replies to unanswered reviews in
   the brand voice (drafts only — the client posts them). Suggest a compliant review-request
   process (no incentives, no gating).
4. **NAP & citations:** check consistency on the website, GBP, Apple Maps, Bing Places,
   Facebook, Yelp and the top industry directories; list fixes.
5. **On-site:** location pages with unique content, embedded map, LocalBusiness schema,
   local internal links, city + service title tags.
6. **Local AI visibility:** spot-check "best <service> in <city>" in AI answers (see `geo`).

Save to `audits/YYYY-MM-DD-local-seo.md` with a 30-day action list and GBP post ideas for
the next 4 weeks. Log it.
