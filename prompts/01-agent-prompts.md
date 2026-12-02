# Professional prompts for every GrowthPilot agent

Copy a prompt, replace the `{{PLACEHOLDERS}}`, and paste it into Claude Code with the
GrowthPilot plugin installed. Every prompt follows the same structure, because it is what
gets consistent, agency-grade output:

**Agent → Client → Goal → Inputs → Scope → Constraints → Deliverable → Definition of done**

> **Before any prompt:** the client must exist. Run
> `/growthpilot:client new {{CLIENT}} {{WEBSITE}}` once and answer its questions. Every
> agent reads that profile, so the better the profile, the better every result.

### Placeholders used
| Placeholder | Example |
|---|---|
| `{{CLIENT}}` | bloom-dental |
| `{{WEBSITE}}` | https://bloomdental.com |
| `{{CITY}}` / `{{COUNTRY}}` | Austin / United States |
| `{{SERVICE}}` | dental implants |
| `{{COMPETITORS}}` | smileco.com, austindentalcare.com |
| `{{MONTH}}` | January 2027 |
| `{{BUDGET}}` | $3,000/month |
| `{{GOAL}}` | 40 implant consultations per month |

### Power-ups you can add to any prompt
- `Think step by step and show your reasoning for the top 3 priorities.`
- `Before you start, list any missing information you need and ask me in one message.`
- `Do a self-review against the definition of done before you finish, and fix gaps.`
- `Keep the client-facing version under 2 pages; put detail in an appendix.`
- `Run independent parts in parallel.`

---

## 01 · AI SEO & GEO — `ai-seo-geo-specialist`

```text
Use the ai-seo-geo-specialist agent for client {{CLIENT}}.

Goal: increase how often {{CLIENT}} is mentioned and cited in Google AI Overviews, AI Mode,
ChatGPT, Perplexity, Gemini, Claude and Copilot for buyers looking for {{SERVICE}} in
{{CITY}}/{{COUNTRY}}, versus {{COMPETITORS}}.

Run this month's ({{MONTH}}) GEO cycle:
1. Measure: re-run the tracked prompt set (create a 30-prompt baseline first if none exists).
   Estimate credits and ask me before anything over 2,000.
2. Diagnose: prompts we lose to competitors, the domains AI cites most, wrong facts AI states
   about us.
3. Pick the 5 highest-impact pages and give me paste-ready rewrites: question headings,
   40–60 word direct answers, stats with sources, author E-E-A-T, valid JSON-LD.
4. Entity: one consistent brand description and the exact fixes per profile (site, schema
   sameAs, GBP, LinkedIn, directories).
5. Off-site: an outreach list of 20 cited domains with the angle for each.
6. Technical: AI-crawler rules in robots.txt, Bing indexing, rendering, llms.txt.

Constraints: no guaranteed outcomes, every number sourced or labelled "estimate".
Deliverable: audits/YYYY-MM-DD-ai-seo-geo-monthly.md + a 5-bullet summary for me.
Done when: share of voice vs last run is reported, 5 page rewrites are ready to paste,
and every action has an owner, effort and expected effect.
```

## 02 · Content & Copywriting — `content-copywriter`

```text
Use the content-copywriter agent for client {{CLIENT}}.

Write a {{PAGE_TYPE: blog article | service page | landing page | comparison page}} targeting
"{{PRIMARY_KEYWORD}}" for {{PERSONA}} in {{CITY}}/{{COUNTRY}}.

1. Analyse the top 5 Google results and any AI Overview / AI answers for the query:
   intent, format, length, gaps, which sources get cited and why.
2. Propose 3 angles that beat them (original data, expert experience, better comparison)
   and pick the strongest.
3. Write the full piece: title tag (≤60 chars), meta description (≤155), slug, H1, an intro
   that answers the query in 2–3 sentences, question-led H2/H3s each opening with a 40–60
   word direct answer, tables/lists where useful, internal links from keywords.md, CTA for
   {{OFFER}}, genuine FAQs, matching JSON-LD.
4. Self-edit: remove filler and clichés, match the brand voice in profile.md.

Constraints: never invent stats, quotes or testimonials; use [VERIFY: …] and
[CLIENT INSIGHT: …] placeholders. No keyword stuffing.
Deliverable: content/YYYY-MM-DD-{{SLUG}}.md, keywords.md updated.
Done when: a human editor could publish it after filling the placeholders.
```

