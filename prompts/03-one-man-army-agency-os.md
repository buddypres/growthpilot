# One-Man-Army SEO Agency: the operating system

How one person runs a full digital marketing agency with GrowthPilot agents: getting
clients, delivering 18 services, reporting, and growing. Every step is a copy-paste prompt.

> **The rule that makes this work:** agents do the research, drafting and analysis. **You**
> are the strategist, quality controller and the client's trusted human. You approve
> everything that publishes, sends, spends money or goes to a client. Never send agent
> output to a client without reading it first.

---

## 1. Your daily routine (60–90 minutes)

**Morning check (every day)**
```text
/growthpilot:client list
Then for each active client, read the last 3 log entries and tell me:
1. Anything overdue against their 90-day plan.
2. Anything that needs my approval today (drafts waiting, posts, emails, pitches).
3. The 3 most valuable tasks I should start agents on today.
Keep it to one screen.
```

**Batch the work (start agents in parallel, then review)**
```text
Start these in parallel and tell me when each finishes:
- {{CLIENT_A}}: {{TASK}} with the {{AGENT}} agent
- {{CLIENT_B}}: {{TASK}} with the {{AGENT}} agent
- {{CLIENT_C}}: {{TASK}} with the {{AGENT}} agent
```

**Quality control before anything goes to a client**
```text
Review {{FILE}} for {{CLIENT}} as a strict agency QA lead:
- Every number has a source or is labelled an estimate.
- No guaranteed rankings or AI mentions.
- Facts match profile.md; brand voice matches.
- No placeholders left unfilled ([VERIFY], [CLIENT INSIGHT], {{…}}).
- Spelling, formatting, a clear next step.
List every problem, fix what you can, and tell me what needs my input.
```

---

## 2. Your weekly rhythm

| Day | Focus | Prompt |
|---|---|---|
| Monday | Plan the week | "For every client, list this week's tasks from their 90-day plan and assign each to an agent." |
| Tue–Thu | Delivery | Run the agent prompts from `01-agent-prompts.md` and the playbook phase each client is in |
| Friday | Client updates + sales | Weekly client update prompt below + one prospecting session |

**Weekly client update (Friday)**
```text
For {{CLIENT}}: write a short weekly update email (draft only): what we did this week (from
log.md), any early results with sources, what's next week, and anything we need from them.
Friendly, under 150 words, in my voice.
```

**Monthly (first week of the month), for every client**
```text
For {{CLIENT}}, run the monthly loop in parallel: ai-citation-monitor, /growthpilot:report
for last month, ai-seo-geo-specialist GEO cycle, /growthpilot:content-calendar for this month.
Then give me one merged list of max 10 actions and a draft client email with the report summary.
```

---

## 3. Getting clients (sales engine)

**Build your ideal-client list**
```text
I run an AI-first SEO/GEO agency. Help me pick my niche: compare {{NICHE_1}}, {{NICHE_2}},
{{NICHE_3}} on deal size, how much they depend on search and AI answers, competition, how easy
they are to reach, and how fast results show. Recommend one and give me 5 positioning
statements for it.
```

**Prospect research (one company)**
```text
Prospect: {{COMPANY}} ({{WEBSITE}}), {{CITY}}. Without contacting anyone: check their
Google visibility for their main service, a 10-prompt AI visibility spot check vs their top 2
competitors, their Google reviews vs competitors, and 3 obvious technical/on-page issues.
Give me the 3 most compelling, evidence-backed findings for a cold pitch.
```

**The "free mini-audit" lead magnet**
```text
For prospect {{COMPANY}} ({{WEBSITE}}): create a 1-page "AI Visibility Snapshot": how often
AI engines recommend them vs 2 competitors on 10 buyer questions, the 3 biggest gaps, and
what the full AI Visibility Audit ($750) would cover. Honest, no guarantees. Offer to publish
it as a shareable page.
```

