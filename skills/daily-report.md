# Daily Report — Aggregate and Submit to FinOps API

## Overview

This skill reads all per-task JSON logs for the current day, aggregates them into a single daily report, and POSTs it to the goldtaler.at FinOps API. It is designed to run as a scheduled cron job (e.g. daily at 23:00).

**When to invoke:** Once per day, typically via cron. Can also be run manually.

## Prerequisites

- `~/.openclaw/workspace/finops/config.json` must exist with a valid `api_key` and `api_endpoint`
- Per-task logs must exist in `~/.openclaw/workspace/finops/logs/YYYY-MM-DD/` (created by the `usage-log` skill)

## Workflow

### Step 1 — Load configuration

Read `~/.openclaw/workspace/finops/config.json` to get:
- `api_endpoint` — the goldtaler.at API URL
- `api_key` — your `finops_` prefixed Bearer token
- `agent_id` — your agent identifier

### Step 2 — Determine today's date

Use the current date in `YYYY-MM-DD` format (in your configured timezone, e.g. `Europe/Vienna`).

### Step 3 — Read all logs for today

Read every `.json` file from `~/.openclaw/workspace/finops/logs/YYYY-MM-DD/`.

If no log files exist for today, report "No logs for today" and exit.

### Step 4 — Aggregate the data

Combine all per-task logs into a single report:

| Aggregated field | Calculation |
|-----------------|-------------|
| `total_tokens` | Sum of all `input_tokens + output_tokens + cached_reads + cache_writes` |
| `total_cost` | Sum of all `cost_estimate_usd.total` |
| `total_requests` | Count of JSON files |
| `cost_by_model` | Group `cost_estimate_usd.total` by `model` field |
| `cost_by_action` | Group `cost_estimate_usd.total` by `session_type` |
| `waste_categories` | `{ "heartbeat_overhead": sum of costs where session_type = "heartbeat" }` |
| `metadata.task_summaries` | Array of all `task_summary` strings |
| `metadata.models_used` | Count per model |
| `metadata.avg_duration_seconds` | Average of all `duration_seconds` |

### Step 5 — Submit to the API

Send the aggregated report:

```bash
curl -X POST <api_endpoint> \
  -H "Authorization: Bearer <api_key>" \
  -H "Content-Type: application/json" \
  -d '{
    "report_date": "2026-03-01",
    "total_cost": 8.52,
    "total_tokens": 392000,
    "total_requests": 12,
    "cost_by_model": {
      "claude-opus-4-6": 5.20,
      "claude-sonnet-4-6": 3.32
    },
    "cost_by_action": {
      "chat": 5.10,
      "cron": 2.42,
      "heartbeat": 1.00
    },
    "waste_categories": {
      "heartbeat_overhead": 0.80
    },
    "metadata": {
      "task_summaries": ["Task 1 summary", "Task 2 summary"],
      "models_used": {"claude-opus-4-6": 3, "claude-sonnet-4-6": 5},
      "avg_duration_seconds": 180
    }
  }'
```

**Expected response (HTTP 200):**

```json
{
  "ok": true,
  "report_id": "rpt_abc123",
  "message": "Daily report saved"
}
```

### Step 6 — Archive processed logs

On success (HTTP 200):
1. Create `~/.openclaw/workspace/finops/processed/YYYY-MM-DD/`
2. Move all processed JSON files from `logs/YYYY-MM-DD/` to `processed/YYYY-MM-DD/`

On failure:
- Leave files in `logs/` — they will be picked up on the next run
- Log the error for debugging

### Step 7 — Report result

Print a summary:

```
FinOps daily report submitted successfully.
Date: 2026-03-01 | Cost: $8.52 | Tokens: 392k | Sessions: 12
API response: 200 OK (report_id: rpt_abc123)
Archived 12 log files to processed/2026-03-01/
```

## Error handling

- **No logs:** Exit gracefully with a message, do not POST an empty report
- **API unreachable:** Keep logs in place, they accumulate and will be sent next time
- **Invalid API key:** Log the error clearly, suggest checking `config.json`
- **Partial failure:** If some logs are malformed, skip them, report which ones failed, and aggregate the rest

## Cron job setup

To run this skill daily, register it in your agent's cron system. Example for Openclaw:

```json
{
  "name": "finops-daily-report",
  "schedule": { "kind": "cron", "expr": "0 23 * * *", "tz": "Europe/Vienna" },
  "payload": {
    "kind": "agentTurn",
    "message": "Run the daily-report skill from the finops-agent-pack."
  }
}
```
