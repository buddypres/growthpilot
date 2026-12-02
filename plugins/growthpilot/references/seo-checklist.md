# SEO audit checklist

Score each item Pass / Warn / Fail with evidence (URL + what was observed). Severity:
**Critical** (blocks indexing/revenue), **High**, **Medium**, **Low**.

## Crawlability & indexing
- robots.txt valid; not blocking important paths, CSS/JS, or wanted AI/search bots
- XML sitemap exists, referenced in robots.txt, only 200/indexable canonical URLs
- No accidental `noindex`; canonical tags self-referential or correct
- Status codes: no 4xx on internal links, no redirect chains/loops, 404 page returns 404
- HTTPS everywhere, one preferred host (www vs non-www), no mixed content
- Index coverage vs sitemap count (Search Console / `inspect_urls`)
- JavaScript rendering: main content and links present in raw HTML

## Site architecture
- Important pages ≤3 clicks from home; logical URL structure; breadcrumbs
- Internal linking: no orphan pages, descriptive anchors, hub/spoke clusters
- Pagination & faceted navigation handled (canonical/noindex/parameter rules)
- International: correct `hreflang` with return links and x-default

## Performance & UX
- Core Web Vitals: LCP < 2.5s, INP < 200ms, CLS < 0.1 (field data if available, else Lighthouse)
- Mobile-friendly, readable fonts, tap targets, no intrusive interstitials
- Image formats/sizes, lazy-loading below the fold, caching, compression

## On-page (per page)
- Unique title 50–60 chars with primary keyword near start
- Meta description 140–160 chars, compelling, unique
- One H1 matching intent; logical H2/H3; keyword in first 100 words
- Content satisfies search intent better than the current top 3; depth, originality, freshness
- E-E-A-T: author, bio, credentials, sources, dates, contact/about pages, reviews
- Images: alt text, descriptive file names
- Structured data valid and matching visible content
- Open Graph / Twitter cards

## Content & keywords
- Keyword cannibalisation (multiple URLs for one query)
- Thin / duplicate / outdated pages → improve, merge (301), or prune
- Content gaps vs competitors; topical coverage of each cluster

## Off-page
- Referring domains trend, authority vs competitors, toxic/spam patterns
- Brand mentions without links (link reclamation), broken backlinks to 404s

## AEO / GEO readiness (see aeo-geo-playbook.md)
- Direct answers under question headings; FAQ/HowTo schema where genuine
- Organization schema with `sameAs`; consistent entity description across web
- AI crawler access policy; Bing indexing; optional llms.txt
