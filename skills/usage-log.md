# Usage Log — Per-Task Cost Tracking

## Overview

This skill captures token usage, cost estimates, and a task summary after each completed task. It writes structured JSON logs that are later aggregated and submitted to the goldtaler.at FinOps API by the `daily-report` skill.

**When to invoke:** After every completed task or session.

## Prerequisites

Create the following directory structure and config file before first use:

```
~/.openclaw/workspace/finops/
  config.json
  logs/
  processed/
```

The `config.json` must contain your API endpoint, API key, agent ID, and model cost rates. See the `cost-rate-reference` instruction for current pricing.

## Workflow

### Step 1 — Load configuration

Read `~/.openclaw/workspace/finops/config.json` to get the `agent_id` and cost rates for the models you use.

### Step 2 — Estimate session metrics

Estimate the following values based on the current conversation:

| Field | How to estimate |
|-------|----------------|
| `model` | The model used in this session (e.g. `claude-opus-4-6`, `gpt-4o`) |
| `session_type` | `chat` (interactive), `cron` (scheduled job), `heartbeat` (health check) |
| `input_tokens` | ~4 characters per token, sum all user messages + system prompts |
| `output_tokens` | ~4 characters per token, sum all assistant responses |
| `cached_reads` | ~30% of input tokens for longer sessions with repeated context |
| `cache_writes` | ~10% of input tokens for sessions with new context |
| `duration_seconds` | Estimated wall-clock duration of the session |
| `tools_used` | List of tools invoked (Read, Write, Bash, etc.) |
| `channel` | Where the session ran: `cli`, `webchat`, `whatsapp`, `api` |
| `task_summary` | 1-2 sentence summary of what was accomplished |

### Step 3 — Calculate costs

Use the rates from `config.json` to compute USD costs:

```
input_cost    = input_tokens  / 1,000,000 * cost_rates[model].input_per_mtok
output_cost   = output_tokens / 1,000,000 * cost_rates[model].output_per_mtok
cache_read    = cached_reads  / 1,000,000 * cost_rates[model].cache_read_per_mtok
cache_write   = cache_writes  / 1,000,000 * cost_rates[model].cache_write_per_mtok
total         = input_cost + output_cost + cache_read + cache_write
```

### Step 4 — Write the JSON log

Create the directory for today if it doesn't exist, then write the log file.

**Path:** `~/.openclaw/workspace/finops/logs/YYYY-MM-DD/HH-mm-ss.json`

**Schema:**

```json
{
  "id": "ul-YYYYMMDD-HHmmss",
  "timestamp": "2026-03-01T15:30:00Z",
  "agent_id": "my-agent",
  "model": "claude-opus-4-6",
  "session_type": "chat",
  "task_summary": "Built the FinOps integration skill pack",
  "token_usage": {
    "input_tokens": 45000,
    "output_tokens": 12000,
    "cached_reads": 13500,
    "cache_writes": 4500
  },
  "cost_estimate_usd": {
    "input_cost": 0.675,
    "output_cost": 0.900,
    "cache_read_cost": 0.020,
    "cache_write_cost": 0.084,
    "total": 1.679
  },
  "duration_seconds": 300,
  "tools_used": ["Read", "Write", "Bash"],
  "channel": "cli"
}
```

### Step 5 — Confirm

Print a short summary:

```
Usage log saved: finops/logs/2026-03-01/15-30-00.json
Estimated cost: $1.68 (45k in, 12k out tokens)
Model: claude-opus-4-6 | Session: chat | Duration: ~5min
```

## Important notes

- Token estimates are approximations, not exact API metrics. They are good enough for cost tracking and trend analysis.
- Cost rates in `config.json` must be updated manually when providers change pricing.
- Log files are NOT deleted automatically. The `daily-report` skill moves them to `processed/` after successful submission.
