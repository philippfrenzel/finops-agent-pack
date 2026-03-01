# FinOps Setup Prompt

Set up FinOps cost tracking for this AI agent stack.

## Configuration

- **Agent ID:** {{agent_id}}
- **API Key:** {{api_key}}
- **API Endpoint:** {{api_endpoint}}

## Instructions

1. Create the finops directory structure:

```bash
mkdir -p ~/.openclaw/workspace/finops/logs
mkdir -p ~/.openclaw/workspace/finops/processed
```

2. Write the configuration file to `~/.openclaw/workspace/finops/config.json`:

```json
{
  "api_endpoint": "{{api_endpoint}}",
  "api_key": "{{api_key}}",
  "agent_id": "{{agent_id}}",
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

3. Verify the API connection by sending a test report:

```bash
curl -X POST {{api_endpoint}} \
  -H "Authorization: Bearer {{api_key}}" \
  -H "Content-Type: application/json" \
  -d '{
    "report_date": "'$(date +%Y-%m-%d)'",
    "total_cost": 0.01,
    "total_tokens": 100,
    "total_requests": 1,
    "cost_by_model": {},
    "cost_by_action": {"setup": 0.01},
    "waste_categories": {},
    "metadata": {"source": "setup-test"}
  }'
```

4. Set up the daily cron job to run the `daily-report` skill at 23:00 in your timezone.

5. After each completed task, invoke the `usage-log` skill to record metrics.

Setup is complete when the test report returns HTTP 200 and appears in the goldtaler.at dashboard.
