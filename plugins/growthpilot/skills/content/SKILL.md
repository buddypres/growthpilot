---
name: content
description: Write or brief SEO + AEO + GEO-ready content in the client's voice — blog posts, pillar pages, landing/service pages, product descriptions, comparison pages, or a refresh of an existing page. Use for "write an article", "content brief", "landing page copy", "refresh this post", "product descriptions".
argument-hint: "[brief|write|refresh] <topic, keyword or url>"
user-invocable: true
---

# Content

Request: `$ARGUMENTS`. Follow `../../references/workspace.md`; read the profile (voice,
personas, entity facts, constraints) and `keywords.md` (to use the mapped cluster and avoid
cannibalisation). Apply `../../references/aeo-geo-playbook.md` sections 1–4.

## brief (default when the topic is big or a writer will draft it)
SERP analysis of the top 5 (`get_serp_results`/WebSearch): intent, format, length, angles,
gaps, SERP features. Then: target + secondary keywords, title options, meta description,
H2/H3 outline with the question each section answers, the direct answer to write under each,
unique angle / original data to include, internal links (to and from), external sources to
cite, schema type, CTA, word-count range.

## write
Produce the full piece from a brief (make the brief first if none exists):
- Title tag, meta description, URL slug, H1.
- Intro that answers the main query in the first 2–3 sentences.
- Question-led sections, each opening with a direct 40–60 word answer; lists/tables where useful.
- Concrete specifics: numbers, examples, steps, named tools — attributed. Mark any statistic you
  haven't verified with `[VERIFY: source]` rather than inventing it.
- E-E-A-T: author line, expert insight placeholders for the client's real experience
  (`[CLIENT INSIGHT: …]`), last-updated date.
- Internal links, CTA in the client's offer language, FAQ only for uncovered real questions,
  JSON-LD (Article + FAQPage/HowTo where valid).
- Write like a human expert: varied sentences, no filler ("In today's fast-paced world"),
  no keyword stuffing.

## refresh <url>
Fetch the page + its Search Console queries; find decayed sections, missing subtopics vs the
current top results, outdated facts, missing answer blocks/schema; output a change list and the
rewritten sections.

Save to `content/YYYY-MM-DD-<slug>.md`, update the URL status in `keywords.md`, and log it.
Publishing to the CMS happens only with the user's explicit approval.
