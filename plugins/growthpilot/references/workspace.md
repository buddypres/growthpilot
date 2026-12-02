# GrowthPilot client workspace

Every GrowthPilot skill works against one **active client**. Client data lives in a
workspace folder so work carries over between sessions and between team members.

## Location

1. If the environment variable `GROWTHPILOT_HOME` is set, the workspace is `$GROWTHPILOT_HOME/clients/`.
2. Otherwise it is `./growthpilot/clients/` under the current working directory.

Create the folder on first use. Never write client data anywhere else.

## Layout

```
growthpilot/
  active-client.txt            <- slug of the client currently being worked on
  clients/
    <client-slug>/
      profile.md               <- brand, audience, offers, competitors, goals, tone (see client-profile-template.md)
      keywords.md              <- master keyword map (cluster -> target URL -> intent -> priority)
      ai-prompts.md            <- tracked AI-visibility prompts (GEO)
      log.md                   <- dated one-line log of every deliverable produced
      audits/YYYY-MM-DD-<type>.md
      content/YYYY-MM-DD-<slug>.md
      campaigns/YYYY-MM-DD-<channel>-<name>.md
      reports/YYYY-MM-<type>.md
```

## Rules every skill follows

- **Resolve the client first.** Read `active-client.txt`. If the user named a client in
  their request, use that one instead. If no client exists, run the onboarding steps of the
  `client` skill (ask only for the essentials: name, website, industry, location/markets,
  main goal) and continue.
- **Read `profile.md` before producing anything.** Brand voice, audience, offers,
  competitors and constraints in it override generic best practice.
- **Save deliverables** in the right subfolder with a dated filename and append one line to
  `log.md`: `YYYY-MM-DD | <skill> | <file> | <one-line summary>`.
- **Never invent data.** Metrics (traffic, rankings, volumes, AI mentions) come from a tool
  call made in this session, or are clearly labelled "estimate" / "to verify".
- **Client confidentiality.** Don't mix data between clients. Don't put client names or
  data into URLs or third-party requests beyond what the task needs.
