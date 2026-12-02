---
name: client
description: Onboard a new agency client, switch the active client, list clients, or update a client profile (brand, audience, offers, competitors, goals, connected data sources). Use when the user says "new client", "onboard", "switch to <client>", "which clients", or "update the profile".
argument-hint: "[new <name> <url> | switch <name> | list | update]"
user-invocable: true
---

# GrowthPilot — client workspace

Read `../../references/workspace.md` (relative to this skill's directory) for the workspace
location and layout. Arguments: `$ARGUMENTS`

## list
List folders under `clients/`, mark the active one, and show the last 3 lines of each `log.md`.

## switch <name>
Match the name to a slug (fuzzy match is fine; ask if ambiguous), write it to
`active-client.txt`, then summarise the profile in 5 lines and the last 5 log entries.

## new <name> [url]
1. Create `clients/<slug>/` with `profile.md` from `../../references/client-profile-template.md`,
   plus empty `keywords.md`, `ai-prompts.md`, `log.md` and the subfolders.
2. Ask the user only for what you can't find: industry, markets/locations, primary 90-day goal,
   main offers, top 3 competitors, brand tone, budget. One short message, all questions at once.
3. **Research the rest yourself** — fetch the homepage, about, services/products and pricing
   pages; check the site's Organization schema and social links; run a quick web search for the
   brand name. If the OpenSEO tools are available, check `list_projects` for an existing project
   and offer to create one (`create_project`) and to connect Search Console / GA4.
4. Fill in `profile.md` (mark anything inferred with "(inferred — confirm)"), set it active,
   log it, and suggest the first three moves (usually: `/growthpilot:seo-audit`,
   `/growthpilot:geo` baseline, `/growthpilot:keywords`).

## update
Ask what changed (or apply what the user said), edit `profile.md`, bump "Last updated", log it.