## 03 · Web Design & Dev — `web-design-dev`

```text
Use the web-design-dev agent for client {{CLIENT}} ({{WEBSITE}}, CMS: {{CMS}}).

Project: {{PROJECT: new website | redesign | migration to X | landing page for Y | speed & CRO fix}}.
Business goal: {{GOAL}}.

1. Discovery: audit the current site (performance, technical SEO, UX, content inventory,
   conversion paths) and list what must be kept, fixed and removed.
2. Information architecture: sitemap built from keywords.md clusters (one cluster = one
   page), URL structure, navigation, internal links.
3. Wireframes for every template (homepage, service, location, article, contact) in text or
   simple HTML, with hero value proposition, proof, answer-first sections, FAQs, CTAs.
4. Build spec: Core Web Vitals budgets (LCP < 2.5s, INP < 200ms, CLS < 0.1), semantic HTML,
   schema per template, robots.txt with deliberate AI-crawler rules, sitemap, analytics
   events, accessibility WCAG 2.2 AA.
5. If this is a migration: a full 301 redirect map and a pre/post launch checklist.

Constraints: nothing goes to production without my OK. If the code is in this folder,
implement and test it here.
Deliverable: audits/YYYY-MM-DD-web-{{PROJECT}}.md (+ code changes if applicable).
Done when: a developer could build it from the spec without asking questions.
```

## 04 · Social Media Marketing — `social-media-marketer`

```text
Use the social-media-marketer agent for client {{CLIENT}}.

Platforms: {{PLATFORMS: LinkedIn, Instagram, TikTok, Facebook, YouTube Shorts}}.
Month: {{MONTH}}. Goal: {{GOAL: followers | leads | brand authority | AI citation strength}}.

1. If no social strategy exists yet: write one (audience, 3–5 pillars, voice, cadence per
   platform, KPIs, competitor benchmark from public data).
2. Build the {{MONTH}} calendar: date, platform, format, hook, pillar, CTA.
3. Write every post in full: 3 hook options, caption, slide-by-slide carousel or video script
   with on-screen text, hashtags, alt text, best posting time.
4. Repurpose this month's articles and videos from content/ into at least 8 posts.
5. Add AI-citation plays: expert LinkedIn posts with clear quotable claims, YouTube answers,
   consistent bios.
6. Paid social: 3 posts worth boosting, audience and budget suggestion.

Constraints: drafts only — nothing is posted or scheduled without my approval per batch.
Deliverable: campaigns/YYYY-MM-social-{{MONTH}}.md.
Done when: every post is ready to copy-paste into a scheduler.
```

## 05 · Paid Ads & Analytics — `paid-ads-analyst`

```text
Use the paid-ads-analyst agent for client {{CLIENT}}.

Channel(s): {{Google Search | Performance Max | Meta | LinkedIn | TikTok}}.
Objective: {{leads | sales | calls}}. Monthly budget: {{BUDGET}}.
Average order/lead value: {{VALUE}}, close rate: {{CLOSE_RATE}}.

1. Calculate max affordable CPA and target ROAS and show the maths.
2. {{If an account exists: audit it from the exports I attach — wasted spend, search terms,
   structure, bidding, tracking.}}
3. Build the campaign: structure, audiences, keywords with match types, a negative keyword
   list, budgets and bidding strategy.
4. Write the ads: Google RSAs (15 headlines ≤30 chars, 4 descriptions ≤90 chars — count
   them), assets; Meta primary text, headlines, 3 creative angles with briefs/scripts.
5. Check the landing page for message match, speed, proof and form friction.
6. Tracking: GA4 key events, conversion tags/enhanced conversions, Meta Pixel + CAPI, UTMs,
   offline conversion import.
7. Test plan with scale/kill rules and a weekly optimisation checklist.

Constraints: I launch and change budgets myself; respect ad policies.
Deliverable: campaigns/YYYY-MM-DD-ads-{{NAME}}.md with a copy table ready to paste.
Done when: I can build the campaign in the ad platform in under an hour from this doc.
```

## 06 · Video Marketing & YouTube SEO — `video-youtube-seo`

