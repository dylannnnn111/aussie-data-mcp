# Health check

Last run 2026-12-25T01:23:59.692Z against aussie-data-mcp 0.2.1: 3/6 checks passed.

| Check | OK | ms | Series | Latest |
| --- | --- | --- | --- | --- |
| cpi | NO | 885 | - | 503 from data.api.abs.gov.au |
| labour_force | NO | 1098 | - | 503 from data.api.abs.gov.au |
| cash_rate | yes | 963 | 1 | 2026-11-30 = 4.83 |
| lending_rates | yes | 346 | 1 | 2026-11-30 = 7.3 |
| exchange_rates | yes | 277 | 1 | 2026-12 = 0.6519 |
| abs_search | NO | 509 | - | 503 from data.api.abs.gov.au |

## Needs attention

- cpi: failed - 503 from data.api.abs.gov.au
- labour_force: failed - 503 from data.api.abs.gov.au
- abs_search: failed - 503 from data.api.abs.gov.au

Full history: health/log.jsonl (one line per run).
