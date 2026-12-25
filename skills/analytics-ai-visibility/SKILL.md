---
name: analytics-ai-visibility
description: "Audit brand visibility, citations, crawler readiness, and share of voice across AI search engines and LLMs (ChatGPT, Gemini, Claude, Perplexity)."
---

# AI Search & LLM Visibility Audit (Read-Only)

Measure how often a brand is cited across AI answer engines, audit crawler access, and surface high-intent citation opportunities.

## Tools Used (Read-Only)
- `get_llm_visibility_overview`
- `list_llm_visibility_sightings`
- `list_llm_visibility_opportunities`
- `discover_llm_visibility_prompts`
- `audit_llm_crawler_readiness`
- `get_ai_ads_index`

## Workflow
1. Call `get_llm_visibility_overview` for overall brand visibility, citation share, and model breakdown.
2. Call `audit_llm_crawler_readiness` to verify whether AI crawlers, structured schema, and `llms.txt` are cleanly accessible.
3. Pull `list_llm_visibility_sightings` and `list_llm_visibility_opportunities` to show exact prompts where competitors appear and the brand is missing.
4. Distinguish strictly between observed citation evidence and recommended editorial/schema actions.
