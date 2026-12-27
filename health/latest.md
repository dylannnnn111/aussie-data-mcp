# Health check

Last run 2026-12-27T00:53:14.515Z against aussie-data-mcp 0.2.1: 3/6 checks passed.

| Check | OK | ms | Series | Latest |
| --- | --- | --- | --- | --- |
| cpi | NO | 1320 | - | 503 from data.api.abs.gov.au |
| labour_force | NO | 840 | - | 503 from data.api.abs.gov.au |
| cash_rate | yes | 1002 | 1 | 2026-11-30 = 4.83 |
| lending_rates | yes | 243 | 1 | 2026-11-30 = 7.3 |
| exchange_rates | yes | 246 | 1 | 2026-12 = 0.6519 |
| abs_search | NO | 514 | - | 503 from data.api.abs.gov.au |

## Needs attention

- cpi: failed - 503 from data.api.abs.gov.au
- labour_force: failed - 503 from data.api.abs.gov.au
- abs_search: failed - 503 from data.api.abs.gov.au

Full history: health/log.jsonl (one line per run).
