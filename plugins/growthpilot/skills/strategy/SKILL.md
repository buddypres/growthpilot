---
name: strategy
description: Build a complete digital marketing strategy and 90-day roadmap for a client covering SEO, AEO, GEO, local, content, social, paid ads, email, CRO and analytics — positioning, channel mix, budget split, KPIs and a week-by-week plan. Use for "marketing strategy", "90-day plan", "growth plan", "where do we start", "proposal for a new client".
argument-hint: "[horizon, e.g. 90 days | 12 months] [focus]"
user-invocable: true
---

# Digital marketing strategy

Request: `$ARGUMENTS` (default: 90-day plan). Follow `../../references/workspace.md`.

1. **Situation:** read the profile and every existing file in `audits/`. If no audit, SEO or
   GEO baseline exists, run quick versions first (`seo-audit` on key templates, a 10-prompt
   `geo` spot check, `competitors` overview) — say that you did.
2. **Positioning:** audience → problem → promise → proof → differentiator. One-line value
   proposition and messaging pillars.
3. **Funnel & channel mix:** for awareness / consideration / conversion / retention, which
   channels and why, given budget, sales cycle and where the audience searches (Google, AI
   assistants, social, communities, marketplaces).
4. **Channel plans** (one short section each): SEO (technical, content clusters, links), AEO
   (answer content, schema), GEO (entity, citation assets, off-site sources), local (if
   relevant), social, paid, email/CRM, CRO, analytics/tracking.
5. **Budget split** with a rationale and a test reserve; **KPIs** per stage with leading and
   lagging indicators and realistic targets (SEO/GEO compound over 3–6+ months — say so).
6. **Roadmap:** week-by-week for the first 30 days, then by fortnight; owner, effort, dependency.
7. **Risks & assumptions.**

Save to `audits/YYYY-MM-DD-strategy.md` and log it. For a prospect/proposal, offer to publish it
as a shareable page.
