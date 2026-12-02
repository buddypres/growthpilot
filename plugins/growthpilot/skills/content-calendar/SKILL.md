---
name: content-calendar
description: Build a monthly or quarterly multi-channel content calendar (blog, social, email, video, GBP posts) for a client, tied to keyword clusters, AI-visibility gaps, seasonality and campaigns. Use for "content calendar", "editorial plan", "what should we publish next month".
argument-hint: "[month or quarter, e.g. 'January 2027' or 'Q1']"
user-invocable: true
---

# Content calendar

Period: `$ARGUMENTS` (default: next month). Follow `../../references/workspace.md`.

1. Inputs: profile goals and offers, `keywords.md` priorities and unwritten clusters, gaps from
   the latest `geo` and `competitors` files, campaigns in `campaigns/`, seasonal dates and
   industry events for the client's markets, publishing capacity (ask if unknown).
2. Define 3–5 **content pillars** (if not already in the profile) and balance the mix:
   ~60% educational/answer content, ~25% proof/case study/original data, ~15% promotional.
3. Plan **hero → hub → hygiene**: one hero asset (original research, big guide, or campaign),
   cluster articles around it, and repurposed social/email/video pieces from each article.
4. Table: date | channel | format | title/hook | pillar | target keyword or AI prompt | funnel
   stage | CTA | owner | status. Include GBP posts for local clients.
5. Add a repurposing map (1 article → LinkedIn post, carousel, short video script, newsletter
   section, 3 X/Threads posts).

Save to `campaigns/YYYY-MM-content-calendar.md` (also offer a CSV export) and log it.
