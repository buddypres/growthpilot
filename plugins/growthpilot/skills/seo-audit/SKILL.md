---
name: seo-audit
description: Technical and on-page SEO audit of a client website (or one URL / section), with evidence for every finding, AEO/GEO readiness checks, and a prioritised fix plan. Use for "audit the site", "SEO health check", "why isn't it ranking", "check this page".
argument-hint: "[url or section — defaults to the active client's site]"
user-invocable: true
---

# SEO audit

Target: `$ARGUMENTS` (empty → the active client's website). Follow
`../../references/workspace.md` and read the client profile first. Use
`../../references/seo-checklist.md` as the checklist and `../../references/tools.md` for sources.

## Steps
1. **Scope.** Whole site, a section, or one page? For a whole site with OpenSEO available, start
   `run_site_audit` (check `list_site_audits` for a recent one first) and poll
   `get_audit_status` only while you do the manual checks below.
2. **Manual baseline** (always — it catches what crawlers miss): fetch `robots.txt`,
   `sitemap.xml`, the homepage and 3–9 representative templates (service/category, product,
   article, location, contact). For each, record status, title, meta description, H1,
   canonical, robots meta, schema types, word count, internal links, and whether main content
   is in the raw HTML.
3. **Crawl results.** `get_audit_issues`, `get_audit_pages`, `get_audit_lighthouse` → group
   issues by root cause (one template bug = one finding, list affected URL count).
4. **Search data** (if connected): `get_search_console_performance` for top pages/queries, pages
   with high impressions + low CTR (title/snippet fixes), queries ranking 4–15 (quick wins);
   `inspect_urls` for key pages' index status.
5. **Authority:** `get_backlinks_overview` vs 2 competitors from the profile.
6. **AEO/GEO readiness:** question-led headings with direct answers, Organization/Article/FAQ
   schema, author E-E-A-T, AI-crawler rules in robots.txt, Bing indexing, llms.txt.

## Deliverable
Save to `audits/YYYY-MM-DD-seo-audit.md`:
1. **Executive summary** — health score (0–100, explain how you scored it), 3 sentences, top 5 fixes.
2. **Findings table** — ID, area, issue, evidence (URLs/values), severity, impact, effort (S/M/L), fix.
3. **Quick wins (this week)**, **Projects (this quarter)**.
4. **Developer tickets** — one per root cause with acceptance criteria.
5. **Not checked / data gaps.**

Never report a finding you didn't observe. If a check couldn't run, say so.
