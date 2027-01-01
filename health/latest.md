# Health check

Last run 2027-01-01T01:55:48.003Z against aussie-data-mcp 0.2.1: 3/6 checks passed.

| Check | OK | ms | Series | Latest |
| --- | --- | --- | --- | --- |
| cpi | NO | 771 | - | 503 from data.api.abs.gov.au |
| labour_force | NO | 862 | - | 503 from data.api.abs.gov.au |
| cash_rate | yes | 1429 | 1 | 2026-11-30 = 4.83 |
| lending_rates | yes | 211 | 1 | 2026-11-30 = 7.3 |
| exchange_rates | yes | 251 | 1 | 2026-12 = 0.6491 |
| abs_search | NO | 336 | - | 503 from data.api.abs.gov.au |

## Needs attention

- cpi: failed - 503 from data.api.abs.gov.au
- labour_force: failed - 503 from data.api.abs.gov.au
- abs_search: failed - 503 from data.api.abs.gov.au

Full history: health/log.jsonl (one line per run).