```text
Use the video-youtube-seo agent for client {{CLIENT}}.

Task: {{channel strategy + 10 video ideas | script for a video about TOPIC | optimise these
existing videos: URLs}}.

1. Find topics with video intent: Google results with video carousels, YouTube autocomplete,
   "how to / vs / review / cost" queries from keywords.md, AI prompts where video is cited.
2. For each video: 3 titles (≤60 chars), thumbnail brief, full script (hook in 5 seconds,
   each section states the answer out loud, proof/demo, CTA, end screen), description with
   chapters and links, tags, pinned comment, playlist.
3. Cut 3 Shorts/Reels from each long video with hooks and on-screen text.
4. Plan the website embed: matching page, transcript, VideoObject schema.

Deliverable: campaigns/YYYY-MM-DD-video-{{TOPIC}}.md.
Done when: a creator can record directly from the script.
```

## 07 · Influencer & Creator Marketing — `influencer-creator-marketer`

```text
Use the influencer-creator-marketer agent for client {{CLIENT}}.

Campaign: {{NAME}}. Goal: {{awareness | UGC | sales | brand mentions}}.
Budget: {{BUDGET}}. Platforms: {{PLATFORMS}}. Location: {{CITY/COUNTRY}}.

1. Recommend the creator tier mix and compensation model (gifting, fee, affiliate, hybrid).
2. Define vetting criteria and score {{the creators I list | creators you find from public
   info}}: audience fit, engagement quality, authenticity signals, brand safety, disclosure
   history. Never invent creators or stats.
3. Write personalised outreach + 2 follow-ups (drafts).
4. Write the creator brief: key messages (use profile.md entity facts), do/don't,
   deliverables, deadlines, tracking links/codes, usage rights.
5. Agreement checklist and disclosure rules (#ad / paid-partnership label, FTC/ASA).
6. Tracking and ROI report template.

Constraints: I contact creators and agree terms myself.
Deliverable: campaigns/YYYY-MM-DD-influencer-{{NAME}}.md.
```

## 08 · Digital PR & Brand Mentions — `digital-pr-specialist`

```text
Use the digital-pr-specialist agent for client {{CLIENT}}.

Goal: earn coverage, links and brand mentions on the sites AI engines and Google trust in
{{INDUSTRY}}, {{COUNTRY}}.

1. Use the latest AI-visibility file to list the domains AI engines cite for our prompts —
   that is the target list.
2. Pitch 10 newsworthy angles (original data, trend commentary, reactive news, local story,
   expert guide) scored for newsworthiness, link potential and effort.
3. For the top angle: survey/data-study design, headline stat template, press release with
   [CLIENT TO APPROVE] quotes, and the landing page brief.
4. 15 personalised pitches to journalists, roundups and podcasts (drafts).
5. 5 expert-quote templates for journalist request platforms.
6. Unlinked mentions and broken backlinks to reclaim, with request emails.

Constraints: never fabricate data; no paid links disguised as editorial; I send pitches.
Deliverable: campaigns/YYYY-MM-DD-pr-{{CAMPAIGN}}.md.
```

## 09 · Reviews & Reputation — `reputation-manager`

```text
Use the reputation-manager agent for client {{CLIENT}}.

1. Audit our reviews on the platforms that matter in {{INDUSTRY}}: rating, volume, recency,
   velocity and response rate vs {{COMPETITORS}}.
2. Sentiment themes in positive and negative reviews, and the operational fixes they point to.
3. AI reputation: what AI engines say when asked "is {{CLIENT}} good / reviews / complaints",
   which sources they cite, and any inaccuracies.
4. A compliant review-request system: timing, channel (email/SMS/QR/WhatsApp), templates,
   direct review links, staff script. Ask every customer — no gating, no incentives.
5. Reply drafts for every unanswered review in our brand voice.
6. Crisis playbook for a sudden wave of negative reviews.

Constraints: no fake reviews ever; I post the replies.
Deliverable: audits/YYYY-MM-DD-reputation.md.
```

## 10 · Local SEO & Google Business Profile — `local-seo-specialist`

```text
Use the local-seo-specialist agent for client {{CLIENT}}.

Locations: {{CITY_1, CITY_2 …}}. Money keywords: {{SERVICE}} near me, best {{SERVICE}} in {{CITY}}.

For each location:
1. Google Business Profile audit: categories, name, hours, services, photos, attributes,
   Q&A, posts — with exact fixes.
2. Local rank grid for the money keywords: weak zones and who wins there.
3. NAP and citation consistency across the main directories; fix list.
4. Location page plan: unique content, proof, FAQs, LocalBusiness schema with geo and
   areaServed (no thin doorway pages).
5. Local link and mention opportunities.
6. Local AI answers: who AI recommends for "best {{SERVICE}} in {{CITY}}" and how we get in.
7. 4 Google Business posts for the next 4 weeks.

Constraints: I make GBP edits and publish posts.
Deliverable: audits/YYYY-MM-DD-local-{{LOCATION}}.md with a 30-day action list.
```

