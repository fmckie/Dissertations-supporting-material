# Post-MVP recognisability diagnostic, 9 September 2026

**The combined inputs rank rescue days well in this calibration block, but the fixed top-quarter budget produces no net rescue.** This is a small, post-MVP diagnostic, not an optimised policy or proof of a forecasting improvement.

I followed the opportunity question in [PROJECT-TRACKER.md](PROJECT-TRACKER.md), D-13, and the [preceding transition diagnostic](<results_opportunity-diagnostic_2026-09-09.md>). A **rescue** means Fixed-1 is wrong and Fixed-5 is right; **harm** means the reverse. Unchanged includes both-right and both-wrong days.

## The fixed comparison

I fitted separate rescue and harm logistic regressions for each of three input sets. Every fit used L2 regularisation, **C = 1**, the existing standard-scaler/liblinear pipeline and seed 42. I fitted scaling and coefficients on **272 complete training days only**, including 16 rescues and 28 harms. I scored **all 90 complete calibration days**, including eight rescues, ten harms and 72 unchanged outcomes. Two incomplete train days and one incomplete calibration day were excluded, not counted as errors.

AUROC measures ranking, with 0.50 as the chance reference. Average precision (AP) measures how strongly positives appear near the top; its no-skill reference is their frequency: **8/90 = 0.089 for rescue**, **10/90 = 0.111 for harm**.

| Fixed inputs | Rescue AUROC | Rescue AP | Harm AUROC | Harm AP | Top-quarter rescues | Harms | Unchanged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Eight tier-0 market features | 0.704 | 0.240 | 0.456 | 0.109 | 1 | 1 | 21 |
| First member's six permitted outputs | 0.779 | 0.256 | 0.776 | 0.276 | 5 | 7 | 11 |
| Both sets, 14 inputs | 0.881 | 0.503 | 0.781 | 0.249 | 5 | 5 | 13 |
| No-skill reference, not a fitted model | 0.500 | 0.089 | 0.500 | 0.111 | - | - | - |

The market inputs are the eight frozen tier-0 features. The first member is Gemma: I used only `vote`, `confidence`, `logprob_mean`, `logprob_min`, `entropy_first` and `n_generated`. Later members' votes define the rescue/harm outcomes, but no later-member output enters a predictor.

I ranked each view's calibration days by **P(rescue) minus P(harm)**. The **preselected diagnostic budget was 25%**, not a threshold chosen for good results. Rounding up selects **23 of 90 days, 25.56%**; exact score ties favour the earliest date. I did not search C, input subsets, budgets or thresholds, select a winning controller, or refit on calibration.

## What this means

Rescues appear recognisable by ranking within this reused block, especially with combined inputs. That is not enough: escalating on its selected days would rescue five answers and spoil five. Market-only also breaks even; first-member-only spoils two more answers than it rescues. None of these three fixed rankings gives a positive net count at this budget.

There are only **eight calibration rescues and ten harms**, so individual days can move these metrics substantially. The diagnostic was proposed after the MVP, and calibration has already informed earlier work. These are descriptive comparisons without confidence intervals, fresh holdout confirmation or a claim that the predicted probabilities are calibrated. They do not establish future predictability or replace the sealed result. Gate C FAIL and tracker statuses remain unchanged.

## Reproduction and checks

[Code](mvp/post_mvp/recognisability.py) accepts `--log`, `--features` and `--labels`. I used `mvp/council_full_results/20260907T202302Z/council_log.parquet`, `mvp/features.parquet` and `mvp/daily_panel.parquet`. Eight audited parquet reads applied the frozen train/calibration date filters before loading; paid-output reads also filtered to Gemma in the reader. No raw test rows loaded, and the final-read stamp stayed byte-for-byte unchanged.

[Five new synthetic tests](mvp/tests/test_recognisability.py) cover hand-calculated AUROC/AP, the fixed budget, deterministic ties, train-only scaling and coefficients, exclusion of incomplete fitting days, and input/read boundaries. **35 affected tests passed in 1.03s.** The frozen evaluator and sealed methods were not modified or rerun.
