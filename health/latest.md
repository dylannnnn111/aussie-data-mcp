# Health check

Last run 2026-12-24T01:30:32.582Z against aussie-data-mcp 0.2.1: 3/6 checks passed.

| Check | OK | ms | Series | Latest |
| --- | --- | --- | --- | --- |
| cpi | NO | 1279 | - | 503 from data.api.abs.gov.au |
| labour_force | NO | 1402 | - | 503 from data.api.abs.gov.au |
| cash_rate | yes | 2473 | 1 | 2026-11-30 = 4.83 |
| lending_rates | yes | 306 | 1 | 2026-11-30 = 7.3 |
| exchange_rates | yes | 303 | 1 | 2026-12 = 0.6487 |
| abs_search | NO | 1177 | - | 503 from data.api.abs.gov.au |

## Needs attention

- cpi: failed - 503 from data.api.abs.gov.au
- labour_force: failed - 503 from data.api.abs.gov.au
- abs_search: failed - 503 from data.api.abs.gov.au

Full history: health/log.jsonl (one line per run).
