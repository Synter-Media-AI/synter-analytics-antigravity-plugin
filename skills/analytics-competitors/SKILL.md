---
name: analytics-competitors
description: "Research public competitor ads, messaging angles, creative formats, and market demand signals without altering any account."
---

# Competitor Ad Library & Market Research (Read-Only)

Inspect public ads competitors are actively running, analyze their creative angles and positioning, and evaluate channel opportunities.

## Tools Used (Read-Only)
- `get_public_ad_library`
- `get_ai_ads_index`
- `research_campaign_opportunity`
- `forecast_campaign`

## Workflow
1. Call `get_public_ad_library` for the named competitor domain or brand to inspect active public creatives, formats, copy hooks, and landing page themes.
2. Use `research_campaign_opportunity` and `forecast_campaign` to estimate addressable demand, CPC ranges, and channel fit without creating any campaign.
3. Summarize:
   - Core offers and messaging angles observed in public ads
   - Format mix (static, video, carousel, search)
   - Gaps and differentiated positioning opportunities
4. State clearly that competitor research reflects public ad libraries only and does not reveal private competitor spend or ROAS.
