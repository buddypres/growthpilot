# Day 1 → Rank #1: the client playbook in prompts

This is the exact sequence for taking a client from onboarding to the top of Google and into
AI answers, using only GrowthPilot agents. Run the prompts in order and copy-paste each
one. Replace `{{CLIENT}}`, `{{WEBSITE}}`, `{{SERVICE}}`, `{{CITY}}` and `{{COMPETITORS}}`.

> **Honest expectations (tell clients this too):** nobody can guarantee position #1 or an AI
> citation. Google and AI engines decide. What this playbook guarantees is that you do the
> right work in the right order and measure it. Typical timelines:
> - **Local / low competition:** first page in 1–3 months, top 3 in 3–6 months.
> - **Medium competition:** 3–6 months for first page, 6–12 months for top 3.
> - **High competition (national, finance/health/legal):** 6–18 months.
> - **AI answers:** first mentions often within 4–12 weeks of entity, content and citation
>   work; they fluctuate run to run.
>
> Fastest wins are always keywords where the client already ranks 4–15.

---

## PHASE 0 — Day 1: Onboard and baseline

### Day 1 · Prompt 1 — Create the client
```text
/growthpilot:client new {{CLIENT}} {{WEBSITE}}
```
Answer its questions in one message (industry, cities, 90-day goal, offers, 3 competitors,
tone, budget).

### Day 1 · Prompt 2 — Connect data
```text
For {{CLIENT}}: check which data tools are connected (OpenSEO, Search Console, GA4).
Create or link the OpenSEO project for {{WEBSITE}}, connect the Search Console property and the
GA4 property, and record the IDs in profile.md under "Connected data sources".
Tell me exactly what I need to authorise on my side.
```

### Day 1 · Prompt 3 — Snapshot "Day 0" numbers
```text
For {{CLIENT}}: record the Day-0 baseline in reports/day-0-baseline.md — organic clicks,
impressions, average position (last 28 days), number of ranking keywords and in top 3/10/20,
referring domains, Google reviews count and rating, and current positions for these money
keywords: {{KEYWORD_1}}, {{KEYWORD_2}}, {{KEYWORD_3}}. Every number from a tool, with its source.
This file is what we prove results against.
```

---

## PHASE 1 — Days 2–7: Diagnose everything (run in parallel)

### Day 2 · Prompt 4 — Full audit in parallel
```text
For {{CLIENT}}, run these in parallel and then merge the results:
- seo-auditor agent: full technical + on-page audit of {{WEBSITE}}.
- ai-visibility-auditor agent: AI visibility baseline with 40 prompts vs {{COMPETITORS}}
  (estimate credits and ask me if over 2,000).
- /growthpilot:competitors for {{COMPETITORS}} plus the real SERP competitors.
When all three finish, write audits/YYYY-MM-DD-master-diagnosis.md: the 10 highest-impact
problems and opportunities across SEO, AI visibility and competitors, ranked by
impact ÷ effort.
```

### Day 3 · Prompt 5 — Keyword map and the "money list"
```text
/growthpilot:keywords {{SERVICE}}, {{SERVICE}} {{CITY}}, plus every service in profile.md
Then give me the "money list": the 20 keywords to win first, chosen by business value ×
winnability. Mark quick wins (we already rank 4–15), and which page each one maps to (existing
or new). Flag any cannibalisation.
```

### Day 4 · Prompt 6 — Local foundation (local businesses only)
```text
Use the local-seo-specialist agent for {{CLIENT}}, locations {{CITIES}}: full GBP audit, rank
grid for the money keywords, NAP/citation fixes, and 4 GBP posts. Give me the GBP fixes as a
checklist I can complete today.
```

### Day 5 · Prompt 7 — The 90-day battle plan
```text
/growthpilot:strategy 90 days
Use the master diagnosis and the money list. I want a week-by-week plan for weeks 1–4 and
fortnightly after that, with every task assigned to a GrowthPilot agent or to me/the client,
and the KPI targets for day 30, 60 and 90.
```

