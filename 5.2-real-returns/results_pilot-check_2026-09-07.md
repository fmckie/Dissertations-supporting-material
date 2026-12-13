# Gate C report, council pilot

*Generated 2026-09-07 15:27 UTC by `05_gate_c.py`.
Criteria are fixed in `preregistration.md`.*

**Verdict: FAIL.**

## Criteria

| Check | Value | Criterion | Result |
|---|---|---|---|
| min parse rate per member | 0.9833 | >= 0.95 | pass |
| max one-sided share | 0.85 | <= 0.9 | pass |
| disagreement rate | 0.6441 | 0.1 to 0.6 | FAIL |
| complete council days | 59 | 60 attempted | pass |
| determinism rerun | True | identical votes over 50 rows | pass |

## Per member

| member           |   sessions |   parsed |   parse_rate |   up_share |   one_sided |   retries |
|:-----------------|-----------:|---------:|-------------:|-----------:|------------:|----------:|
| gemma3-4b        |         60 |       60 |       1      |     0.85   |      0.85   |         0 |
| granite33-8b     |         60 |       60 |       1      |     0.45   |      0.55   |         0 |
| llama32-3b       |         60 |       60 |       1      |     0.2833 |      0.7167 |         0 |
| mistral-nemo-12b |         60 |       60 |       1      |     0.7833 |      0.7833 |         0 |
| phi35-mini       |         60 |       59 |       0.9833 |     0.6441 |      0.6441 |         1 |

## Vote distribution over complete council days

| votes up | days |
|---|---|
| 0 of 5 | 5 |
| 1 of 5 | 7 |
| 2 of 5 | 9 |
| 3 of 5 | 14 |
| 4 of 5 | 8 |
| 5 of 5 | 16 |

Every criterion above is a mechanical diagnostic. None of them reads council accuracy,
referee performance or anything computed on the calibration or test blocks. That
restriction is what keeps the single permitted Gate C pivot from becoming a way of
fitting the roster to the data.
