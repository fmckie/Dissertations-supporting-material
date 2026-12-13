# Post-MVP opportunity diagnostic, 9 September 2026

**Extra models sometimes rescue a wrong first answer, but they spoil more answers than they rescue in both blocks.** I can show potential benefit with hindsight, not that I can identify those days before the outcome.

This is a post-MVP follow-up to the marginal-value question in [PROJECT-TRACKER.md](PROJECT-TRACKER.md), D-13. It is not a retrospective pilot, a new controller or a new sealed endpoint. I kept the [frozen query order and decision rules](../5.2-real-returns/protocol_exploratory-test_2026-09-07.md): Gemma, Granite, Llama, Phi, Mistral Nemo; Fixed-1 uses Gemma's vote, Fixed-5 uses a strict five-member majority.

## What changes when I ask all five?

I compared each prediction with the day's true direction. The four transition counts include only days with all five valid answers.

| Fixed-1 to Fixed-5 | Train | Calibration |
| --- | ---: | ---: |
| Wrong to right: beneficial | 16 | 8 |
| Right to wrong: harmful | 28 | 10 |
| Right to right | 117 | 32 |
| Wrong to wrong | 111 | 40 |
| Complete councils | 272 | 90 |
| Incomplete councils, excluded above | 2 | 1 |
| All scheduled days | 274 | 91 |

On the two incomplete train days, Fixed-1 was right once and wrong once. On the incomplete calibration day it was wrong. Fixed-1 answered on all three; I did not treat an incomplete council as a wrong Fixed-5 prediction.

## The hindsight-only ceiling

I pretend I already know which days Fixed-1 is wrong and Fixed-5 is right. I ask the other four models only on those days and otherwise keep the first answer. This uses the realised outcome, so it is **not an available trading or forecasting policy**. It is the maximum observed accuracy for choosing between these two answers at full coverage on complete-council days, not a ceiling for other policies or future data.

| Complete-council days only | Train | Calibration |
| --- | ---: | ---: |
| Fixed-1 accuracy | 145/272 = 53.31% | 42/90 = 46.67% |
| Fixed-5 accuracy | 133/272 = 48.90% | 40/90 = 44.44% |
| Hindsight ceiling | 161/272 = 59.19% | 50/90 = 55.56% |
| Ceiling gain over Fixed-1 | 5.88 percentage points | 8.89 percentage points |
| Hindsight total queries | 336 | 122 |
| Hindsight queries per day | 1.235 | 1.356 |

For N days and B beneficial transitions, query cost is **N + 4B**, not N + 5B: the first model was already queried. Fixed-1 costs one query per day and Fixed-5 costs five.

For all scheduled days, I keep Fixed-1 on incomplete councils and still charge its query. The hindsight calculation then gives **162/274 = 59.12%** on train at **338 queries, 1.234 per day**, and **50/91 = 54.95%** on calibration at **123 queries, 1.352 per day**. Coverage is 100% in both. These are separate from the complete-case ceiling above.

## What I can conclude

There is something to rescue: 16 train errors and eight calibration errors. But always escalating loses 12 correct train answers and two calibration answers overall. A useful controller would have to distinguish rescues from harmful changes cheaply; this diagnostic does not show that distinction is learnable. The ceiling is label-informed hindsight, with no confidence interval, out-of-sample guarantee or new go/no-go threshold. Gate C FAIL and tracker statuses remain unchanged.

## Data and checks

- Train: 2 October 2024 to 4 November 2025; calibration: 5 November 2025 to 18 March 2026. I analysed them separately, never pooled them.
- Sources: `mvp/council_full_results/20260907T202302Z/council_log.parquet` and `mvp/daily_panel.parquet`. I selected only dates, member names, parse status, votes and labels. No features or token-cost estimates were used.
- [Diagnostic code](mvp/post_mvp/opportunity.py), run with `--log` and `--labels`, made four date-filtered parquet reads: 1,370 council rows and 274 labels for train; 455 council rows and 91 labels for calibration. The runtime guard checked the filters before each read and checked the returned dates.
- [Synthetic tests](mvp/tests/test_opportunity.py) cover hand-calculated counts and query costs, separate splits with test rows physically present but filtered out, rejection of out-of-block rows, and no complete councils. Affected checks: **23 passed in 1.19s**.
- No test rows loaded, model fitted, controller tuned, sealed file changed or final evaluation rerun. The existing final-read stamp is byte-for-byte unchanged.
