---
name: analytics-executive-brief
description: "Generate a board-ready executive marketing scorecard with blended ROAS, CAC, period-over-period trends, unit economics, and prioritized strategic recommendations."
---

# Executive & Board Marketing Scorecard (Read-Only)

Synthesize cross-channel ad spend, web analytics, attribution, and CRM revenue into a concise leadership summary.

## Tools Used (Read-Only)
- `get_spend_reconciliation`, `get_attribution`, `measure_incrementality`
- `pull_google_ads_performance`, `pull_meta_ads_performance`, `pull_linkedin_ads_performance`, `pull_microsoft_ads_performance`, `pull_reddit_ads_performance`
- `ga4_get_report`, `google_search_console_get_performance`
- `get_crm_deals`, `get_commerce_records`
- `get_llm_visibility_overview`

## Workflow
1. Pull the current period and prior comparison period (MoM, QoQ, or YoY) across all connected paid, organic, and revenue sources.
2. Compute headline unit economics from summed totals: Total Spend, Attributed Conversions/Pipeline, Blended CPA/CAC, Blended ROAS, and Period-over-Period deltas.
3. Structure the output for executives:
   - **3-Sentence Headline Summary** (lead with numbers and biggest driver)
   - **Channel Efficiency Table** (with currency, date window, and attribution caveats)
   - **What Worked / What Dragged** (backed by exact account and campaign IDs)
   - **Top 3 Prioritized Recommendations** with estimated spend impact
