---
name: analytics-product-funnel
description: "Correlate paid acquisition and site traffic with PostHog and Mixpanel product events, activation funnels, and retention cohorts."
---

# Product Analytics & Activation Funnel (Read-Only)

Bridge ad-click acquisition with in-product activation and retention using PostHog, Mixpanel, and Synter's unified product analytics tools.

## Tools Used (Read-Only)
- `get_product_analytics`
- `posthog_get_projects`, `posthog_get_event_definitions`, `posthog_get_trends`
- `mixpanel_get_projects`, `mixpanel_get_events`, `mixpanel_get_segmentation`
- `get_attribution`, `ga4_get_report`

## Workflow
1. Identify connected product analytics projects with `posthog_get_projects` and/or `mixpanel_get_projects`.
2. Inspect key activation events (`posthog_get_event_definitions` / `mixpanel_get_events`) and pull trend or segmentation breakdowns (`posthog_get_trends` / `mixpanel_get_segmentation`).
3. Pair activation volume with paid media spend and attribution (`get_attribution`) to calculate true Cost per Activated User rather than stopping at ad clicks or raw signups.
4. Highlight the sharpest funnel drop-off step and propose concrete diagnostic hypotheses.
