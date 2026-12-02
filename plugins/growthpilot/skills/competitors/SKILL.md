---
name: competitors
description: Competitive analysis across SEO, AI visibility, content, social, ads and positioning — who the real search competitors are, what they rank and get cited for, their messaging and offers, and the gaps the client can win. Use for "competitor analysis", "what are competitors doing", "gap analysis", "how do we compare".
argument-hint: "[competitor domains, or leave empty to use the profile]"
user-invocable: true
---

# Competitor analysis

Competitors: `$ARGUMENTS` (empty → profile list; also discover true SERP competitors with
OpenSEO `find_serp_competitors`). Follow `../../references/workspace.md`.

For the client and each competitor (max 5):
1. **Search footprint:** `get_domain_overview`, `get_ranked_keywords` (top pages, top terms),
   `get_backlinks_overview`. Keyword gap: terms ≥2 competitors rank for, the client doesn't.
2. **AI visibility:** mentions and citations from the latest `geo` run, or a spot check.
3. **Content:** formats and topics that drive their traffic; publishing cadence; original
   research assets; comparison pages.
4. **Positioning & offers:** homepage promise, pricing, guarantees, proof, CTAs (fetch pages).
5. **Paid & social** (public signals only — e.g. Meta Ad Library, Google Ads Transparency
   Center, their social profiles): channels, angles, offers, cadence.
6. **Reviews:** rating/volume and recurring complaints = positioning openings.

Deliverable `audits/YYYY-MM-DD-competitors.md`: comparison table, each competitor's strengths
to respect and weaknesses to exploit, top 10 gap opportunities (keyword, content, AI prompt,
messaging) ranked by impact. Only public information — no scraping behind logins.
