---
name: keywords
description: Keyword research, clustering and keyword-to-URL mapping for a client, including question/conversational queries for AEO and prompt ideas for GEO. Use for "keyword research", "what should we rank for", "cluster these keywords", "keyword map", "content gaps".
argument-hint: "[seed topics, a list of keywords, or a competitor domain]"
user-invocable: true
---

# Keyword research & mapping

Input: `$ARGUMENTS`. Follow `../../references/workspace.md`; read the profile (offers, markets,
personas) and existing `keywords.md` so you extend rather than duplicate it.

## Steps
1. **Seeds** from offers, personas' problems, the user's input, and the client's current
   ranking terms (`get_ranked_keywords` / Search Console queries).
2. **Expand** with OpenSEO `research_keywords`, `get_suggested_keywords`,
   `get_domain_keyword_suggestions`, and competitor gaps (`get_ranked_keywords` on 2–3
   competitors → terms they rank for that the client doesn't). Use the client's market
   location/language.
3. **Metrics:** volume, difficulty, CPC, intent (informational / commercial / transactional /
   navigational / local), SERP features (snippet, PAA, AI Overview, local pack, video). Label
   anything not from a tool as "est.".
4. **Cluster** by shared SERP intent: one cluster = one page. Name each cluster by its head term.
5. **Map** each cluster to an existing URL or a new page; flag cannibalisation.
6. **Prioritise:** score = (business value 1–3) × (volume tier 1–3) × (winnability 1–3, from
   difficulty vs client authority and current position). Quick wins = positions 4–15.
7. **AEO/GEO layer:** pull the question variants (who/what/how/best/vs/cost) per cluster and
   draft 1–3 natural-language AI prompts per commercial cluster for `ai-prompts.md`.

## Deliverable
Update `keywords.md` (master map: cluster | head term | supporting terms | intent | volume |
KD | target URL | status | priority) and save the research write-up to
`audits/YYYY-MM-DD-keywords.md` with the top 10 opportunities and recommended next content.
Offer to save the top keywords to OpenSEO (`save_keywords`) or a rank tracker — show the cost
estimate first.
