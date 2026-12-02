# AEO & GEO playbook

**SEO** gets pages ranked. **AEO** (Answer Engine Optimization) gets the brand's content chosen
as *the answer* — featured snippets, People Also Ask, voice assistants, Google AI Overviews.
**GEO** (Generative Engine Optimization) gets the brand *mentioned, recommended and cited* by
LLM assistants — ChatGPT, Perplexity, Gemini, Claude, Copilot, AI Mode.

They share one foundation: crawlable, trustworthy, clearly structured content about a
well-defined entity. Do the SEO basics first; AEO/GEO amplify them.

## 1. Answer-ready content (AEO)
- Lead every section with a **direct answer in 40–60 words**, then expand. The heading is the
  question in the user's words ("How much does X cost?").
- One idea per section; use lists for steps, tables for comparisons, definitions in one sentence.
- Mine questions from: People Also Ask, autocomplete, Reddit/Quora/forums, support tickets,
  sales calls, Search Console queries containing who/what/why/how/best/vs/cost.
- Add FAQ blocks only for real questions with genuine answers (no keyword stuffing).
- Snippet formats: paragraph (definition/why), list (steps/best-of), table (comparisons/pricing).
- Voice: conversational long-tail, concise answers, local intent ("near me", opening hours).

## 2. Extractability (both)
- Server-rendered HTML for main content; no answers hidden in tabs/JS-only/images.
- Clean heading hierarchy, descriptive alt text, captions on charts.
- Schema (JSON-LD): Organization, WebSite, Article/BlogPosting (author + dates), FAQPage,
  HowTo, Product/Offer/Review, LocalBusiness, BreadcrumbList, Person for authors. Schema must
  match visible content.
- Show "last updated" dates and keep facts fresh — LLM retrieval favours recent, dated content.

## 3. Entity clarity (GEO core)
- One canonical, consistent description of the brand (name, category, what it does, for whom,
  where) repeated on: About page, homepage, Organization schema with `sameAs`, Google Business
  Profile, LinkedIn, Crunchbase, Wikidata (if notable), directories, social bios.
- Clear topical association: the brand should be repeatedly connected to its category terms
  ("<brand> is a <category> for <audience>").
- Author entities: real experts with bios, credentials and profiles (E-E-A-T).

## 4. Citation-worthiness (GEO)
LLMs cite sources that add something unique. Create:
- Original data/statistics (surveys, benchmarks, anonymised customer data) with a quotable
  headline number.
- Definitive guides, glossaries, comparison pages ("X vs Y", "best X for Y"), pricing pages
  with real numbers, clear methodology.
- Quotable sentences: specific, factual, attributed claims; cite your own sources.
- Studies show adding statistics, citations and expert quotations measurably increases
  inclusion in generative answers — prefer these over fluff.

## 5. Third-party presence (GEO off-site)
LLMs lean heavily on what *others* say. Work on:
- Listicles and "best X" roundups in the niche (outreach / PR to get included).
- Review platforms (G2, Capterra, Trustpilot, Google reviews, industry directories).
- Reddit, Quora, YouTube, LinkedIn — genuine expert participation, no spam.
- Digital PR, podcasts, guest expert quotes, Wikipedia-eligible coverage.
- Use `get_ai_visibility_sources` (or manual checks) to see **which domains the AI answers
  cite** for the client's prompts — those are the outreach targets.

## 6. Crawler access
- robots.txt: decide deliberately on AI crawlers — `GPTBot`, `OAI-SearchBot`, `ChatGPT-User`,
  `PerplexityBot`, `ClaudeBot`, `Claude-SearchBot`, `Google-Extended`, `Applebot-Extended`,
  `CCBot`. Blocking search/retrieval bots (OAI-SearchBot, PerplexityBot, Claude-SearchBot)
  removes the site from those answer engines; blocking training bots is a separate choice.
- Bing indexing matters (Copilot and ChatGPT search use Bing-derived data): verify Bing
  Webmaster Tools, submit sitemaps, use IndexNow.
- `llms.txt` (optional, emerging convention): a markdown index of the site's key pages for
  LLMs. Low cost, unproven impact — offer it, don't oversell it.

## 7. Measuring GEO
- Maintain a prompt set (20–100 prompts) in `ai-prompts.md`: category ("best X for Y"),
  comparison ("X vs Y"), problem ("how do I fix Z"), brand ("is <brand> good"), local.
- Track per engine: brand **mentioned?** position in answer, **cited/linked?**, sentiment,
  competitors mentioned, sources cited. Share of voice = brand mentions / total brand mentions.
- Re-run monthly; AI answers are volatile, so report trends over several runs, not single answers.
- Connect to business: AI referral traffic in GA4 (chatgpt.com, perplexity.ai, gemini.google.com,
  copilot.microsoft.com, claude.ai referrers).