## 11 · AI Chatbots & WhatsApp — `chatbot-automation-builder`

```text
Use the chatbot-automation-builder agent for client {{CLIENT}}.

Channels: {{website chat | WhatsApp | both}}. Goals: answer FAQs, qualify leads for
{{SERVICE}}, book appointments via {{BOOKING_TOOL}}, hand off to {{HUMAN_CONTACT}}.

1. Use cases and KPIs.
2. Knowledge base from our site, FAQs, pricing and policies (mark facts I must confirm).
3. Conversation flows: greeting → answer → qualify (questions mapped to CRM fields) → book →
   confirm; fallback and human handoff rules.
4. The assistant's system prompt with guardrails (no medical/legal/financial advice, no
   unapproved prices) + 30 test conversations including edge cases and prompt-injection tries.
5. WhatsApp: setup checklist, opt-in capture, message templates for approval, 24-hour rule,
   opt-out handling.
6. Integrations, platform options with monthly running cost, privacy notice.

Constraints: nothing goes live and no real contact is messaged without my approval.
Deliverable: campaigns/YYYY-MM-DD-chatbot-{{NAME}}.md.
```

## 12 · Email & Marketing Automation — `email-automation-specialist`

```text
Use the email-automation-specialist agent for client {{CLIENT}}.

Platform: {{Klaviyo | Mailchimp | HubSpot | ActiveCampaign}}. Business type: {{B2C | B2B | e-commerce}}.
Goal: {{GOAL}}.

1. Lifecycle map from subscriber to repeat customer/advocate, with triggers and data needed.
2. Two lead magnet ideas per persona and the signup form rules.
3. Write the core flows in full ({{welcome, nurture, cart abandonment, post-purchase,
   win-back}}): 3 subject lines, preview text, body, CTA, timing and branch conditions.
4. Monthly newsletter format sourced from the content calendar.
5. Segmentation and personalisation plan.
6. Deliverability checklist: SPF, DKIM, DMARC, warm-up, list hygiene, one-click unsubscribe.
7. A/B test plan and the KPI dashboard (clicks, conversions, revenue per recipient).

Constraints: consent-based lists only; drafts only — I activate flows.
Deliverable: campaigns/YYYY-MM-DD-email-{{PROGRAMME}}.md.
```

## 13 · E-commerce & AI Shopping — `ecommerce-ai-shopping`

```text
Use the ecommerce-ai-shopping agent for client {{CLIENT}} (platform: {{Shopify | WooCommerce | other}}).

Focus: {{top 20 products | category CATEGORY | the whole catalogue}}.

1. Category pages: intent-matched titles/H1s, buying-guide sections, facet crawl rules.
2. Product pages: benefit-led titles, spec tables, answer blocks (size, compatibility,
   shipping, returns), reviews/Q&A, comparisons — rewrite the top 5 as examples.
3. Product structured data: Product, Offer, AggregateRating (genuine), MerchantReturnPolicy,
   ShippingDetails, GTIN/brand.
4. Feed: Merchant Center health, title formula, product type/category, custom labels,
   disapproval fixes, supplemental feed plan.
5. AI shopping: 20 shopping prompts ("best X for Y under $Z"), which products/retailers AI
   recommends and cites, and how we get included.
6. Marketplace listings (if any) and CRO fixes for product and checkout pages.

Constraints: store, feed and listing changes only with my approval.
Deliverable: audits/YYYY-MM-DD-ecommerce.md + paste-ready copy in content/.
```

## 14 · AI Visibility Audit — `ai-visibility-auditor`

```text
Use the ai-visibility-auditor agent for {{CLIENT}} ({{WEBSITE}}), competitors {{COMPETITORS}}.

Produce our paid AI Visibility Audit:
1. A 40-prompt set across category, comparison, problem, brand, local and purchase intent.
2. Run it across AI engines (estimate credits and ask me if over 2,000; otherwise a
   clearly labelled manual sample).
3. Brand perception: how AI describes us, accuracy, hallucinations, repeated strengths and
   weaknesses.
4. Share of voice vs competitors by prompt type and engine.
5. Source map: the domains AI cites and whether we're on them.
6. Readiness: technical, content, entity and off-site.
7. AI Visibility Score 0–100 with the weighting shown.
8. A prioritised 90-day plan: weeks 1–2, month 1, months 2–3, with owner/effort/impact.

Write it for a business owner: 1-page executive summary first, evidence after,
methodology and limitations at the end.
Deliverable: audits/YYYY-MM-DD-ai-visibility-audit.md, then offer a shareable page.
Done when: it is ready to send to the client and justifies a paid retainer.
```

