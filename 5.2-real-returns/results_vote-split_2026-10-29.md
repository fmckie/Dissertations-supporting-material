# Exploratory vote-split results

**Post hoc and exploratory. Filed 29 October 2026.**

For the study results, I report only saved outputs from the [Study 1 real-data notebook](notebook_vote-split_2026-10-29.ipynb) and [Study 1S notebook](../5.1-generated-returns/notebook_vote-split-generated-returns_2026-10-29.ipynb). Both record local CPU runs, not Colab execution. I ran no analysis, refitted nothing and repeated no bootstrap for this note.

I score 5-0, 4-1 and 3-2 as minority sizes 0, 1 and 2. Higher scores predict `majority_wrong`. Full-period AUROC uses complete councils across 458 scheduled sessions, including training and calibration. The saved 95 percent intervals use moving blocks of ten scheduled dates, excluding incomplete councils only after resampling. Every path retained all 2,000 bootstrap attempts. The test-only AUROC is a separate descriptive point estimate without a new interval.

## Real data

I find no evidence that disagreement ranks real-data failure. The full-period AUROC is **0.517 [0.472, 0.560]**, rounded to three decimals, on 455/458 complete councils. The 5-0, 4-1 and 3-2 groups have 87/175 (49.7%), 44/94 (46.8%) and 99/186 (53.2%) errors respectively.

On all 93 test councils, the score AUROC is 0.5075, beside the filed tier 0 referee value of 0.499 and tier 1 value of 0.542. I compare these test values descriptively, not the full-period score against the test referees.

## Study 1S paths

I copy all fourteen saved rows below. Split columns give wrong forecasts over complete councils and their error percentage. Test n is the complete subset of 93 scheduled test dates. Only the test-score column shares the referee's evaluation window. I retain the notebooks' displayed precision.

| Path | 5-0 wrong/n (%) | 4-1 wrong/n (%) | 3-2 wrong/n (%) | Full-period AUROC (95% interval) | Test n | Test score AUROC | Filed tier 0 referee test AUROC |
|---|---|---|---|---|---|---|---|
| cell_1 | 88/170 (51.8%) | 59/119 (49.6%) | 88/166 (53.0%) | 0.5057 (0.4615, 0.5509) | 92 | 0.5481 | 0.5663 |
| cell_2 | 94/178 (52.8%) | 62/124 (50.0%) | 74/153 (48.4%) | 0.4793 (0.4301, 0.5272) | 92 | 0.3647 | 0.4922 |
| cell_3 | 82/207 (39.6%) | 47/107 (43.9%) | 65/143 (45.5%) | 0.5286 (0.4830, 0.5860) | 93 | 0.5328 | 0.5837 |
| cell_4 | 81/146 (55.5%) | 79/132 (59.8%) | 90/178 (50.6%) | 0.4746 (0.4245, 0.5346) | 93 | 0.5428 | 0.4894 |
| cell_5 | 102/203 (50.2%) | 44/104 (42.3%) | 66/148 (44.6%) | 0.4707 (0.4219, 0.5215) | 93 | 0.4951 | 0.5755 |
| cell_6 | 88/167 (52.7%) | 62/124 (50.0%) | 78/166 (47.0%) | 0.4736 (0.4209, 0.5186) | 93 | 0.5387 | 0.4962 |
| cell_7 | 81/185 (43.8%) | 58/117 (49.6%) | 81/154 (52.6%) | 0.5415 (0.4951, 0.5905) | 93 | 0.4856 | 0.5359 |
| cell_8 | 95/181 (52.5%) | 54/116 (46.6%) | 81/160 (50.6%) | 0.4901 (0.4495, 0.5447) | 92 | 0.4976 | 0.5062 |
| cell_9 | 91/185 (49.2%) | 53/116 (45.7%) | 83/155 (53.5%) | 0.5184 (0.4662, 0.5630) | 93 | 0.5220 | 0.5306 |
| cell_10 | 84/166 (50.6%) | 58/119 (48.7%) | 74/171 (43.3%) | 0.4657 (0.4156, 0.5171) | 92 | 0.4619 | 0.5648 |
| cell_3_R2 | 82/219 (37.4%) | 46/116 (39.7%) | 67/123 (54.5%) | 0.5708 (0.5206, 0.6217) | 93 | 0.5509 | 0.5580 |
| cell_3_R3 | 76/242 (31.4%) | 46/108 (42.6%) | 46/107 (43.0%) | 0.5615 (0.5041, 0.6170) | 93 | 0.6532 | 0.5660 |
| cell_3_R4 | 79/223 (35.4%) | 38/108 (35.2%) | 69/126 (54.8%) | 0.5797 (0.5306, 0.6197) | 92 | 0.5234 | 0.5116 |
| cell_3_R5 | 80/209 (38.3%) | 43/101 (42.6%) | 49/145 (33.8%) | 0.4821 (0.4363, 0.5314) | 93 | 0.5042 | 0.6942 |

## What I take from the pattern

I find no detectable failure information in disagreement where the council showed no evidence of learning the process. All non-cell-3 intervals include 0.5. On three of the five cell 3 paths, R2, R3 and R4, disagreement is weakly associated with failure and the ordinary intervals lie above 0.5. Base cell 3 and R5 include it. I use "learned" only as shorthand for the [earlier descriptive evidence of responding to positive momentum](../5.1-generated-returns/results_main-analysis_2026-10-18.md#what-i-take-from-the-pattern), not proof that the models recovered the process. An interval containing 0.5 does not prove zero underlying association.

R5 has test vote-split AUROC 0.5042 beside referee AUROC 0.6942. R3 shows the reverse ordering, 0.6532 beside 0.5660. I treat these contrasts as descriptive only. Neither has a paired interval or superiority test for the difference.

I retain bloc structure as a description of the council, not an explanation of the null. In the [saved instrument check](../mvp/colab_vote_split_instrument_check.ipynb), perfectly shared errors within blocs gave AUROC 0.7718 [0.7315, 0.8194], above the independent condition's point estimate of 0.7222. This contradicts the expectation I fixed in the [method note](../Planning/Note%20-%20Vote-Split%20Instrument%20Check%2C%2029%20October%202026.md) that bloc sharing would move AUROC towards 0.5. Bloc structure alone does not remove the vote-split signal in this illustrative check. The real-data null, 0.517 [0.472, 0.560], is descriptively closer to the chance condition, 0.4782 [0.4358, 0.5224]. I keep the [shared-error correlations](../5.4-stopping/results_shared-errors_2026-10-20.md#pairwise-binary-error-correlations), describing Gemma, Phi and Nemo versus Granite and Llama in Study 1S and Study 2, without treating them as the cause of the Study 1 null. This methods check does not establish a cause of any LLM or market result.

I link the [label-blind return-matching diagnostic](../Planning/Note%20-%20Label-Blind%20Return-Matching%20Diagnostic%2C%2029%20October%202026.md) as pending at this pre-run update, without interpreting it here.

## Limits

I retain fourteen uncorrected Study 1S intervals, not a corrected family. I do not pool paths or studies, reverse the score, create a pass or change a historical gate. These post hoc, exploratory associations require all five votes. They do not establish advance prediction or query savings.

I disclose prior exposure to the [September reactive-policy comparison](results_test-report_2026-09-09.md#reactive-policies-could-not-reach-every-requested-calibration-coverage), which already exposed vote margin against accuracy on Study 1. I had also seen the Study 1S council accuracies, disagreement rates and referee results before fixing this question. The agreement and error relationship was not wholly uninspected. I leave Study 1's nulls, Gate C FAIL, the Study 1S primary verdicts and the tracker unchanged.
