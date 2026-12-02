# GrowthPilot — AI SEO, AEO, GEO & digital marketing assistant

An agency-grade Claude Code plugin. Each client gets its own workspace (profile, keyword map,
AI prompt set, audits, content, campaigns, reports), and every skill reads it so the work
stays on-brand and builds month over month.

## Install

```
/plugin marketplace add G:\growthpilot-marketplace
/plugin install growthpilot@growthpilot-marketplace
```

Optional: set `GROWTHPILOT_HOME` to a shared folder (e.g. a synced drive) so the whole team
uses the same client workspace. Otherwise data goes in `./growthpilot/` under the folder
you're working in.

## Commands

| Command | What it does |
|---|---|
| `/growthpilot:assistant <request>` | Front door — diagnoses and runs the right skills |
| `/growthpilot:client new\|switch\|list\|update` | Client onboarding and switching |
| `/growthpilot:strategy` | Full digital strategy + 90-day roadmap |
| `/growthpilot:seo-audit [url]` | Technical + on-page audit with dev tickets |
| `/growthpilot:keywords [seeds]` | Research, clusters, keyword → URL map |
| `/growthpilot:aeo [url\|topic]` | Featured snippets, PAA, voice, AI Overviews |
| `/growthpilot:geo [baseline\|track\|plan]` | AI visibility in ChatGPT, Perplexity, Gemini, Claude… |
| `/growthpilot:schema [url]` | JSON-LD structured data |
| `/growthpilot:local-seo` | Google Business Profile, map pack, reviews, citations |
| `/growthpilot:competitors` | SEO, AI, content, ads and positioning gaps |
| `/growthpilot:content brief\|write\|refresh` | Answer-ready articles and pages |
| `/growthpilot:content-calendar [month]` | Multi-channel editorial plan |
| `/growthpilot:social [platforms] <topic>` | Platform-native posts, carousels, video scripts |
| `/growthpilot:ads [channel] <goal>` | Google/Meta/LinkedIn/TikTok campaign plans and copy |
| `/growthpilot:email <type>` | Newsletters, sequences, flows, outreach |
| `/growthpilot:report [period]` | Client-ready monthly report |

You can also just talk normally ("onboard Bloom Dental, bloomdental.com", "why did Acme's
traffic drop?") — Claude picks the matching skill.

## Service agents

There is one agent for each agency service line. Ask for one by name ("use the
reputation-manager agent for Bloom Dental"), or let `/growthpilot:assistant` route the work.
Full mapping, deliverables and prices are in `references/services.md`.

| # | Service | Agent | From |
|---|---|---|---|
| 01 | AI SEO & GEO | `ai-seo-geo-specialist` | $800/mo |
| 02 | Content & Copywriting | `content-copywriter` | $900/mo |
| 03 | Web Design & Dev | `web-design-dev` | $1,500/mo |
| 04 | Social Media Marketing | `social-media-marketer` | $900/mo |
| 05 | Paid Ads & Analytics | `paid-ads-analyst` | $1,000/mo |
| 06 | Video Marketing & YouTube SEO | `video-youtube-seo` | $1,200/mo |
| 07 | Influencer & Creator Marketing | `influencer-creator-marketer` | $1,500/mo |
| 08 | Digital PR & Brand Mentions | `digital-pr-specialist` | $1,500/mo |
| 09 | Reviews & Reputation Management | `reputation-manager` | $600/mo |
| 10 | Local SEO & Google Business Profile | `local-seo-specialist` | $600/mo |
| 11 | AI Chatbots & WhatsApp Automation | `chatbot-automation-builder` | $1,000/mo |
| 12 | Email & Marketing Automation | `email-automation-specialist` | $700/mo |
| 13 | E-commerce & AI Shopping Optimization | `ecommerce-ai-shopping` | $1,200/mo |
| 14 | AI Visibility Audit | `ai-visibility-auditor` | $750 one-off |
| 15 | AI Citation Monitoring | `ai-citation-monitor` | $249/mo |
| 16 | White-Label AEO & GEO for Agencies | `white-label-delivery` | $1,000/mo |
| 17 | AI Search Training & Workshops | `ai-search-trainer` | $1,500/workshop |
| 18 | Industry AI Visibility Packages | `industry-packages` | Package-based |
| — | Deep technical SEO audit (support) | `seo-auditor` | — |

## Data sources
Works best with the OpenSEO connector (keywords, SERPs, site audits, backlinks, Search
Console, GA4, AI visibility, local). Falls back to web fetches and search, labelling anything
unmeasured. See `references/tools.md`.

## Guardrails
- No invented metrics — every number comes from a tool or is labelled an estimate.
- Asks before credit-heavy runs (> ~2,000 OpenSEO credits).
- Never publishes, posts, sends, submits URLs or touches ad spend without your explicit yes.
