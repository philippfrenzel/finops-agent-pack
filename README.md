# finops-agent-pack

FinOps skill pack for AI agents. Track token usage, estimate costs, and report daily to the [goldtaler.at](https://goldtaler.at) FinOps platform for dashboards, efficiency scoring, and waste detection.

## What this pack does

| Skill | Purpose |
|-------|---------|
| **usage-log** | Captures per-task token usage, cost estimates, and task summary as JSON logs |
| **daily-report** | Aggregates all daily logs and POSTs them to the goldtaler.at FinOps API |

After reporting, you get:

- Cost dashboards with daily/weekly/monthly breakdowns
- Efficiency scoring (0-100) to detect waste
- Waste categorization (retries, unused context, oversized models)
- Budget tracking with overspend alerts
- Optimization recommendations

## Quick start

### 1. Install

```bash
ayaiay install philippfrenzel/finops-agent-pack@1.0.0
```

Or clone this repo and copy the `skills/` directory into your agent's skill folder.

### 2. Get an API key

Sign up at [goldtaler.at](https://goldtaler.at), navigate to **KI FinOps**, and generate your API key (starts with `finops_`).

### 3. Create config

```bash
mkdir -p ~/.openclaw/workspace/finops/{logs,processed}
```

Create `~/.openclaw/workspace/finops/config.json`:

```json
{
  "api_endpoint": "https://goldtaler.at/api/finops/daily-report",
  "api_key": "finops_YOUR_KEY_HERE",
  "agent_id": "my-agent",
  "cost_rates": {
    "claude-opus-4-6": {
      "input_per_mtok": 15.0,
      "output_per_mtok": 75.0,
      "cache_read_per_mtok": 1.5,
      "cache_write_per_mtok": 18.75
    },
    "claude-sonnet-4-6": {
      "input_per_mtok": 3.0,
      "output_per_mtok": 15.0,
      "cache_read_per_mtok": 0.3,
      "cache_write_per_mtok": 3.75
    }
  }
}
```

### 4. Use the skills

After each task, invoke the `usage-log` skill. Set up a daily cron job for the `daily-report` skill.

### 5. View your dashboard

Log in to [goldtaler.at/ki-finops](https://goldtaler.at/ki-finops) to see your cost data.

## Pack contents

```
finops-agent-pack/
  ayaiay.yaml                           # Pack manifest
  skills/
    usage-log.md                         # Per-task tracking skill
    daily-report.md                      # Daily aggregation + API submission skill
  instructions/
    finops-integration-guide.md          # Full setup guide for any agent framework
    cost-rate-reference.md               # Current model pricing table
  prompts/
    setup-finops.md                      # Setup prompt template
    analyze-costs.md                     # Cost analysis prompt template
```

## API reference

The goldtaler.at FinOps API accepts daily cost reports and provides dashboard data:

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/api/finops/daily-report` | POST | Bearer `finops_*` | Submit a daily cost report |
| `/api/finops/dashboard` | GET | Session | Dashboard overview |
| `/api/finops/efficiency-score` | GET | Session | Current efficiency score + trend |
| `/api/finops/cost-trends` | GET | Session | Historical cost data |
| `/api/finops/alerts` | GET | Session | Active cost alerts |

Full API documentation: [goldtaler.at/ki-finops/docs](https://goldtaler.at/ki-finops/docs)

## Daily report schema

```json
{
  "report_date": "2026-03-01",
  "total_cost": 8.52,
  "total_tokens": 392000,
  "total_requests": 12,
  "cost_by_model": { "claude-opus-4-6": 5.20 },
  "cost_by_action": { "chat": 5.10, "cron": 2.42 },
  "waste_categories": { "heartbeat_overhead": 0.80 },
  "metadata": { "task_summaries": ["..."], "models_used": {"claude-opus-4-6": 3} }
}
```

## Works with

- Openclaw / Claude Code
- LangChain / LangGraph
- CrewAI
- AutoGen
- Any custom agent stack that can POST JSON

See `instructions/finops-integration-guide.md` for framework-specific notes.

## License

MIT
