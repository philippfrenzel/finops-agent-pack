# FinOps Integration Guide

Step-by-step guide for connecting any AI agent stack to the goldtaler.at FinOps platform.

## What is Agent FinOps?

Agent FinOps brings financial operations discipline to AI agent stacks. Instead of guessing what your agents cost, you get:

- **Cost dashboards** with daily/weekly/monthly breakdowns
- **Efficiency scoring** to detect waste (retries, unused context, oversized models)
- **Waste categorization** so you know where money is lost
- **Budget tracking** with alerts before you overspend
- **Optimization recommendations** based on your usage patterns

## Architecture

```
Your Agent Stack                   goldtaler.at
┌──────────────┐                  ┌──────────────────┐
│  usage-log   │ writes JSON      │                  │
│  skill       │───────────────►  │  /api/finops/    │
│  (per task)  │  to local disk   │  daily-report    │
└──────────────┘                  │                  │
       │                          │  Dashboard       │
       ▼                          │  Efficiency      │
┌──────────────┐  POST daily      │  Alerts          │
│ daily-report │──────────────►   │  Recommendations │
│ cron job     │  aggregated      │                  │
│ (23:00)      │  JSON            └──────────────────┘
└──────────────┘
```

## Setup Steps

### 1. Create a goldtaler.at account

Sign up at [goldtaler.at](https://goldtaler.at). The FinOps service is available from the KI FinOps section in the main navigation.

### 2. Generate an API key

After login, navigate to **KI FinOps** or your **Profile** page. Your API key starts with `finops_` and is shown only once — store it securely.

Alternatively, call the registration endpoint:

```bash
curl -X POST https://goldtaler.at/api/finops/register \
  -H "Cookie: <your-session-cookie>" \
  -H "Content-Type: application/json" \
  -d '{"company_name": "My AI Stack"}'
```

### 3. Create the local directory structure

```bash
mkdir -p ~/.openclaw/workspace/finops/logs
mkdir -p ~/.openclaw/workspace/finops/processed
```

### 4. Create config.json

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
    },
    "gpt-4o": {
      "input_per_mtok": 2.5,
      "output_per_mtok": 10.0,
      "cache_read_per_mtok": 1.25,
      "cache_write_per_mtok": 2.5
    }
  }
}
```

Save this to `~/.openclaw/workspace/finops/config.json`.

### 5. Install the skills

If using ayaiay:

```bash
ayaiay install philippfrenzel/finops-agent-pack@1.0.0
```

Or manually copy `skills/usage-log.md` and `skills/daily-report.md` into your agent's skill directory.

### 6. Configure the daily cron job

Set up a daily scheduled task that invokes the `daily-report` skill. The exact mechanism depends on your agent framework:

- **Openclaw:** Add to `~/.openclaw/cron/jobs.json`
- **LangChain/CrewAI:** Use your framework's scheduler or system crontab
- **Custom:** Any scheduler that can trigger an agent turn

### 7. Test the integration

Send a test report to verify connectivity:

```bash
curl -X POST https://goldtaler.at/api/finops/daily-report \
  -H "Authorization: Bearer finops_YOUR_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "report_date": "2026-03-01",
    "total_cost": 0.05,
    "total_tokens": 1500,
    "total_requests": 1,
    "cost_by_model": {"claude-sonnet-4-6": 0.05},
    "cost_by_action": {"chat": 0.05},
    "waste_categories": {}
  }'
```

Expected response: `{"ok": true, "report_id": "...", "message": "Daily report saved"}`

### 8. View your dashboard

Log in to goldtaler.at and navigate to **KI FinOps**. Your submitted data appears immediately in the dashboard with cost breakdowns, efficiency scores, and trend charts.

## Framework-Specific Notes

### Openclaw / Claude Code

The skills in this pack are designed for the Openclaw SKILL.md format. Invoke `usage-log` after each task, and schedule `daily-report` as a nightly cron job.

### LangChain / LangGraph

Wrap your LLM calls with a callback that logs token usage. At end of day, aggregate and POST using the daily-report schema.

### CrewAI

Use a custom tool or callback on each agent step to capture metrics. Aggregate via a dedicated reporting agent or external script.

### Custom Stacks

The API is framework-agnostic. As long as you can POST JSON with a Bearer token, you can integrate. See the API documentation at [goldtaler.at/ki-finops/docs](https://goldtaler.at/ki-finops/docs).
