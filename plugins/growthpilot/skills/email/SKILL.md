---
name: email
description: Write email marketing for a client — newsletters, welcome/nurture sequences, abandoned-cart and win-back flows, launch campaigns and personalised B2B outreach — with subject lines, preview text, segmentation and send timing. Use for "email sequence", "newsletter", "nurture flow", "cold outreach", "welcome series".
argument-hint: "[newsletter|sequence|flow|outreach] <goal or audience>"
user-invocable: true
---

# Email marketing

Request: `$ARGUMENTS`. Follow `../../references/workspace.md`; use the profile voice, offers
and personas.

1. **Define:** goal, audience segment and trigger, number of emails and timing, primary CTA,
   success metric (open → click → conversion; opens are unreliable, prefer clicks/conversions).
2. **Write each email:** 3 subject-line options (≤50 chars), preview text, body (scannable,
   one main CTA, personal tone), plain-text-friendly, and the send delay/condition.
3. **Sequence patterns:**
   - Welcome: deliver → story/why → best content → proof → offer.
   - Nurture: problem education → framework → case study → objection handling → offer.
   - Abandoned cart: reminder (1h) → objection/proof (24h) → incentive (48–72h, optional).
   - Win-back: we miss you → what's new → last chance / preference update.
   - B2B outreach: short, specific, researched first line, one ask, 2–3 polite follow-ups.
4. **Compliance & deliverability:** consent basis, unsubscribe link, physical address
   (CAN-SPAM/GDPR/CASL), no misleading subjects, SPF/DKIM/DMARC reminder, warm-up for new
   domains. Cold outreach only to legitimately sourced business contacts.
5. Add A/B test ideas and segmentation/personalisation tokens.

Save to `campaigns/YYYY-MM-DD-email-<name>.md`. If Gmail or an email platform is connected,
you may create **drafts** on request; sending or scheduling needs the user's explicit
approval for each send. Log it.
