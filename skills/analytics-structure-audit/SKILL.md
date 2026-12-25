---
name: analytics-structure-audit
description: "Audit ad account architecture across Google Ads, Meta, LinkedIn, StackAdapt, and Apple Ads for structural bloat, overlap, and pacing hygiene."
---

# Account Structure & Hygiene Audit (Read-Only)

Evaluate campaign taxonomy, ad group granularity, audience overlap, and launch readiness across connected ad accounts.

## Tools Used (Read-Only)
- `audit_account_structure`
- `list_campaigns`, `list_audiences`, `list_creative_assets`
- `stackadapt_get_campaign_structure`, `stackadapt_get_audiences`
- `apple_ads_get_accounts`, `apple_ads_get_campaigns`, `apple_ads_get_ad_groups`
- `run_launch_preflight` (read-only preflight check on existing plans)
- `get_campaign_plan`, `get_pending_approvals`, `get_plan_execution`

## Workflow
1. Run `audit_account_structure` on target connected accounts.
2. Inspect active campaign lists (`list_campaigns`), audience definitions (`list_audiences`), and creative inventory (`list_creative_assets`).
3. Flag structural issues: fragmented budgets starving conversion learning, duplicate keyword/audience overlap, inconsistent naming/UTM patterns, or stalled draft plans (`get_campaign_plan`).
4. Return a prioritized cleanup blueprint for the account owner to execute elsewhere.