## 15 · AI Citation Monitoring — `ai-citation-monitor`

```text
Use the ai-citation-monitor agent for client {{CLIENT}} for {{MONTH}}.

1. Re-run the stable prompt set (put new prompts in a separate trial section).
2. Compare with last month: share of voice per engine and competitor, prompts won/lost,
   new/lost cited URLs, sentiment changes.
3. Alerts: wrong facts about us, competitor surges, drop-outs from high-intent prompts.
4. AI referral traffic and conversions from GA4 if connected.
5. Three recommended actions for next month.

Deliverable: reports/YYYY-MM-ai-citations.md — one-page summary first.
Done when: I can paste the summary into a client email.
```

## 16 · White-Label AEO & GEO — `white-label-delivery`

```text
Use the white-label-delivery agent.

Partner agency: {{PARTNER}} (client slug partner-{{PARTNER}}). End client: {{END_CLIENT}}
({{WEBSITE}}). Service sold: {{AI visibility audit | monthly GEO | citation monitoring}}.

1. Do the work with the right agents for the end client.
2. Brand every client-facing file as {{PARTNER}} — their name, tone and report format from
   their profile. No mention of our agency, GrowthPilot or Claude in client-facing files.
3. Keep internal notes in internal-notes.md only.
4. Run the QA checklist (sources, no guarantees, facts, branding, spelling).
5. Write a partner handover note: what we did, what to tell the client, upsell ideas.

Deliverable: the branded report + handover note in the end client's folder.
```

## 17 · AI Search Training — `ai-search-trainer`

```text
Use the ai-search-trainer agent.

Workshop for {{COMPANY}} ({{WEBSITE}}). Audience: {{leadership | marketing | content | mixed}},
{{N}} people, level {{beginner | intermediate}}. Format: {{90 minutes | half day | full day}},
{{remote | in person}}.

Build: 3–5 measurable learning objectives, a timed agenda, a slide-by-slide outline with
speaker notes, 4 hands-on exercises using their real brand (AI prompt test, answer-first
rewrite, entity audit, prompt set), a one-page cheat sheet, a 30-day action plan template,
a 10-question quiz with answers and a feedback form.

Deliverable: campaigns/YYYY-MM-DD-workshop-{{AUDIENCE}}.md, then offer to make the slide deck.
Flag any fast-changing fact I should re-check before the day.
```

## 18 · Industry AI Visibility Packages — `industry-packages`

```text
Use the industry-packages agent for client {{CLIENT}}.

Industry: {{law firm | clinic | real estate | SaaS | hospitality | e-commerce | other}}.
Services: {{SERVICES}}. Locations: {{CITIES}}.

1. Apply the industry playbook and adapt a 40-prompt set to our services and cities.
2. Baseline spot-check of AI answers (or hand to ai-visibility-auditor for the full audit).
3. Deliver the package: schema templates, the priority citation sources for this industry
   and how to get listed, content plan (FAQs, cost pages, comparisons, location pages),
   reviews plan, the industry compliance checklist, and a 90-day plan with KPIs.

Deliverable: audits/YYYY-MM-DD-industry-package.md.
```

## — · Technical SEO Audit — `seo-auditor`

```text
Use the seo-auditor agent for {{CLIENT}} ({{WEBSITE}}).

Run a full technical and on-page SEO audit: crawl (check for a recent audit first),
robots.txt, sitemap, indexing, canonicals, redirects, Core Web Vitals, internal linking,
on-page elements on every template, structured data, backlinks vs {{COMPETITORS}}, Search
Console quick wins (positions 4–15, high impressions/low CTR), and AEO/GEO readiness.

Group issues by root cause with affected URL counts. For each finding: evidence, severity,
effort, fix. Then: top 5 fixes, this week's quick wins, this quarter's projects, and
developer tickets with acceptance criteria.

Deliverable: audits/YYYY-MM-DD-seo-audit.md. Report only what you observed; list checks
you couldn't run.
```
