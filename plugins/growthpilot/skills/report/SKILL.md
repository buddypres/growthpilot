---
name: report
description: Build a client-ready monthly (or weekly/quarterly) digital marketing report — organic search, AI visibility, local, content, social, ads and email results vs goals, with insights, wins, issues and next month's plan. Use for "client report", "monthly report", "results this month", "performance summary".
argument-hint: "[period, e.g. 'November 2026'] [seo|full]"
user-invocable: true
---

# Client report

Period: `$ARGUMENTS` (default: last full month, full report). Follow
`../../references/workspace.md`. Compare with the previous period **and** the same period
last year where data allows.

## Gather (only what's connected — list what wasn't)
- **Search Console:** clicks, impressions, CTR, avg position; top gaining/losing pages and queries.
- **GA4:** organic sessions, key events/conversions, revenue, landing pages, AI referral
  traffic (chatgpt.com, perplexity.ai, gemini.google.com, copilot.microsoft.com, claude.ai).
- **Rankings:** `get_rank_history` / rank tracker — keywords in top 3/10/20, movers.
- **AI visibility:** `get_ai_visibility_trend` / last two `geo` runs — share of voice, citations.
- **Local:** rank grid, GBP actions, reviews.
- **Backlinks:** new/lost referring domains.
- **Work delivered:** this period's lines in `log.md`.
- Ads/social/email numbers from connected tools or figures the user pastes in.

## Write (for a busy client, not an SEO)
1. **Headline:** 3 bullets — the result vs goal, the biggest win, the main risk.
2. **KPI table:** metric | this period | previous | change | goal | status.
3. **What happened and why** — causes, not just numbers (algorithm updates, seasonality,
   work shipped, tracking issues).
4. **Wins** and **issues** with the evidence.
5. **Work completed** (from the log) and **next period's plan** (top 5 actions with expected impact).
6. Appendix with detailed tables.

Save to `reports/YYYY-MM-<type>.md`. Offer to turn it into a shareable page or slide deck and
an email draft to the client (draft only). Never present an estimate as a measured result.
