# Health check

Last run 2027-01-02T01:59:49.177Z against aussie-data-mcp 0.2.1: 3/6 checks passed.

| Check | OK | ms | Series | Latest |
| --- | --- | --- | --- | --- |
| cpi | NO | 886 | - | 503 from data.api.abs.gov.au |
| labour_force | NO | 328 | - | 503 from data.api.abs.gov.au |
| cash_rate | yes | 1189 | 1 | 2026-11-30 = 4.83 |
| lending_rates | yes | 219 | 1 | 2026-11-30 = 7.3 |
| exchange_rates | yes | 197 | 1 | 2026-12 = 0.6491 |
| abs_search | NO | 759 | - | 503 from data.api.abs.gov.au |

## Needs attention

- cpi: failed - 503 from data.api.abs.gov.au
- labour_force: failed - 503 from data.api.abs.gov.au
- abs_search: failed - 503 from data.api.abs.gov.au

Full history: health/log.jsonl (one line per run).
