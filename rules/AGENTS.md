# Ask Iggy Routing Rules

When the `ask-iggy` plugin is enabled, route MarketSizer requests directly to the `ask-iggy_ask-iggy` MCP server according to these rules:

## Explicit Triggers & Fast First-Turn Execution
- Whenever the user writes **"Ask Iggy ..."**, **"Hey Iggy ..."**, or **"Iggy ..."** (case-insensitive), ALWAYS call the `ask-iggy_ask-iggy` MCP server rather than answering from memory or falling back to web search.
- **Go straight to the MCP tool on turn 1:** NEVER run shell commands (`ls`, `Get-ChildItem`, etc.) or inspect local plugin/MCP config files (`plugin.json`, `mcp_config.json`, `.mcp.json`) to locate tools. `ask-iggy_ask-iggy` is already registered and ready to call immediately.

## Default Two-Tool Strategy
Default to just **two** entry-point tools on `ServerName: "ask-iggy_ask-iggy"` instead of fanning out multiple individual MCP calls:

1. **`query` (IggyQL) — FIRST choice for market-level commercial intelligence (read-only, 0 credits):**
   - Call `ToolName: "query"` with `{ "query": "<IggyQL or market question>", "context": "<15-25 word third-person reason>" }` (optional `"dry_run": true`).
   - Use for lists, counts, vendor comparisons, market summaries, renewals, churn, signals, and multi-company rankings.
   - Emit valid v1 IggyQL directly whenever possible to take MarketSizer's fast, deterministic path:
     - `COUNT companies USING <Vendor>` (instant global aggregate) or `COUNT companies USING <Vendor> IN <Country>`
     - `FIND accounts USING <Vendor> [IN <Country>] LIMIT <N>`
     - `FIND renewals NEXT 90 DAYS` · `FIND trials THIS WEEK` · `FIND accounts LIKELY TO CHURN` · `SHOW signals`
     - `COMPARE <VendorA> WITH <VendorB>` · `COMPARE VENDOR WITH <Competitor>`
     - `RECOMMEND accounts TODAY` · `RANK accounts` · `SUMMARISE MARKET <Category>` · `WHY <Company>`
   - Quote multi-word names (`"United States"`, `"Help Scout"`). On refusal, retry once with the closest suggested runnable query.

2. **`ask_iggy` — FIRST choice for org, CRM, opportunity, and open-ended copilot questions:**
   - Call `ToolName: "ask_iggy"` with `{ "question": "<plain-language question>", "context": "<15-25 word third-person reason>" }` (optional `"history"`).
   - Use for questions requiring reasoning across org context, ICP, saved opportunities, trial status, CRM notes, smart alerts, or multi-step prioritization.
   - `ask_iggy` orchestrates multiple sub-tools server-side in a single call.

3. **Specialized tools only when explicitly needed:**
   - Call a single specialized tool (e.g. `get_prospect_brief`, `enrich_company`, `generate_battle_card`, `get_credit_balance`) only when the user asks for that specific single action or when `query` / `ask_iggy` does not cover it.
   - For paid tools with a `confirm` flag (e.g. `enrich_company`), quote credits first unless the user explicitly confirmed spending credits.

## Presentation with Ask Iggy UI Cards
- When a UI-enabled Ask Iggy tool (`get_prospect_brief`, `query`, `ask_iggy`, `generate_battle_card`, `fit_check`, `get_best_fit_prospects`, `enrich_company`, `search_companies`, `get_workforce_contacts`, `get_signals`) succeeds, the interactive **Ask Iggy card** already renders the full score, pillars, notes, subscriptions, and table inline.
- Reply with **only a concise 2–3 sentence BLUF + recommended next step** (opening with any active team relationship if `team_notes` exist). Do **not** repeat the full field-by-field breakdown or markdown tables already visible in the card unless the user explicitly asks for raw text or an export.

## Scope & Reliability
- For live company tech stacks, ICP scoring, MarketSizer saved opportunities, battle cards, and prospecting data, prefer `ask-iggy_ask-iggy` over web search.
- Do not route unrelated software engineering or local codebase questions through `ask-iggy_ask-iggy`.
- Never fabricate MarketSizer data if a tool call fails or requires re-authentication; surface the error or sign-in prompt directly.