### Day 6–7 · Prompt 8 — Client kickoff pack
```text
For {{CLIENT}}: turn the master diagnosis and the 90-day plan into a client kickoff pack:
1-page summary of where they stand, what we'll do in 90 days, what we need from them
(access, approvals, expert time, photos, reviews), and the reporting schedule.
Offer to publish it as a shareable page.
```

---

## PHASE 2 — Days 8–30: Fix the foundation and win the quick wins

### Week 2 · Prompt 9 — Critical technical fixes
```text
From the latest seo-audit for {{CLIENT}}: write developer tickets for every Critical and High
issue with acceptance criteria. If the site's code is in this folder, use the web-design-dev
agent to implement and test the fixes here (no deploy without my OK).
Then re-check each fixed URL and mark the ticket done in the audit file.
```

### Week 2 · Prompt 10 — Quick-win page optimisation
```text
For {{CLIENT}}: take every money keyword where we rank 4–15. For each target page, use the
content-copywriter agent to refresh it: better title/meta for CTR, answer-first sections
covering what the top 3 cover and we don't, internal links from 3–5 related pages, FAQ and
schema. Give me paste-ready before/after changes, one file per page.
```

### Week 2 · Prompt 11 — Schema and entity foundation
```text
For {{CLIENT}}: /growthpilot:schema for the homepage (Organization + WebSite with sameAs to
every official profile), every service page and the about/team pages (Person for experts).
Then list every place the brand description is inconsistent (site, GBP, LinkedIn, directories,
social bios) and write the one canonical description to use everywhere.
```

### Week 3 · Prompt 12 — AEO on the money pages
```text
/growthpilot:aeo for {{CLIENT}}'s top 5 money pages.
Mine the real questions (PAA, Search Console, forums), find who owns each snippet/AI Overview
today and in which format, and rewrite our sections to beat them.
```

### Week 3–4 · Prompt 13 — First content sprint
```text
For {{CLIENT}}: from the money list, pick the 4 new pages that would bring the most leads
(service, location, comparison or cost pages first — then guides).
Run the content-copywriter agent on all 4 in parallel. Each must include original insight
placeholders for the client and valid schema.
```

### Week 4 · Prompt 14 — Reviews engine on
```text
Use the reputation-manager agent for {{CLIENT}}: build the compliant review-request system
(timing, templates, links, staff script) and draft replies to every unanswered review.
Goal: beat the review velocity of the top 3 local competitors.
```

### Day 30 · Prompt 15 — 30-day check
```text
/growthpilot:report last 30 days for {{CLIENT}}
Compare everything with reports/day-0-baseline.md. Then tell me honestly: what's working,
what isn't, and what we change in the plan for days 31–60.
```

---

## PHASE 3 — Days 31–60: Build authority (Google + AI trust)

### Week 5 · Prompt 16 — Topical authority clusters
```text
For {{CLIENT}}: for our 2 most valuable money keywords, build full topic clusters: one pillar
page + 6–10 supporting articles answering every sub-question, all interlinked.
Use /growthpilot:content brief for each, then the content-copywriter agent to write the first
4 in parallel. Add them to the content calendar.
```

### Week 5 · Prompt 17 — Digital PR campaign #1
```text
Use the digital-pr-specialist agent for {{CLIENT}}: build PR campaign #1 around one
data-led story. Target list = domains AI engines cite for our prompts + the sites linking to
{{COMPETITORS}} but not to us. 15 personalised pitches (drafts), press release, expert-quote
templates, and link reclamation requests.
```

### Week 6 · Prompt 18 — GEO cycle #1
```text
Use the ai-seo-geo-specialist agent for {{CLIENT}}: run GEO cycle #1. Compare with the Day-2
AI baseline. Prioritise prompts where competitors are recommended and we're not, rewrite the
5 pages most likely to be cited, and give me the 20-domain citation outreach list.
```

