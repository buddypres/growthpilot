# GrowthPilot — the One-Man-Army SEO Agency

An AI SEO, AEO, GEO and digital marketing agency in a Claude Code plugin. It includes 19
specialist agents, 16 skills, a workspace for each client, and copy-paste prompts that take a
client from Day 1 to the top of Google and into AI answers.

## What's inside

| Folder | What it is |
|---|---|
| [`plugins/growthpilot`](plugins/growthpilot/README.md) | The plugin: 16 skills (`/growthpilot:*`), 19 agents, shared playbooks |
| [`prompts/01-agent-prompts.md`](prompts/01-agent-prompts.md) | A professional prompt for every agent |
| [`prompts/02-day-1-to-rank-1-playbook.md`](prompts/02-day-1-to-rank-1-playbook.md) | 25 prompts in order, from onboarding to rank #1, plus the monthly loop |
| [`prompts/03-one-man-army-agency-os.md`](prompts/03-one-man-army-agency-os.md) | Running the agency solo: daily routine, sales, proposals, packages, scaling |

## The 18 service agents

| # | Service | Agent |
|---|---|---|
| 01 | AI SEO & GEO | `ai-seo-geo-specialist` |
| 02 | Content & Copywriting | `content-copywriter` |
| 03 | Web Design & Dev | `web-design-dev` |
| 04 | Social Media Marketing | `social-media-marketer` |
| 05 | Paid Ads & Analytics | `paid-ads-analyst` |
| 06 | Video Marketing & YouTube SEO | `video-youtube-seo` |
| 07 | Influencer & Creator Marketing | `influencer-creator-marketer` |
| 08 | Digital PR & Brand Mentions | `digital-pr-specialist` |
| 09 | Reviews & Reputation Management | `reputation-manager` |
| 10 | Local SEO & Google Business Profile | `local-seo-specialist` |
| 11 | AI Chatbots & WhatsApp Automation | `chatbot-automation-builder` |
| 12 | Email & Marketing Automation | `email-automation-specialist` |
| 13 | E-commerce & AI Shopping Optimization | `ecommerce-ai-shopping` |
| 14 | AI Visibility Audit | `ai-visibility-auditor` |
| 15 | AI Citation Monitoring | `ai-citation-monitor` |
| 16 | White-Label AEO & GEO for Agencies | `white-label-delivery` |
| 17 | AI Search Training & Workshops | `ai-search-trainer` |
| 18 | Industry AI Visibility Packages | `industry-packages` |
| — | Technical SEO audit | `seo-auditor` |

## Install

In Claude Code:

```
/plugin marketplace add <your-github-username>/<this-repo-name>
/plugin install growthpilot@growthpilot-marketplace
```

From a local copy instead: `/plugin marketplace add <path-to-this-folder>`.

## Quick start

```
/growthpilot:client new acme https://acme.com
/growthpilot:assistant build a 90-day plan for acme
```

Then follow [the Day 1 → Rank #1 playbook](prompts/02-day-1-to-rank-1-playbook.md).

## Principles

- Evidence over claims: every metric comes from a tool or is labelled an estimate.
- No guaranteed rankings or AI citations, and no fake reviews, spam or disguised paid links.
- Nothing is published, sent, posted or spent without your explicit approval.
- Client data stays in local workspaces (`growthpilot/`), which git ignores.
