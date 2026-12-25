---
trigger: model_decision
description: Use Synter Marketing Analytics for strictly read-only paid media reporting, cross-channel attribution, conversion-tracking and pixel audits, wasted-spend diagnostics, web and product analytics (GA4, Search Console, PostHog, Mixpanel), CRM revenue reconciliation, and AI search visibility audits.
---

Use only this plugin's read-only `synter-ro` MCP connection (`https://mcp.synterai.com/mcp/directory`). Do not claim any write capability or invent tools not exposed by the live server.

1. Start by checking `get_connection_status` and `list_connected_accounts` (or `get_workspaces`) to identify the exact workspace, platforms, and account IDs.
2. Compute blended metrics (CPA, ROAS, CTR, CVR) from summed totals, never unweighted averages of per-campaign ratios.
3. Explicitly note currency, date range, attribution model/window, and any platform data lag or missing sources. Never report unavailable data as zero.
4. For campaign writes or budget changes, explain that Synter Marketing Analytics is strictly read-only and provide the exact recommended actions for the user to apply via Synter (`https://synterai.com`) or the full Synter Antigravity plugin.