### Week 7 · Prompt 19 — Video + social amplification
```text
For {{CLIENT}}, in parallel:
- video-youtube-seo agent: 4 videos answering our top money-keyword questions, with scripts,
  titles, chapters, Shorts cuts and on-site embed plan.
- social-media-marketer agent: next month's calendar repurposing the new pillar, articles
  and videos.
```

### Week 8 · Prompt 20 — Internal linking and decay check
```text
For {{CLIENT}}: map internal links across all money pages and new cluster articles. Find
orphan pages, pages with too few internal links, and anchors that don't use the target
topics. Give me an exact link-insertion list (source URL, anchor text, target URL, sentence
to add). Also flag any page whose clicks fell more than 20% since Day 0.
```

### Day 60 · Prompt 21 — 60-day check
```text
/growthpilot:report last 30 days for {{CLIENT}}, compared with day 0 and day 30.
For each money keyword: position on day 0, 30, 60, and the reason it moved or didn't.
Adjust the plan for days 61–90.
```

---

## PHASE 4 — Days 61–90: Push from page 1 to the top 3

### Week 9 · Prompt 22 — "Stuck on page 1" analysis
```text
For {{CLIENT}}: for every money keyword in positions 2–10, compare our page against each
result above us: content depth, answer quality, freshness, page experience, internal links,
referring domains to the page, E-E-A-T signals, SERP features, and click-through rate.
For each keyword tell me the single biggest gap and the exact action that closes it.
```

### Week 10 · Prompt 23 — Close the gaps
```text
For {{CLIENT}}: execute the actions from the "stuck on page 1" analysis. Run the content
refreshes with the content-copywriter agent in parallel, and give me the link/PR targets for
pages that need more authority (digital-pr-specialist agent).
```

### Week 11 · Prompt 24 — CTR attack
```text
For {{CLIENT}}: from Search Console, list pages with high impressions and below-average CTR
for their position. Write 3 title + meta description variants for each (benefit, number,
question). Recommend which to test first. Check where rich results (FAQ, review, video,
product) could improve the snippet.
```

### Week 12 · Prompt 25 — 90-day results and next quarter
```text
/growthpilot:report 90 days for {{CLIENT}}, compared with reports/day-0-baseline.md.
Show the before/after table for every money keyword and AI share of voice. Then build the
next 90-day plan: which keywords are now winnable for #1, the next clusters, and the next
PR/GEO campaigns. Offer to publish the client report as a shareable page.
```

---

## PHASE 5 — Day 91+: Hold #1 and expand (monthly loop)

Run every month:
```text
For {{CLIENT}}, run the monthly loop in parallel:
1. ai-citation-monitor agent — AI citations and share of voice for this month.
2. /growthpilot:report for last month vs previous month and day 0.
3. ai-seo-geo-specialist agent — GEO cycle for this month.
4. /growthpilot:content-calendar for next month.
Then give me one merged priority list of max 10 actions for the month.
```

Defend the top spots:
```text
For {{CLIENT}}: for every keyword where we're in the top 3, check what changed in the SERP
this month (new competitors, AI Overview changes, new SERP features), refresh our page's
facts and dates, and add anything new the competitors added. Flag any keyword at risk.
```

---

## Troubleshooting prompts

**Rankings dropped suddenly**
```text
/growthpilot:assistant traffic dropped for {{CLIENT}} around {{DATE}} — diagnose it.
```

**Page not indexed**
```text
For {{CLIENT}}: inspect {{URL}} — index status, canonical, robots, internal links pointing to
it, sitemap inclusion, rendering, duplicate content. Tell me why it's not indexed and the fix.
Ask before submitting anything to IndexNow.
```

**Competitor jumped ahead**
```text
For {{CLIENT}}: {{COMPETITOR}} overtook us for "{{KEYWORD}}". Compare both pages and their
authority, find what they changed recently, and tell me how to win it back.
```

**AI engines say something wrong about the client**
```text
For {{CLIENT}}: AI engines say "{{WRONG_FACT}}". Find which sources they're likely taking it
from, and give me the fix plan: on-site corrections, schema, profiles to update, and sites
to contact.
```
