# Synter Marketing Analytics for Antigravity

Ask Antigravity how your marketing is performing and get answers straight from your live accounts. **Synter Marketing Analytics is strictly read-only**: it reports spend, clicks, conversions, CPA, and ROAS across ad platforms, diagnoses funnels and attribution, audits pixels and server-side CAPI, reads Google Analytics 4, Search Console, PostHog, Mixpanel, and CRMs, and tracks AI search visibility. **It cannot create, edit, pause, delete, or spend anything.**

## Use it for

- **Cross-channel reporting:** spend, conversions, CPA, and ROAS by channel with reconciled blended totals across Google Ads, Meta, LinkedIn, Microsoft Ads, Reddit, Apple Ads, StackAdapt, SA360, Taboola, eBay Ads, Demandbase, and Impact.
- **Conversion tracking and pixel audits:** inspect pixel health, server-side CAPI parity, deduplication, and GA4 conversion alignment.
- **Wasted spend and anomalies:** pinpoint non-converting search terms, keywords, and spend spikes with copy-ready cut recommendations.
- **Attribution, web, and product analytics:** connect ad spend with GA4, Google Search Console, PostHog, Mixpanel, and HubSpot/Attio/Salesforce pipeline.
- **AI search visibility:** audit brand citations, crawler readiness, and prompt coverage across LLM answer engines.
- **Competitor research:** inspect active public ads from competitor ad libraries.

## Install

**Antigravity CLI:**

```bash
agy plugin install https://github.com/Synter-Media-AI/synter-analytics-antigravity-plugin
```

Once approved in the Antigravity Marketplace, you will also be able to install **Synter Marketing Analytics** directly from **Customizations > Marketplace** (`agy plugin install synter-analytics@antigravity-plugins-partners`).

Then sign in: open **Customizations > Installed > MCP Servers**, click **Authenticate** next to `synter-ro`, complete browser OAuth sign-in, and connect the ad or analytics accounts you want to inspect at [synterai.com/settings/credentials](https://synterai.com/settings/credentials). No API key or client secret is required.

## Try it

```text
Show spend, conversions, CPA, and ROAS by channel for the last 30 days with a blended total.
Audit conversion tracking, pixel health, and CAPI parity across my connected ad accounts and GA4.
Find non-converting ad spend, wasted search terms, and creative fatigue across my campaigns.
Check how often my brand is cited across AI search engines and audit our crawler readiness.
```

Or run a skill directly:

| Skill | What it does |
| --- | --- |
| `/analytics-quickstart` | Verify OAuth sign-in, list connected accounts, and run a first snapshot |
| `/analytics-report` | Cross-channel spend, conversions, CPA, and ROAS scorecard |
| `/analytics-wasted-spend` | Surface non-converting campaigns, keywords, and search terms |
| `/analytics-tracking-audit` | Grade conversion tracking, pixels, CAPI parity, and GA4 alignment |
| `/analytics-attribution` | Cross-channel attribution, click paths, and incrementality |
| `/analytics-web-seo` | GA4 landing pages plus Search Console queries and opportunities |
| `/analytics-product-funnel` | PostHog and Mixpanel activation funnels tied to ad spend |
| `/analytics-crm-pipeline` | HubSpot, Attio, and Salesforce pipeline and B2B CAC reconciliation |
| `/analytics-ai-visibility` | Brand visibility, sightings, and crawler readiness in AI search |
| `/analytics-competitors` | Public competitor ad library research and channel forecasting |
| `/analytics-structure-audit` | Account structure, audience overlap, and launch preflight checks |
| `/analytics-anomalies` | Spend spikes, CPA surges, and conversion blackout triage |
| `/analytics-creative-fatigue` | Frequency, CTR decay, and creative refresh diagnostics |
| `/analytics-executive-brief` | Board-ready scorecard with blended unit economics |

## Safety

- **Strictly read-only server-side.** Connects exclusively to `https://mcp.synterai.com/mcp/directory` with OAuth scope `tools:read`. Write, launch, pause, budget, and third-party enrichment credit tools are not registered on this endpoint.
- **No purchases or plan changes.** The agent never starts, upgrades, or renews any plan or paid feature on your behalf.
- **Honest metrics.** Reports always name platform, account ID, date window, currency, attribution model, and data freshness. Missing sources are shown as unavailable, never fabricated as zero.
- **Need campaign execution too?** Install the full approval-gated Synter plugin from [Synter-Media-AI/antigravity-plugin](https://github.com/Synter-Media-AI/antigravity-plugin).

## MCP and authentication

```json
{
  "mcpServers": {
    "synter-ro": {
      "serverUrl": "https://mcp.synterai.com/mcp/directory"
    }
  }
}
```

Streamable HTTP with OAuth 2.1, PKCE (`S256`), and Dynamic Client Registration. No API keys, secrets, or setup variables are stored in this plugin.

## Network and execution surface

This plugin connects only to `https://mcp.synterai.com/mcp/directory`. It contains **no hooks, no sidecars, no scripts, no telemetry, and no local executables**. All skills and rules are plain Markdown guidance.

## Privacy, support, and source

- Website: [synterai.com](https://synterai.com)
- Privacy policy: [synterai.com/privacy](https://synterai.com/privacy)
- Terms of service: [synterai.com/terms](https://synterai.com/terms)
- Documentation: [synterai.com/docs/mcp](https://synterai.com/docs/mcp)
- Support: [synterai.com/contact](https://synterai.com/contact) · [joel@synterai.com](mailto:joel@synterai.com)
- Security: [SECURITY.md](SECURITY.md)

## License

MIT. See [LICENSE](LICENSE).
