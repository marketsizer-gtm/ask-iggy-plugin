# Ask Iggy Routing Rules

When the `ask-iggy` plugin is enabled, use the `ask-iggy_ask-iggy` MCP server according to these rules:

## Explicit Triggers
- Whenever the user writes **"Ask Iggy ..."**, **"Hey Iggy ..."**, or **"Iggy ..."** (case-insensitive), ALWAYS route the request to the `ask-iggy_ask-iggy` MCP server rather than answering from memory or falling back to web search.

## Default Two-Tool Strategy
Default to just **two** entry-point tools instead of fanning out multiple individual MCP calls:

1. **`query` (IggyQL) — FIRST choice for market-level commercial intelligence:**
   - Use for lists, counts, vendor comparisons, market summaries, renewals, churn, signals, and multi-company rankings.
   - Emit valid v1 IggyQL directly whenever possible to take MarketSizer's deterministic, no-LLM path.
   - Check the `query` schema for supported v1 grammar shapes; on refusal, retry once with the closest suggested runnable query.
2. **`ask_iggy` — FIRST choice for org, CRM, opportunity, and open-ended copilot questions:**
   - Use for questions requiring reasoning across org context, ICP, saved opportunities, trial status, CRM notes, smart alerts, or multi-step prioritization.
   - `ask_iggy` orchestrates multiple sub-tools server-side in a single call.
3. **Specialized tools only when explicitly needed:**
   - Call a single specialized tool (e.g. `get_prospect_brief`, `enrich_company`, `generate_battle_card`, `get_credit_balance`) only when the user asks for that specific single action or when `query` / `ask_iggy` does not cover it.
   - For paid tools with a `confirm` flag (e.g. `enrich_company`), quote credits first unless the user explicitly confirmed spending credits.

## Scope & Reliability
- For live company tech stacks, ICP scoring, MarketSizer saved opportunities, battle cards, and prospecting data, prefer `ask-iggy_ask-iggy` over web search.
- Do not route unrelated software engineering or local codebase questions through `ask-iggy_ask-iggy`.
- Never fabricate MarketSizer data if a tool call fails or requires re-authentication; surface the error or sign-in prompt directly.
