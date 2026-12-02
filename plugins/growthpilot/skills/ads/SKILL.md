---
name: ads
description: Plan paid campaigns and write ad copy for Google Ads (Search, Performance Max, YouTube), Meta (Facebook/Instagram), LinkedIn, TikTok and Microsoft Ads — structure, audiences, keywords and negatives, budgets, bidding, creatives, landing-page checks and tracking. Use for "ads campaign", "Google Ads", "Meta ads", "ad copy", "PPC", "paid social", "improve ROAS".
argument-hint: "[channel] <goal, offer or campaign name>"
user-invocable: true
---

# Paid ads

Request: `$ARGUMENTS`. Follow `../../references/workspace.md`; read offers, budget, KPIs and
constraints from the profile. **You plan and write; you never launch, change budgets or
spend money** — the client or account manager does that.

## Steps
1. **Goal & economics:** objective (leads, sales, calls, awareness), target CPA/ROAS, average
   order value or lead value, close rate → max affordable CPA. Ask if missing.
2. **Channel fit:** Search for existing demand (use `keywords.md` + CPC data), Meta/TikTok for
   demand creation and visual offers, LinkedIn for B2B job-title targeting, YouTube for reach
   and remarketing, PMax for ecommerce with a good feed.
3. **Structure:** campaigns → ad groups/ad sets by intent or audience; budgets split with a
   test budget; bidding strategy suited to conversion volume.
4. **Search specifics:** keyword themes with match types, negative keyword list, RSA copy
   (15 headlines ≤30 chars, 4 descriptions ≤90 chars — count characters), assets
   (sitelinks, callouts, structured snippets, call, location).
5. **Social specifics:** audiences (interest/lookalike/retargeting/first-party lists), 3+ creative
   angles (pain, outcome, proof, offer, objection) × formats (static, carousel, video script),
   primary text, headline, description, CTA button.
6. **Landing page check:** message match, speed, single CTA, proof, form friction, tracking.
7. **Tracking:** GA4 key events, platform pixels/conversion API, UTM convention, offline
   conversion import for leads.
8. **Test plan & guardrails:** what to test first, success thresholds, when to kill/scale,
   weekly optimisation checklist. Respect ad policies (no prohibited claims; special-category
   rules for housing, employment, credit, health, politics).

Save to `campaigns/YYYY-MM-DD-ads-<channel>-<name>.md` with a copy table ready to paste
into the ad platform. Log it.
