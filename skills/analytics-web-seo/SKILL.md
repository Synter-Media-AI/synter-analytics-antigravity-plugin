---
name: analytics-web-seo
description: "Inspect Google Analytics 4 traffic and conversions alongside Google Search Console queries, pages, and keyword opportunities in read-only mode."
---

# Web Analytics & Search Console Diagnostics (Read-Only)

Diagnose organic and paid landing page performance, Search Console click/impression shifts, and GA4 conversion funnels.

## Tools Used (Read-Only)
- `ga4_get_properties`, `ga4_get_report`, `ga4_get_conversions`
- `google_search_console_get_sites`
- `google_search_console_get_performance`
- `google_search_console_get_keyword_opportunities`
- `youtube_get_videos`

## Workflow
1. Discover connected properties with `ga4_get_properties` and `google_search_console_get_sites`. If multiple properties exist and none was named, list them and ask the user to choose.
2. Pull period-over-period Search Console performance (`google_search_console_get_performance`) to identify pages and queries with the largest click gains or drops.
3. Call `google_search_console_get_keyword_opportunities` to surface high-impression, low-CTR or page-2 striking-distance queries.
4. Cross-reference top landing pages with `ga4_get_report` and `ga4_get_conversions` to find high-traffic pages with weak conversion rates.
5. Present findings with exact property IDs, date ranges, and prioritized SEO/landing-page actions. Never claim any URL was submitted for indexing or any tag was edited.
