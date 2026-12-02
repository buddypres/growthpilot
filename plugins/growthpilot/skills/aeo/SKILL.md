---
name: aeo
description: Answer Engine Optimization — win featured snippets, People Also Ask, voice answers and Google AI Overviews by mining real questions and rewriting pages into answer-ready, schema-backed content. Use for "AEO", "featured snippet", "People Also Ask", "FAQ", "voice search", "AI Overviews", "optimise this page for answers".
argument-hint: "[url to optimise, or a topic/cluster]"
user-invocable: true
---

# AEO — answer engine optimization

Target: `$ARGUMENTS`. Follow `../../references/workspace.md` and apply
`../../references/aeo-geo-playbook.md` sections 1, 2 and 6.

## Steps
1. **Question mining** for the topic: SERP PAA and features (`get_serp_results` /
   WebSearch), Search Console queries with question words, autocomplete-style variants,
   Reddit/Quora threads, and the client's FAQs/support content. Group into 5–15 core questions.
2. **SERP feature check** per core question: who owns the snippet/AI Overview now, its format
   (paragraph/list/table), and its length. That's the format to beat.
3. **Page diagnosis** (if a URL was given): does each question have a heading + direct 40–60
   word answer? Is the answer in raw HTML? Schema present and valid? Author/date/E-E-A-T?
4. **Rewrite**: produce the optimised outline and the actual answer blocks — question as H2/H3,
   direct answer first, then supporting detail, list or table where the SERP uses one. Keep the
   client's voice. Add a genuine FAQ section only where questions aren't covered above.
5. **Schema:** generate FAQPage / HowTo / Article JSON-LD (via the `schema` skill rules) that
   matches the visible text exactly.
6. **Voice & local:** concise spoken-style answers for "near me"/how-to queries; ensure NAP and
   hours are consistent if local.

## Deliverable
Save to `content/YYYY-MM-DD-aeo-<slug>.md`: question map (question → current owner → format →
our answer), before/after content blocks ready to paste, JSON-LD, and a measurement plan
(snippet tracking, PAA presence, CTR change in Search Console after 4–6 weeks).
