# Model Cost Rate Reference

Current pricing for common AI models (USD per 1 million tokens). Use these rates in your `config.json` for cost estimation.

Last updated: March 2026.

## Anthropic Models

| Model | Input | Output | Cache Read | Cache Write |
|-------|------:|-------:|-----------:|------------:|
| Claude Opus 4.6 | $15.00 | $75.00 | $1.50 | $18.75 |
| Claude Sonnet 4.6 | $3.00 | $15.00 | $0.30 | $3.75 |
| Claude Haiku 4.5 | $0.80 | $4.00 | $0.08 | $1.00 |

## OpenAI Models

| Model | Input | Output | Cache Read | Cache Write |
|-------|------:|-------:|-----------:|------------:|
| GPT-4o | $2.50 | $10.00 | $1.25 | $2.50 |
| GPT-4o-mini | $0.15 | $0.60 | $0.075 | $0.15 |
| o3-mini | $1.10 | $4.40 | — | — |

## Embedding Models

| Model | Input | Output |
|-------|------:|-------:|
| text-embedding-3-small | $0.02 | — |
| text-embedding-3-large | $0.13 | — |

## config.json Format

```json
{
  "cost_rates": {
    "model-name": {
      "input_per_mtok": 0.0,
      "output_per_mtok": 0.0,
      "cache_read_per_mtok": 0.0,
      "cache_write_per_mtok": 0.0
    }
  }
}
```

## Notes

- Prices are sourced from official provider pricing pages
- Cache pricing only applies to providers that support prompt caching
- Update these rates when providers announce pricing changes
- The `usage-log` skill uses these rates to calculate per-task cost estimates
