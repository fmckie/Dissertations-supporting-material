# Disagreement endpoint, results, 3 December 2026

*Filed 3 December 2026 under row E-28 in the [project tracker](../PROJECT-TRACKER.md). Registered secondary, run late and not blind. I take every number below from the printed outputs of the [executed notebook](notebook_narrow-vote-test_2026-12-03.ipynb) and its [output JSON](executed/disagreement_endpoint_thin_majority.json). I ran the notebook in Colab. The filing record describes the checks on the returned files separately. It records no independent calculation of `thin_majority` from the stored votes as part of those checks, either before or after the run. The [pre-registration](protocol_real-returns_registered-2026-08-05_amended-2026-09-18.md) fixed this endpoint on 5 August 2026, at line 25, and the test read of 9 September 2026 left it out. This is a further read of the same 93 test dates, made when I knew every filed result. It changes no registered result. Gate C FAIL and the tier 0 and tier 1 nulls stand as filed. I assume neither further approval nor notification.*

## What I found

A narrow majority is a day on which all five members of the ensemble voted and split three to two. The registration calls this target `thin_majority`. The endpoint asks whether the eight prior-close features of tier 0 can rank the days on which the vote will be narrow.

The features rank narrow-majority days better than the base rate. The test AUROC is 0.689, with a 95% interval of 0.517 to 0.842 on the 93 complete test days, of which 37 had a narrow majority. A constant base rate scores 0.50. The interval sits above 0.50, so the run meets the first reading rule.

I cannot say the features add to persistence. Persistence, B4 in the registration, scores each day by yesterday's value of the same target. It reaches 0.542 on the same 93 days. The paired difference is +0.147, with a 95% interval of -0.057 to +0.347. The interval includes zero, so the run does not meet the second reading rule.

The point estimate is above the primary's 0.60 bar, and the lower end of its interval is below it. I attached no rule to that bar before the run, so I draw no reading from it.

## The two reading rules

The registration sets no bar for a secondary endpoint, so I fixed two reading rules in the notebook before the run. They are dated 3 December 2026 and are not registered. The first says the features predict a narrow majority better than its base rate only if the 95% interval for the test AUROC sits above 0.50. The second says they add to persistence only if the interval for the paired difference sits above zero, which is the primary's B4 rule applied to this target. I rejected applying the whole of Gate D, because the registration wrote it for the primary only. I rejected printing numbers with no rule, because I could then have picked a reading afterwards.

## The numbers

| Block | 5-0 days | 4-1 days | 3-2 days | Complete days | Base rate |
|---|---|---|---|---|---|
| Train | 106 | 57 | 109 | 272 | 0.401 |
| Calibration | 33 | 17 | 40 | 90 | 0.444 |
| Test | 36 | 20 | 37 | 93 | 0.398 |

The base rate is the share of complete days with a 3-2 split. The referee chose `C` = 1.0 on the calibration block, where the four candidate values scored 0.6910, 0.7165, 0.7265 and 0.7230 in order. Those four are calibration scores that picked `C`, not test results. Both bootstraps kept all 2,000 resamples, and all 93 test days entered the paired comparison. The three vote-split columns sum to 175, 94 and 186 days, which are the totals in the [vote-split results](results_vote-split_2026-10-29.md) of 29 October.

## How far to trust it

The read was not blind. I prepared it knowing every filed result, including the copy effect, the two voting blocs and the vote-split counts of 29 October. Yesterday's return is one of the eight features. A marker may fairly give the result little weight for that reason.

The interval is wide. The test block has 93 days, and the lower end of the interval is 0.017 above 0.50. I make no significance claim beyond the two rules.

It is a second read of the test block. The registration says the test block is read once, and that read was on 9 September 2026. The tier 1 secondary filed on 16 September is the precedent for a registered secondary after the read.

The second disagreement secondary stays unrun. The registration names a continuous `divergence` target and gives it no statistic and no model, and the registered referee is a classifier. With five members it takes three values, 0, 0.4 and 0.8, and the top one is `thin_majority`. I rejected choosing a statistic for it now, because any choice would be a number picked after the fact.

## What this does and does not answer

It answers the registered question that the September read left unrun. By the first rule, the eight features carry some information about which days the ensemble splits narrowly.

It does not say that a narrow split marks a wrong majority. The same features scored 0.499 (0.382 to 0.590) on the primary target, a wrong majority, in the read of 9 September. The vote-split results of 29 October found no evidence that disagreement ranks failure, with a full-period AUROC of 0.517 (0.472 to 0.560). Those results stand.

It does not show that the features beat persistence, because the run did not meet the second rule.

## The checks around the read

I committed the output-free [source](colab_disagreement_endpoints.ipynb) at `47c0d24` before the run. The commit is stamped `2026-12-03T16:31:57Z` and the run `2026-12-03T16:36:38Z`. The executed copy has the same source text as that source in all 20 cells, and its 8 code cells ran in order with no error.

Before the late read the notebook refits the filed primary and compares 17 numbers with the [test report](results_test-report_2026-09-09.json) of 9 September. All 17 matched on Colab's scikit-learn 1.6.1, and the seven input files matched their pinned hashes. The late read is a function that raises unless that gate has passed in the same session.

The reader notebook has SHA-256 `e09e75a09460d8f32418fd1ddb66ca857f4fd792b4c199639bdf4f9e61ae54fa`. The filed receipt has SHA-256 `0dbfb7a0f00c7b4b62d78b9e75be9f94b13184dba48e7ae4e9ebcb5a6e2c1708` and the JSON `6003f89a5dd1fafa41e601e526be2853ba455e86f0e9ededf79d0502dfb552a8`. Both original files matched the downloads byte for byte. The time in the notebook name dates the filing, not the run. The JSON agrees with every number the notebook printed.
