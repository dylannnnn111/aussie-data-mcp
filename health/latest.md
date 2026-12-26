# Health check

Last run 2026-12-26T01:15:11.551Z against aussie-data-mcp 0.2.1: 3/6 checks passed.

| Check | OK | ms | Series | Latest |
| --- | --- | --- | --- | --- |
| cpi | NO | 499 | - | 503 from data.api.abs.gov.au |
| labour_force | NO | 836 | - | 503 from data.api.abs.gov.au |
| cash_rate | yes | 1192 | 1 | 2026-11-30 = 4.83 |
| lending_rates | yes | 252 | 1 | 2026-11-30 = 7.3 |
| exchange_rates | yes | 217 | 1 | 2026-12 = 0.6519 |
| abs_search | NO | 1280 | - | 503 from data.api.abs.gov.au |

## Needs attention

- cpi: failed - 503 from data.api.abs.gov.au
- labour_force: failed - 503 from data.api.abs.gov.au
- abs_search: failed - 503 from data.api.abs.gov.au

Full history: health/log.jsonl (one line per run).