**Cold outreach (drafts — you send them)**
```text
Write a cold email sequence (3 emails) to {{NAME}}, {{ROLE}} at {{COMPANY}}, using these
findings: {{FINDINGS}}. First line specific to them, one clear ask (15-minute call or the free
snapshot), under 120 words each, no hype, polite follow-ups at day 3 and day 7.
```

**Discovery call prep**
```text
I have a discovery call with {{COMPANY}} ({{WEBSITE}}) tomorrow. Give me: a 5-line briefing on
their business and visibility, 10 discovery questions, the 3 services from my catalogue
(references/services.md) that fit best and why, likely objections with answers, and the price
range to propose.
```

**Proposal**
```text
Write a proposal for {{COMPANY}} after our call. Notes: {{CALL_NOTES}}.
Include: their situation in their words, goals, the recommended services from
references/services.md with scope and deliverables, a 90-day timeline, KPIs we'll report,
investment (packages: starter / growth / dominate), what we need from them, and honest
expectations (no guaranteed rankings). Offer to publish it as a shareable page.
```

**Objection handling**
```text
A prospect said: "{{OBJECTION}}". Give me 3 honest responses I can use on a call: short,
evidence-based, no pressure tactics.
```

---

## 4. Package your services (suggested bundles)

| Package | Services included | Price guide |
|---|---|---|
| **AI Starter** | 14 AI Visibility Audit → 15 AI Citation Monitoring | $750 one-off + $249/mo |
| **Local Dominator** | 10 Local SEO + 09 Reviews + 15 Monitoring | from $1,449/mo |
| **AI Search Growth** | 01 AI SEO & GEO + 02 Content + 15 Monitoring | from $1,949/mo |
| **Full Empire** | 01 + 02 + 04 + 05 + 08 + 12 + 15 | custom |
| **Agency Partner** | 16 White-Label + 17 Training | from $1,000/mo |
| **Industry Pack** | 18 + the matching services for law, clinics, real estate, SaaS, hospitality or e-commerce | package-based |

```text
Turn my service catalogue (references/services.md) into 3 tiered packages for {{NICHE}}:
name, who it's for, what's included, monthly deliverables, KPIs, price, and the upgrade path.
```

---

## 5. Onboarding a new paying client (Day 1 checklist)

```text
New client signed: {{CLIENT}} ({{WEBSITE}}), services: {{SERVICES}}, start date {{DATE}}.
1. /growthpilot:client new — fill the profile from the website and my notes: {{NOTES}}.
2. Write the welcome email (draft) with the access list we need: Search Console, GA4, GBP
   manager access, CMS editor, ads accounts, email platform — never ask for passwords, ask
   them to invite my email as a user.
3. Create the 90-day plan for these services only.
4. Schedule the playbook: tell me which prompts from 02-day-1-to-rank-1-playbook.md to run
   on which day.
```

---

## 6. Scale without hiring

- **Templates beat memory:** keep each client's `profile.md` sharp; every agent gets better.
- **Parallel by default:** start 3–5 agents at once across clients, then review in a batch.
- **Same prompts, every client:** consistency = quality you can sell.
- **White-label (service 16):** sell your delivery to other agencies for extra revenue.
- **Training (service 17):** workshops turn your expertise into high-margin one-off income.
- **Case studies:** after every 90-day report, run:
```text
For {{CLIENT}}: turn the 90-day results into an anonymised case study (or named, if the client
approves): challenge, approach, results with before/after numbers and sources, a quote
placeholder for the client. Plus a LinkedIn post and a 60-second video script about it.
```

---

## 7. Non-negotiables (protect your reputation)

- Never guarantee #1 rankings or AI mentions.
- Never use fake reviews, bought links disguised as editorial, spam, or fake accounts.
- Never send, post, publish or spend anything without reading it yourself.
- Never ask clients for passwords; ask for user access.
- Keep every client's data in its own folder; never mix them.
