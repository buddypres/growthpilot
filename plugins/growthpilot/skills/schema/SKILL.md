---
name: schema
description: Generate valid JSON-LD structured data (Organization, LocalBusiness, Article, Product, FAQPage, HowTo, BreadcrumbList, Person, Service, Event, VideoObject) from a page or description, for rich results and AEO/GEO entity clarity. Use for "schema", "structured data", "JSON-LD", "rich results".
argument-hint: "[url or page type]"
user-invocable: true
---

# Schema markup

Target: `$ARGUMENTS`. Follow `../../references/workspace.md`; take entity facts from the
profile's "Entity facts" section so every page describes the brand identically.

1. Fetch the page (if a URL) and list existing schema. Identify the page type and which
   rich results it's eligible for.
2. Build JSON-LD using `@graph` with stable `@id`s (`https://site/#organization`,
   `#website`, `<url>#webpage`, `<url>#article`) so entities link to each other.
3. Always include Organization (name, url, logo, description, `sameAs` to every official
   profile, contactPoint) on the homepage; reference it by `@id` elsewhere. Add `Person` for
   authors with `sameAs` and `jobTitle`.
4. Only mark up content that is visible on the page. No fake reviews/ratings, no FAQ markup
   for content that isn't on the page.
5. Validate mentally against schema.org required/recommended properties and Google's rich
   result requirements; list anything you couldn't fill as a TODO for the client.

Output the `<script type="application/ld+json">` block ready to paste, where to place it
(and CMS-specific tips: WordPress SEO plugin fields, Shopify theme `theme.liquid`, Webflow
custom code), plus a reminder to test in Google's Rich Results Test and the Schema.org
validator. Save to `content/YYYY-MM-DD-schema-<slug>.md` and log it.
