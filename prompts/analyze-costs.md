# Cost Analysis Prompt

Analyze the accumulated FinOps data and identify optimization opportunities.

## Parameters

- **Date range:** {{date_range}}
- **Monthly budget:** ${{budget_usd}}

## Analysis Steps

1. **Read all log files** from `~/.openclaw/workspace/finops/logs/` and `~/.openclaw/workspace/finops/processed/` for the date range {{date_range}}.

2. **Calculate totals:**
   - Total cost across all sessions
   - Total tokens consumed
   - Number of sessions by type (chat, cron, heartbeat)
   - Cost per model

3. **Identify waste:**
   - Heartbeat sessions as a percentage of total cost (target: <10%)
   - Sessions with >100k input tokens (possible context pollution)
   - Repeated tasks within 5 minutes (possible retry loops)
   - Sessions using expensive models for simple tasks (possible model downgrade opportunity)

4. **Budget projection:**
   - Daily average cost over the period
   - Projected monthly cost at current rate
   - Days until budget of ${{budget_usd}} is exhausted
   - Remaining budget vs. forecast

5. **Recommendations:**
   - List the top 3 cost reduction opportunities with estimated savings
   - Suggest model downgrades where appropriate
   - Identify caching opportunities
   - Flag any anomalous spending days

## Output Format

Provide a concise report with:
- Summary table (total cost, tokens, sessions, efficiency score)
- Top waste categories with dollar amounts
- Budget status (on track / at risk / over budget)
- Actionable recommendations ranked by estimated savings
