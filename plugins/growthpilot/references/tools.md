# Data sources and tools

Use the best source that is actually available in the session. Check by looking at the
available tools (or with ToolSearch for deferred ones) — never claim a tool exists without checking.

| Need | Preferred | Fallbacks |
|---|---|---|
| Keyword volumes, difficulty, SERPs, ranked keywords, backlinks, domain overview | OpenSEO MCP (`research_keywords`, `get_keyword_metrics`, `get_serp_results`, `get_ranked_keywords`, `get_domain_overview`, `get_backlinks_overview`…) | Ahrefs / Similarweb / Semrush MCPs if connected; WebSearch for SERP checks (label volumes as unknown) |
| Site crawl & technical audit | OpenSEO `run_site_audit` → `get_audit_issues`, `get_audit_pages`, `get_audit_lighthouse` | Fetch pages (WebFetch agent / built-in browser), robots.txt, sitemap.xml; local codebase if the site's code is in the working directory |
| Search Console / GA4 | OpenSEO `get_search_console_performance`, `get_google_analytics_*` | User-supplied CSV exports |
| AI visibility (GEO) | OpenSEO `run_ai_visibility_check`, `get_ai_visibility_results`, `get_ai_visibility_sources`, `get_ai_visibility_trend` | Manual prompt testing: run the prompts via WebSearch and record which brands/sources are cited; label as a manual sample |
| Local SEO | OpenSEO `get_business_profile`, `get_business_reviews`, `get_local_rank_grid`, `search_local_businesses` | Manual GBP review via browser |
| Indexing | OpenSEO `inspect_urls`, `submit_indexnow_urls` (ask before submitting) | — |
| Email drafts, calendar | Gmail / Google Calendar MCPs — **draft only**, never send without explicit approval | Save as markdown |
| Social publishing | Postiz / platform MCPs — **schedule or post only with explicit approval** | Save as markdown |
| Design assets | Canva / Adobe MCPs if connected | Write a design brief |

## Cost & safety rules
- OpenSEO uses credits: estimate first (`estimate_*` tools) for rank trackers and AI-visibility
  batches, and ask the user before anything over ~2,000 credits.
- Publishing, sending, posting, submitting URLs, launching or changing ad spend, and changing
  account settings always need the user's explicit yes in chat.
- Never enter passwords, payment details or API keys into any site or form.
