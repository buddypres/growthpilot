---
name: geo
description: Generative Engine Optimization — measure and improve how often ChatGPT, Perplexity, Gemini, Claude, Copilot and Google AI Mode mention, recommend and cite the client. Builds a tracked prompt set, benchmarks share of voice vs competitors, finds the sources AI cites, and produces an entity, content and off-site plan. Use for "GEO", "AI visibility", "show up in ChatGPT", "LLM SEO", "AI search ranking", "why does ChatGPT recommend competitors".
argument-hint: "[baseline | track | plan | prompt '<question>']"
user-invocable: true
---

# GEO — generative engine optimization

Mode: `$ARGUMENTS` (default: `baseline`). Follow `../../references/workspace.md`, apply
`../../references/aeo-geo-playbook.md` (all sections), check sources in `../../references/tools.md`.

## baseline (first run for a client)
1. **Prompt set.** Build 20–50 prompts in `ai-prompts.md` across: category ("best <category>
   for <persona>"), comparison ("<client> vs <competitor>", "alternatives to <competitor>"),
   problem/solution, brand ("is <client> legit / reviews"), local ("best <service> in <city>").
   Use the language real buyers type. OpenSEO `generate_ai_visibility_prompts` /
   `research_ai_visibility_prompts` can propose candidates — review them.
2. **Run.** With OpenSEO: `estimate_ai_visibility_cost` → show the cost and get a yes →
   `run_ai_visibility_check` → `get_ai_visibility_results`, `get_ai_visibility_sources`.
   Without it: run a manual sample (10–15 prompts) via web search, recording what answer
   engines surface, and label it clearly as a manual sample.
3. **Score** per prompt and engine: mentioned (Y/N), rank in answer, cited/linked, sentiment,
   competitors mentioned. Compute **AI share of voice** for the client and each competitor.
4. **Source analysis:** which domains and pages get cited most (review sites, listicles,
   Reddit, Wikipedia, competitors' guides)? Those are the targets.
5. **Entity audit:** is the brand description consistent across site, schema `sameAs`, GBP,
   LinkedIn, Crunchbase, Wikidata, directories? Do AI answers describe the brand correctly?
   Record any hallucinations or outdated facts.
6. **Technical:** AI-crawler rules in robots.txt, Bing indexing, server-rendered content,
   llms.txt (optional).

## plan
A 90-day GEO plan in three tracks, each item with owner, effort and expected effect:
- **On-site:** answer-ready pages for prompts where the client is missing; comparison and
  "best X for Y" pages; original data/stats assets; author E-E-A-T; schema.
- **Entity:** fix inconsistent descriptions; Organization schema with `sameAs`; profiles.
- **Off-site:** outreach list built from the cited sources (listicle inclusion, review
  platforms, PR, expert quotes, community participation — no spam or fake reviews).

## track
Re-run the saved prompt set (or `get_ai_visibility_trend`), compare with the last run, and
report movement in share of voice, new/lost citations and which actions likely drove it.
Offer `set_ai_visibility_schedule` for monthly runs (show the cost).

## prompt '<question>'
Spot-check one prompt: what answer engines say, who is cited, and what it would take for the
client to be included.

## Deliverable
Save to `audits/YYYY-MM-DD-geo-<mode>.md`: summary (share of voice vs competitors), prompt
results table, top cited sources, entity issues, prioritised plan. Be explicit that AI
answers vary run to run.
