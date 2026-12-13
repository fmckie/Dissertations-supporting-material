# Test results for adaptive querying and majority-failure prediction

I found no demonstrated forecasting advantage from adaptive querying on the 93 test days. At full coverage, meaning a forecast on every day, it matched the share of correct forecasts from the first model and always predicting up. It used fewer queries in replay than the full council, but more than either of those baselines. The uncertainty intervals below do not establish superiority or non-inferiority.

I report the locked test block using settings selected on calibration. These are exploratory results. The formal Gate C FAIL stands, and these results do not authorise another final run. I chose the nearest-attainable reactive coverage rule **after viewing calibration**, as recorded in [METHODS-2.md](../METHODS-2.md). Adaptive threshold selection is unchanged.

I revised this generated report's prose for readability without changing its saved numerical results, figure or original provenance. The generation timestamp and code revision below describe the original evaluation, not this editorial revision. The accompanying JSON remains the numerical record.

## What the policies predict and when they query

I distinguish three questions. The **majority-failure predictor** estimates whether the five-model majority will predict the next-day S&P 500 direction incorrectly. The **adaptive decision-change predictor** estimates whether the final council decision will differ from the decision after the models queried so far. A change is not necessarily a correction, and predicted stability is not confidence that the forecast is correct.

**Retrospective correction/harm analysis** asks whether moving from the first model to the full council turns a wrong forecast into a correct one, or a correct forecast into a wrong one. That separate analysis is not an output of either predictor in this report. The decision-change tables below do not measure correction or harm, and I do not import the later diagnostic's results here.

I use the fixed query order Gemma 3 4B (`gemma3-4b`), Granite 3.3 8B (`granite33-8b`), Llama 3.2 3B (`llama32-3b`), Phi 3.5 Mini (`phi35-mini`) and Mistral Nemo 12B (`mistral-nemo-12b`). A policy is a rule for querying these models and issuing or withholding a forecast.

- **Fixed-k** queries the first k models and takes their majority vote. It withholds the forecast on a tie. Fixed-1 uses Gemma alone, Fixed-2 answers only when the first two models agree, and Fixed-5 uses all five models.
- **Always-up** predicts up without querying a model. It is the baseline for the test block's tendency to rise.
- **Adaptive-c** may stop querying early or withhold a forecast. Its thresholds use predicted decision stability. The suffix c is the requested calibration coverage, not a guarantee of test coverage. Adaptive-1 requests full coverage.
- **Reactive-c** queries all five models before deciding whether to withhold a forecast, based on the size of the vote margin. Its suffix also names requested calibration coverage. It cannot save member queries.

## Adaptive querying matched the baseline at full coverage

Adaptive-1, Fixed-1 and Always-up each achieved 58.1% accuracy on all 93 test days. Adaptive-1 used about 1.52 queries per day in replay, against 1 for Fixed-1 and 5 for Fixed-5. The other adaptive settings traded coverage against accuracy and query count, rather than showing a consistent improvement.

I define **accuracy** as correct forecasts divided by issued forecasts. **Coverage** is issued forecasts divided by scheduled days. **Mean queries** is charged member queries divided by scheduled days, including days with abstention or parsing failure. These are replay counts, not measured GPU time or compute savings. The table retains the saved full-precision fractions rather than rounded percentages. **Answered** gives the accuracy denominator, and **Sessions** gives the coverage and cost denominator.

A **frontier** flag of True means that no other policy in this table has at least as much accuracy and coverage at no greater query cost, with a strict improvement on at least one measure. This compares observed point estimates only. It is not a statistical guarantee that a policy is better. The figure shows the same results, with coverage represented by colour.

![Accuracy against mean replayed queries, with coverage shown by colour](final_20260909T161618Z.svg)

| Policy | Accuracy | Coverage | Mean queries | Answered | Sessions | Frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Fixed-1 | 0.5806451612903226 | 1.0 | 1.0 | 93 | 93 | False |
| Fixed-2 | 0.58 | 0.5376344086021505 | 2.0 | 50 | 93 | False |
| Fixed-3 | 0.5161290322580645 | 1.0 | 3.0 | 93 | 93 | False |
| Fixed-4 | 0.5538461538461539 | 0.6989247311827957 | 4.0 | 65 | 93 | False |
| Fixed-5 | 0.5591397849462365 | 1.0 | 5.0 | 93 | 93 | False |
| Always-up | 0.5806451612903226 | 1.0 | 0.0 | 93 | 93 | True |
| Adaptive-1 | 0.5806451612903226 | 1.0 | 1.5161290322580645 | 93 | 93 | False |
| Adaptive-0.75 | 0.5844155844155844 | 0.8279569892473119 | 1.064516129032258 | 77 | 93 | True |
| Adaptive-0.5 | 0.5555555555555556 | 0.5806451612903226 | 3.6666666666666665 | 54 | 93 | False |
| Adaptive-0.25 | 0.6111111111111112 | 0.1935483870967742 | 1.7526881720430108 | 18 | 93 | True |
| Reactive-1 | 0.5591397849462365 | 1.0 | 5.0 | 93 | 93 | False |
| Reactive-0.75 | 0.5714285714285714 | 0.6021505376344086 | 5.0 | 56 | 93 | False |
| Reactive-0.5 | 0.5714285714285714 | 0.6021505376344086 | 5.0 | 56 | 93 | False |
| Reactive-0.25 | 0.5555555555555556 | 0.3870967741935484 | 5.0 | 36 | 93 | False |

## Reactive policies could not reach every requested calibration coverage

The requested 0.75 and 0.5 coverage settings chose the same vote-margin threshold. Both answered on 50 of the 91 scheduled calibration days, so their test policies are identical. These are calibration choices, not the test results above.

I chose the attainable answer count nearest the requested count. Ties favoured more answers, then the smaller threshold. The threshold is the minimum absolute difference between up and down votes. **Count gap** is actual answers minus requested answers. The denominator for coverage is 91 scheduled days, including the day without a complete council.

| Requested coverage | Vote-margin threshold | Requested answers | Answered | Coverage | Count gap |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 1.0 | 91 | 90 | 0.989010989010989 | -1 |
| 0.75 | 3.0 | 69 | 50 | 0.5494505494505495 | -19 |
| 0.5 | 3.0 | 46 | 50 | 0.5494505494505495 | 4 |
| 0.25 | 5.0 | 23 | 33 | 0.3626373626373626 | 10 |

## Adaptive thresholds reached the rounded calibration answer counts

I selected thresholds that answered on 91, 69, 46 and 23 of the 91 scheduled calibration days. These counts implement the four requested coverage levels after rounding upwards. They do not guarantee the same coverage on test.

The **stop threshold** determines when predicted decision stability is high enough to stop querying. The **answer threshold** determines whether to issue the current forecast at that stop or abstain. Both use stability, defined as one minus the predicted probability of a decision change, not the probability of a correct market forecast. At the full council, stability is one because no further council decision remains to be predicted.

Among threshold pairs with the required answer count, I selected the highest calibration accuracy, breaking ties with fewer mean queries. The table's accuracy denominator is Answered. Coverage and mean queries use all 91 scheduled calibration days.

| Requested coverage | Stop threshold | Answer threshold | Answered | Coverage | Accuracy | Mean queries |
| --- | --- | --- | --- | --- | --- | --- |
| 1.0 | 0.6273491236767597 | 0.0 | 91 | 1.0 | 0.5164835164835165 | 1.4725274725274726 |
| 0.75 | 0.1569428055677261 | 0.718795922257964 | 69 | 0.7582417582417582 | 0.5072463768115942 | 1.065934065934066 |
| 0.5 | 0.9996591577642092 | 1.0 | 46 | 0.5054945054945055 | 0.5 | 3.4945054945054945 |
| 0.25 | 0.7952655035436959 | 0.9999984748434901 | 23 | 0.25274725274725274 | 0.4782608695652174 | 1.8461538461538463 |

I fitted the four logistic decision-change models on training data and selected their regularisation settings on calibration. The parameter C is the inverse regularisation strength, so a smaller C imposes stronger regularisation. In query-stage order, the selected C values were `[10, 0.01, 10, 0.1]`.

## More queries changed decisions, but changes are not necessarily corrections

Fixed-2 differed from Fixed-1 only by abstaining on 43 days. It never reversed the direction on the 50 days both answered. Fixed-5 changed the first model's direction on about 15.1% of the 93 test days. Neither finding says whether a change helped or harmed accuracy.

I retain the original diagnostic name **F(k)** for comparison with the JSON. **Change rate** includes both direction reversals and moves from an answer to abstention, divided by the days the first model answered. **Direction-flip rate** counts only up/down reversals, divided by **Jointly answered**, the days both policies answered. **Baseline answered** is the first model's answer count. **Moves to abstention** counts answers withheld by the larger prefix.

| k | Change rate | Direction-flip rate | Jointly answered | Baseline answered | Moves to abstention |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0 | 0.0 | 93 | 93 | 0 |
| 2 | 0.46236559139784944 | 0.0 | 50 | 93 | 43 |
| 3 | 0.43010752688172044 | 0.43010752688172044 | 93 | 93 | 0 |
| 4 | 0.43010752688172044 | 0.18461538461538463 | 65 | 93 | 28 |
| 5 | 0.15053763440860216 | 0.15053763440860216 | 93 | 93 | 0 |

## Test token costs are unavailable

I cannot report measured test token totals or GPU cost from this report. No reconstructed token-count file was supplied, and I have not substituted a heuristic estimate. The provenance records calibration per-query costs as a proxy, not as measured test totals. The saved test token-cost field is null.

The accounting method reconstructs input tokens with pinned tokenizers and includes recorded retries. The generation log retains only the final attempt's output. Where `overwritten_attempts` is positive, output and total token counts are lower bounds because earlier outputs were overwritten. Even when available, these quantities are replay accounting rather than measured GPU cost.

## The accuracy intervals do not establish an adaptive advantage

Every reported accuracy-difference interval includes zero. The point estimates therefore do not establish that adaptive querying is more accurate than a fixed policy. They do not establish equivalence or non-inferiority either.

I subtract fixed-policy accuracy from adaptive accuracy. A positive difference favours adaptive querying. Differences use fractions, so 0.01 represents one percentage point. The 95% intervals use the moving-block percentile bootstrap in `referee.py`, with blocks of 10 scheduled days, 2000 resamples and seed 42. Calendar blocks retain abstentions. These intervals do not account for optimism from selecting settings on calibration.

Only Adaptive-1 against Fixed-1 and Fixed-5 has equal observed test coverage. Equal coverage does not generally guarantee identical answered dates. Where coverage differs, I cannot make the protocol's matched-coverage claim. The next two tables answer different questions and must not be treated as interchangeable.

| Adaptive policy | Fixed policy | Adaptive coverage | Fixed coverage | Coverage comparison |
| --- | --- | --- | --- | --- |
| Adaptive-1 | Fixed-1 | 1.0 | 1.0 | equal observed coverage |
| Adaptive-1 | Fixed-2 | 1.0 | 0.5376344086021505 | unavailable: unequal coverage |
| Adaptive-1 | Fixed-5 | 1.0 | 1.0 | equal observed coverage |
| Adaptive-0.75 | Fixed-1 | 0.8279569892473119 | 1.0 | unavailable: unequal coverage |
| Adaptive-0.75 | Fixed-2 | 0.8279569892473119 | 0.5376344086021505 | unavailable: unequal coverage |
| Adaptive-0.75 | Fixed-5 | 0.8279569892473119 | 1.0 | unavailable: unequal coverage |
| Adaptive-0.5 | Fixed-1 | 0.5806451612903226 | 1.0 | unavailable: unequal coverage |
| Adaptive-0.5 | Fixed-2 | 0.5806451612903226 | 0.5376344086021505 | unavailable: unequal coverage |
| Adaptive-0.5 | Fixed-5 | 0.5806451612903226 | 1.0 | unavailable: unequal coverage |
| Adaptive-0.25 | Fixed-1 | 0.1935483870967742 | 1.0 | unavailable: unequal coverage |
| Adaptive-0.25 | Fixed-2 | 0.1935483870967742 | 0.5376344086021505 | unavailable: unequal coverage |
| Adaptive-0.25 | Fixed-5 | 0.1935483870967742 | 1.0 | unavailable: unequal coverage |

### Accuracy differences on days both policies answered

Adaptive-1 and Fixed-1 had no accuracy difference on their 93 shared answer days. Its difference against Fixed-5 was about 2.15 percentage points, but the interval crossed zero. The zero differences against Fixed-2 apply only to jointly answered days, not to every scheduled day.

**Shared answer days** is the denominator for each paired point estimate. **Valid draws** counts bootstrap resamples with a defined comparison. **Skipped draws** counts those without one. Adaptive-0.25 versus Fixed-2 shares only 5 answer days, with 18 of the 2000 resamples skipped. A zero-width interval on the observed shared days is not a general guarantee of equal policy performance.

| Adaptive policy | Fixed policy | Accuracy difference | 95% interval | Shared answer days | Valid draws | Skipped draws |
| --- | --- | --- | --- | --- | --- | --- |
| Adaptive-1 | Fixed-1 | 0.0 | [-0.043010752688172046, 0.043010752688172046] | 93 | 2000 | 0 |
| Adaptive-1 | Fixed-2 | 0.0 | [0.0, 0.0] | 50 | 2000 | 0 |
| Adaptive-1 | Fixed-5 | 0.021505376344086023 | [-0.043010752688172046, 0.07526881720430108] | 93 | 2000 | 0 |
| Adaptive-0.75 | Fixed-1 | -0.03896103896103896 | [-0.07502373417721518, 0.0] | 77 | 2000 | 0 |
| Adaptive-0.75 | Fixed-2 | 0.0 | [0.0, 0.0] | 50 | 2000 | 0 |
| Adaptive-0.75 | Fixed-5 | 0.025974025974025976 | [-0.037037037037037035, 0.09722222222222222] | 77 | 2000 | 0 |
| Adaptive-0.5 | Fixed-1 | -0.037037037037037035 | [-0.11320754716981132, 0.09615384615384616] | 54 | 2000 | 0 |
| Adaptive-0.5 | Fixed-2 | 0.0 | [0.0, 0.0] | 11 | 2000 | 0 |
| Adaptive-0.5 | Fixed-5 | 0.0 | [0.0, 0.0] | 54 | 2000 | 0 |
| Adaptive-0.25 | Fixed-1 | 0.05555555555555555 | [-0.11764705882352941, 0.2727272727272727] | 18 | 2000 | 0 |
| Adaptive-0.25 | Fixed-2 | 0.0 | [0.0, 0.0] | 5 | 1982 | 18 |
| Adaptive-0.25 | Fixed-5 | 0.0 | [0.0, 0.0] | 18 | 2000 | 0 |

### Accuracy differences on each policy's own answer days

These comparisons also leave the direction of the accuracy difference uncertain. Here I compare each policy's accuracy on its own issued forecasts, rather than restricting both to shared answer days. Each accuracy denominator is that policy's Answered count in the main test table. The calendar resamples remain paired, but the forecast subsets can differ.

The saved JSON calls these `selective_accuracy_difference` and `selective_accuracy_ci`. Selective accuracy means accuracy conditional on issuing a forecast. Valid and skipped draws have the same meaning as above, now requiring both policies' separate accuracies to be defined.

| Adaptive policy | Fixed policy | Own-answer accuracy difference | 95% interval | Valid draws | Skipped draws |
| --- | --- | --- | --- | --- | --- |
| Adaptive-1 | Fixed-1 | 0.0 | [-0.043010752688172005, 0.043010752688172116] | 2000 | 0 |
| Adaptive-1 | Fixed-2 | 0.00064516129032266 | [-0.06840539922214595, 0.08537832484436898] | 2000 | 0 |
| Adaptive-1 | Fixed-5 | 0.021505376344086113 | [-0.043010752688172005, 0.07526881720430112] | 2000 | 0 |
| Adaptive-0.75 | Fixed-1 | 0.003770423125261768 | [-0.026891185824625147, 0.04141867886562284] | 2000 | 0 |
| Adaptive-0.75 | Fixed-2 | 0.004415584415584428 | [-0.0474511100587447, 0.07693181818181809] | 2000 | 0 |
| Adaptive-0.75 | Fixed-5 | 0.02527579946934788 | [-0.04117999050549914, 0.08871774193548386] | 2000 | 0 |
| Adaptive-0.5 | Fixed-1 | -0.02508960573476704 | [-0.1304553227255601, 0.147116444820803] | 2000 | 0 |
| Adaptive-0.5 | Fixed-2 | -0.02444444444444438 | [-0.148561507936508, 0.16186051504204832] | 2000 | 0 |
| Adaptive-0.5 | Fixed-5 | -0.0035842293906809264 | [-0.0699143535883971, 0.09994729074425467] | 2000 | 0 |
| Adaptive-0.25 | Fixed-1 | 0.03046594982078854 | [-0.1822316972783866, 0.22684442043525205] | 2000 | 0 |
| Adaptive-0.25 | Fixed-2 | 0.0311111111111112 | [-0.17793354743083, 0.22807142857142826] | 2000 | 0 |
| Adaptive-0.25 | Fixed-5 | 0.051971326164874654 | [-0.15534907277544024, 0.21936049801924162] | 2000 | 0 |

## The majority-failure predictor ranked errors near chance on test

The failure predictor ranked errors near chance. Its **AUROC**, a measure of ranking performance, was about 0.499, with a 95% interval from 0.382 to 0.590. Its difference from the persistence baseline also had an interval crossing zero. This is a near-chance point estimate, not proof that the predictor's population performance is exactly chance.

AUROC measures how well a score ranks a failure above a non-failure across possible thresholds. An AUROC of 0.5 corresponds to chance ranking and 1.0 to perfect ranking. This is not forecasting accuracy. The target `majority_wrong` is whether the complete five-model majority predicts the market direction incorrectly. It is separate from the adaptive controller's decision-change target.

I fitted logistic regression on training data using eight market-derived **tier-0 features**, which require no model query. I selected C on calibration. The comparator **B4 persistence** uses the previous scheduled session's majority-failure outcome as its score. This calculates the sealed primary endpoint on the locked test block, but the formal Gate C FAIL still stands. The calculation does not turn the run into an approved confirmatory evaluation.

I display the original wide result row vertically without changing its values. The saved field name appears beside each measure to make comparison with the JSON direct.

| Measure | Saved value |
| --- | --- |
| Evaluation split (`split`) | test |
| Inverse regularisation strength (`C`) | 10.0 |
| Failure-predictor AUROC (`auroc`) | 0.49859287054409007 |
| AUROC 95% interval (`auroc_ci`) | [0.3817616959064328, 0.5901103209004152] |
| Valid AUROC draws (`auroc_valid_draws`) | 2000 |
| Skipped AUROC draws (`auroc_skipped_draws`) | 0 |
| Predictor AUROC on paired days (`paired_model_auroc`) | 0.49859287054409007 |
| Persistence AUROC (`b4_auroc`) | 0.46693245778611625 |
| Predictor minus persistence AUROC (`paired_difference`) | 0.03166041275797382 |
| Paired difference 95% interval (`paired_difference_ci`) | [-0.06505383290267007, 0.12463391528572357] |
| Valid paired draws (`paired_valid_draws`) | 2000 |
| Skipped paired draws (`paired_skipped_draws`) | 0 |
| Paired days (`paired_days`) | 93 |
| Days without persistence score (`b4_unavailable_days`) | 0 |

I use complete councils for this failure target. Two training days and one calibration day were dropped; all 93 test days were complete. The table makes these denominators separate from the all-scheduled-day denominators used for policy coverage and cost.

| Split | Scheduled days | Complete councils | Dropped days |
| --- | --- | --- | --- |
| train | 274 | 272 | 2 |
| calib | 91 | 90 | 1 |
| test | 93 | 93 | 0 |

The persistence score uses the previous scheduled session, including across split boundaries. I do not carry an older score forward over a dropped day. AUROC resamples use chronological complete days. The paired comparison uses days when both scores are available. Its bootstrap also uses block length 10, 2000 resamples and seed 42.

The recorded **Gate D** outcome is `ESCALATE_TO_TIER_1` because tier-0 AUROC is below 0.60. Tier 1 would add model-derived information. No tier-1 escalation was run here. The saved `unavailable` field is `None`, meaning the endpoint calculation was available, not that the gate or escalation was completed.

## Removing one member changed accuracy and coverage

The five removals below change the fixed-policy results, but they do not establish that an adaptive controller would improve with a smaller council. I replayed fixed prefixes in the retained sealed order and did not refit any adaptive model. Each heading names the removed member, not the first retained member.

All tables use the 93 test days. Accuracy uses the Answered count; coverage and mean queries use Sessions. Each subset's frontier compares only its own fixed prefixes and excludes Always-up. A True flag here is therefore not membership of the main report's frontier. The F(k) tables use that subset's first retained member as their baseline, with the change and flip denominators defined above.

### Without Gemma

I query Granite, Llama, Phi and Mistral Nemo in that order.

| Policy | Accuracy | Coverage | Mean queries | Answered | Sessions | Frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Fixed-1 | 0.5053763440860215 | 1.0 | 1.0 | 93 | 93 | True |
| Fixed-2 | 0.48717948717948717 | 0.8387096774193549 | 2.0 | 78 | 93 | False |
| Fixed-3 | 0.5161290322580645 | 1.0 | 3.0 | 93 | 93 | True |
| Fixed-4 | 0.5522388059701493 | 0.7204301075268817 | 4.0 | 67 | 93 | True |

| k | Change rate | Direction-flip rate | Jointly answered | Baseline answered | Moves to abstention |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0 | 0.0 | 93 | 93 | 0 |
| 2 | 0.16129032258064516 | 0.0 | 78 | 93 | 15 |
| 3 | 0.03225806451612903 | 0.03225806451612903 | 93 | 93 | 0 |
| 4 | 0.3118279569892473 | 0.04477611940298507 | 67 | 93 | 26 |

Token counts are unavailable because no reconstructed token-count file was supplied. I have not substituted estimates.

### Without Granite

I query Gemma, Llama, Phi and Mistral Nemo in that order.

| Policy | Accuracy | Coverage | Mean queries | Answered | Sessions | Frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Fixed-1 | 0.5806451612903226 | 1.0 | 1.0 | 93 | 93 | True |
| Fixed-2 | 0.5609756097560976 | 0.44086021505376344 | 2.0 | 41 | 93 | False |
| Fixed-3 | 0.5591397849462365 | 1.0 | 3.0 | 93 | 93 | False |
| Fixed-4 | 0.573170731707317 | 0.8817204301075269 | 4.0 | 82 | 93 | False |

| k | Change rate | Direction-flip rate | Jointly answered | Baseline answered | Moves to abstention |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0 | 0.0 | 93 | 93 | 0 |
| 2 | 0.5591397849462365 | 0.0 | 41 | 93 | 52 |
| 3 | 0.12903225806451613 | 0.12903225806451613 | 93 | 93 | 0 |
| 4 | 0.15053763440860216 | 0.036585365853658534 | 82 | 93 | 11 |

Token counts are unavailable because no reconstructed token-count file was supplied. I have not substituted estimates.

### Without Llama

I query Gemma, Granite, Phi and Mistral Nemo in that order.

| Policy | Accuracy | Coverage | Mean queries | Answered | Sessions | Frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Fixed-1 | 0.5806451612903226 | 1.0 | 1.0 | 93 | 93 | True |
| Fixed-2 | 0.58 | 0.5376344086021505 | 2.0 | 50 | 93 | False |
| Fixed-3 | 0.5591397849462365 | 1.0 | 3.0 | 93 | 93 | False |
| Fixed-4 | 0.573170731707317 | 0.8817204301075269 | 4.0 | 82 | 93 | False |

| k | Change rate | Direction-flip rate | Jointly answered | Baseline answered | Moves to abstention |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0 | 0.0 | 93 | 93 | 0 |
| 2 | 0.46236559139784944 | 0.0 | 50 | 93 | 43 |
| 3 | 0.12903225806451613 | 0.12903225806451613 | 93 | 93 | 0 |
| 4 | 0.15053763440860216 | 0.036585365853658534 | 82 | 93 | 11 |

Token counts are unavailable because no reconstructed token-count file was supplied. I have not substituted estimates.

### Without Phi

I query Gemma, Granite, Llama and Mistral Nemo in that order.

| Policy | Accuracy | Coverage | Mean queries | Answered | Sessions | Frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Fixed-1 | 0.5806451612903226 | 1.0 | 1.0 | 93 | 93 | True |
| Fixed-2 | 0.58 | 0.5376344086021505 | 2.0 | 50 | 93 | False |
| Fixed-3 | 0.5161290322580645 | 1.0 | 3.0 | 93 | 93 | False |
| Fixed-4 | 0.5689655172413793 | 0.6236559139784946 | 4.0 | 58 | 93 | False |

| k | Change rate | Direction-flip rate | Jointly answered | Baseline answered | Moves to abstention |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0 | 0.0 | 93 | 93 | 0 |
| 2 | 0.46236559139784944 | 0.0 | 50 | 93 | 43 |
| 3 | 0.43010752688172044 | 0.43010752688172044 | 93 | 93 | 0 |
| 4 | 0.43010752688172044 | 0.08620689655172414 | 58 | 93 | 35 |

Token counts are unavailable because no reconstructed token-count file was supplied. I have not substituted estimates.

### Without Mistral Nemo

I query Gemma, Granite, Llama and Phi in that order.

| Policy | Accuracy | Coverage | Mean queries | Answered | Sessions | Frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Fixed-1 | 0.5806451612903226 | 1.0 | 1.0 | 93 | 93 | True |
| Fixed-2 | 0.58 | 0.5376344086021505 | 2.0 | 50 | 93 | False |
| Fixed-3 | 0.5161290322580645 | 1.0 | 3.0 | 93 | 93 | False |
| Fixed-4 | 0.5538461538461539 | 0.6989247311827957 | 4.0 | 65 | 93 | False |

| k | Change rate | Direction-flip rate | Jointly answered | Baseline answered | Moves to abstention |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0 | 0.0 | 93 | 93 | 0 |
| 2 | 0.46236559139784944 | 0.0 | 50 | 93 | 43 |
| 3 | 0.43010752688172044 | 0.43010752688172044 | 93 | 93 | 0 |
| 4 | 0.43010752688172044 | 0.18461538461538463 | 65 | 93 | 28 |

Token counts are unavailable because no reconstructed token-count file was supplied. I have not substituted estimates.

## Three-member subsets did not establish an adaptive improvement

The ten subsets below show how fixed-prefix results depend on council membership. They are descriptive checks on the same 93 test days, not independent experiments or adaptive refits. I retain the sealed relative order. Each heading names the three included members.

Accuracy, coverage, query cost and F(k) retain the denominators defined above. Each subset's frontier compares only its own prefixes and excludes Always-up. These flags cannot be compared directly with the main frontier, which includes that baseline.

### Gemma, Granite and Llama

I query Gemma, Granite and Llama in that order.

| Policy | Accuracy | Coverage | Mean queries | Answered | Sessions | Frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Fixed-1 | 0.5806451612903226 | 1.0 | 1.0 | 93 | 93 | True |
| Fixed-2 | 0.58 | 0.5376344086021505 | 2.0 | 50 | 93 | False |
| Fixed-3 | 0.5161290322580645 | 1.0 | 3.0 | 93 | 93 | False |

| k | Change rate | Direction-flip rate | Jointly answered | Baseline answered | Moves to abstention |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0 | 0.0 | 93 | 93 | 0 |
| 2 | 0.46236559139784944 | 0.0 | 50 | 93 | 43 |
| 3 | 0.43010752688172044 | 0.43010752688172044 | 93 | 93 | 0 |

Token counts are unavailable because no reconstructed token-count file was supplied. I have not substituted estimates.

### Gemma, Granite and Phi

I query Gemma, Granite and Phi in that order.

| Policy | Accuracy | Coverage | Mean queries | Answered | Sessions | Frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Fixed-1 | 0.5806451612903226 | 1.0 | 1.0 | 93 | 93 | True |
| Fixed-2 | 0.58 | 0.5376344086021505 | 2.0 | 50 | 93 | False |
| Fixed-3 | 0.5591397849462365 | 1.0 | 3.0 | 93 | 93 | False |

| k | Change rate | Direction-flip rate | Jointly answered | Baseline answered | Moves to abstention |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0 | 0.0 | 93 | 93 | 0 |
| 2 | 0.46236559139784944 | 0.0 | 50 | 93 | 43 |
| 3 | 0.12903225806451613 | 0.12903225806451613 | 93 | 93 | 0 |

Token counts are unavailable because no reconstructed token-count file was supplied. I have not substituted estimates.

### Gemma, Granite and Mistral Nemo

I query Gemma, Granite and Mistral Nemo in that order.

| Policy | Accuracy | Coverage | Mean queries | Answered | Sessions | Frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Fixed-1 | 0.5806451612903226 | 1.0 | 1.0 | 93 | 93 | True |
| Fixed-2 | 0.58 | 0.5376344086021505 | 2.0 | 50 | 93 | False |
| Fixed-3 | 0.5698924731182796 | 1.0 | 3.0 | 93 | 93 | False |

| k | Change rate | Direction-flip rate | Jointly answered | Baseline answered | Moves to abstention |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0 | 0.0 | 93 | 93 | 0 |
| 2 | 0.46236559139784944 | 0.0 | 50 | 93 | 43 |
| 3 | 0.053763440860215055 | 0.053763440860215055 | 93 | 93 | 0 |

Token counts are unavailable because no reconstructed token-count file was supplied. I have not substituted estimates.

### Gemma, Llama and Phi

I query Gemma, Llama and Phi in that order.

| Policy | Accuracy | Coverage | Mean queries | Answered | Sessions | Frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Fixed-1 | 0.5806451612903226 | 1.0 | 1.0 | 93 | 93 | True |
| Fixed-2 | 0.5609756097560976 | 0.44086021505376344 | 2.0 | 41 | 93 | False |
| Fixed-3 | 0.5591397849462365 | 1.0 | 3.0 | 93 | 93 | False |

| k | Change rate | Direction-flip rate | Jointly answered | Baseline answered | Moves to abstention |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0 | 0.0 | 93 | 93 | 0 |
| 2 | 0.5591397849462365 | 0.0 | 41 | 93 | 52 |
| 3 | 0.12903225806451613 | 0.12903225806451613 | 93 | 93 | 0 |

Token counts are unavailable because no reconstructed token-count file was supplied. I have not substituted estimates.

### Gemma, Llama and Mistral Nemo

I query Gemma, Llama and Mistral Nemo in that order.

| Policy | Accuracy | Coverage | Mean queries | Answered | Sessions | Frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Fixed-1 | 0.5806451612903226 | 1.0 | 1.0 | 93 | 93 | True |
| Fixed-2 | 0.5609756097560976 | 0.44086021505376344 | 2.0 | 41 | 93 | False |
| Fixed-3 | 0.5698924731182796 | 1.0 | 3.0 | 93 | 93 | False |

| k | Change rate | Direction-flip rate | Jointly answered | Baseline answered | Moves to abstention |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0 | 0.0 | 93 | 93 | 0 |
| 2 | 0.5591397849462365 | 0.0 | 41 | 93 | 52 |
| 3 | 0.053763440860215055 | 0.053763440860215055 | 93 | 93 | 0 |

Token counts are unavailable because no reconstructed token-count file was supplied. I have not substituted estimates.

### Gemma, Phi and Mistral Nemo

I query Gemma, Phi and Mistral Nemo in that order.

| Policy | Accuracy | Coverage | Mean queries | Answered | Sessions | Frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Fixed-1 | 0.5806451612903226 | 1.0 | 1.0 | 93 | 93 | True |
| Fixed-2 | 0.5802469135802469 | 0.8709677419354839 | 2.0 | 81 | 93 | False |
| Fixed-3 | 0.5698924731182796 | 1.0 | 3.0 | 93 | 93 | False |

| k | Change rate | Direction-flip rate | Jointly answered | Baseline answered | Moves to abstention |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0 | 0.0 | 93 | 93 | 0 |
| 2 | 0.12903225806451613 | 0.0 | 81 | 93 | 12 |
| 3 | 0.03225806451612903 | 0.03225806451612903 | 93 | 93 | 0 |

Token counts are unavailable because no reconstructed token-count file was supplied. I have not substituted estimates.

### Granite, Llama and Phi

I query Granite, Llama and Phi in that order.

| Policy | Accuracy | Coverage | Mean queries | Answered | Sessions | Frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Fixed-1 | 0.5053763440860215 | 1.0 | 1.0 | 93 | 93 | True |
| Fixed-2 | 0.48717948717948717 | 0.8387096774193549 | 2.0 | 78 | 93 | False |
| Fixed-3 | 0.5161290322580645 | 1.0 | 3.0 | 93 | 93 | True |

| k | Change rate | Direction-flip rate | Jointly answered | Baseline answered | Moves to abstention |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0 | 0.0 | 93 | 93 | 0 |
| 2 | 0.16129032258064516 | 0.0 | 78 | 93 | 15 |
| 3 | 0.03225806451612903 | 0.03225806451612903 | 93 | 93 | 0 |

Token counts are unavailable because no reconstructed token-count file was supplied. I have not substituted estimates.

### Granite, Llama and Mistral Nemo

I query Granite, Llama and Mistral Nemo in that order.

| Policy | Accuracy | Coverage | Mean queries | Answered | Sessions | Frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Fixed-1 | 0.5053763440860215 | 1.0 | 1.0 | 93 | 93 | True |
| Fixed-2 | 0.48717948717948717 | 0.8387096774193549 | 2.0 | 78 | 93 | False |
| Fixed-3 | 0.5161290322580645 | 1.0 | 3.0 | 93 | 93 | True |

| k | Change rate | Direction-flip rate | Jointly answered | Baseline answered | Moves to abstention |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0 | 0.0 | 93 | 93 | 0 |
| 2 | 0.16129032258064516 | 0.0 | 78 | 93 | 15 |
| 3 | 0.03225806451612903 | 0.03225806451612903 | 93 | 93 | 0 |

Token counts are unavailable because no reconstructed token-count file was supplied. I have not substituted estimates.

### Granite, Phi and Mistral Nemo

I query Granite, Phi and Mistral Nemo in that order.

| Policy | Accuracy | Coverage | Mean queries | Answered | Sessions | Frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Fixed-1 | 0.5053763440860215 | 1.0 | 1.0 | 93 | 93 | True |
| Fixed-2 | 0.5483870967741935 | 0.6666666666666666 | 2.0 | 62 | 93 | True |
| Fixed-3 | 0.5591397849462365 | 1.0 | 3.0 | 93 | 93 | True |

| k | Change rate | Direction-flip rate | Jointly answered | Baseline answered | Moves to abstention |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0 | 0.0 | 93 | 93 | 0 |
| 2 | 0.3333333333333333 | 0.0 | 62 | 93 | 31 |
| 3 | 0.3118279569892473 | 0.3118279569892473 | 93 | 93 | 0 |

Token counts are unavailable because no reconstructed token-count file was supplied. I have not substituted estimates.

### Llama, Phi and Mistral Nemo

I query Llama, Phi and Mistral Nemo in that order.

| Policy | Accuracy | Coverage | Mean queries | Answered | Sessions | Frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Fixed-1 | 0.4731182795698925 | 1.0 | 1.0 | 93 | 93 | True |
| Fixed-2 | 0.5283018867924528 | 0.5698924731182796 | 2.0 | 53 | 93 | True |
| Fixed-3 | 0.5591397849462365 | 1.0 | 3.0 | 93 | 93 | True |

| k | Change rate | Direction-flip rate | Jointly answered | Baseline answered | Moves to abstention |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.0 | 0.0 | 93 | 93 | 0 |
| 2 | 0.43010752688172044 | 0.0 | 53 | 93 | 40 |
| 3 | 0.40860215053763443 | 0.40860215053763443 | 93 | 93 | 0 |

Token counts are unavailable because no reconstructed token-count file was supplied. I have not substituted estimates.

## Original evaluation provenance

I retain the original provenance block verbatim. It records the generation timestamp, code revision, evaluator arguments and date-filtered source reads. The recorded test read has already exposed the test results. These entries describe the original run, not a fresh evaluation during this prose revision. No run authorisation follows from this report.

```json
{
  "generated_at": "20260909T161618Z",
  "git_commit": "700801ee21b9ba5d055600ea9122f7bcd268063b",
  "evaluator_arguments": [
    "--log",
    "Knowing When It Is Wrong/mvp/council_full_results/20260907T202302Z/council_log.parquet",
    "--features",
    "Knowing When It Is Wrong/mvp/features.parquet",
    "--labels",
    "Knowing When It Is Wrong/mvp/daily_panel.parquet",
    "--final"
  ],
  "filtered_reads": [
    {
      "source": "Knowing When It Is Wrong/mvp/council_full_results/20260907T202302Z/council_log.parquet",
      "rows": 1370,
      "test": false,
      "filters": "[('date', '>=', Timestamp('2024-10-02 00:00:00')), ('date', '<=', Timestamp('2025-11-04 00:00:00'))]"
    },
    {
      "source": "Knowing When It Is Wrong/mvp/features.parquet",
      "rows": 274,
      "test": false,
      "filters": "[('date', '>=', Timestamp('2024-10-02 00:00:00')), ('date', '<=', Timestamp('2025-11-04 00:00:00'))]"
    },
    {
      "source": "Knowing When It Is Wrong/mvp/daily_panel.parquet",
      "rows": 274,
      "test": false,
      "filters": "[('date', '>=', Timestamp('2024-10-02 00:00:00')), ('date', '<=', Timestamp('2025-11-04 00:00:00'))]"
    },
    {
      "source": "Knowing When It Is Wrong/mvp/council_full_results/20260907T202302Z/council_log.parquet",
      "rows": 455,
      "test": false,
      "filters": "[('date', '>=', Timestamp('2025-11-05 00:00:00')), ('date', '<=', Timestamp('2026-03-18 00:00:00'))]"
    },
    {
      "source": "Knowing When It Is Wrong/mvp/features.parquet",
      "rows": 91,
      "test": false,
      "filters": "[('date', '>=', Timestamp('2025-11-05 00:00:00')), ('date', '<=', Timestamp('2026-03-18 00:00:00'))]"
    },
    {
      "source": "Knowing When It Is Wrong/mvp/daily_panel.parquet",
      "rows": 91,
      "test": false,
      "filters": "[('date', '>=', Timestamp('2025-11-05 00:00:00')), ('date', '<=', Timestamp('2026-03-18 00:00:00'))]"
    },
    {
      "source": "Knowing When It Is Wrong/mvp/council_full_results/20260907T202302Z/council_log.parquet",
      "rows": 465,
      "test": true,
      "filters": "[('date', '>=', Timestamp('2026-03-19 00:00:00')), ('date', '<=', Timestamp('2026-07-31 00:00:00'))]"
    },
    {
      "source": "Knowing When It Is Wrong/mvp/features.parquet",
      "rows": 93,
      "test": true,
      "filters": "[('date', '>=', Timestamp('2026-03-19 00:00:00')), ('date', '<=', Timestamp('2026-07-31 00:00:00'))]"
    },
    {
      "source": "Knowing When It Is Wrong/mvp/daily_panel.parquet",
      "rows": 93,
      "test": true,
      "filters": "[('date', '>=', Timestamp('2026-03-19 00:00:00')), ('date', '<=', Timestamp('2026-07-31 00:00:00'))]"
    }
  ],
  "test_read_stamp": "/Users/wmckie/Desktop/Masters/QMUL MSc AI - notes/Final Project /Knowing When It Is Wrong/mvp/exploratory/test_read_at.json",
  "token_cost_limit": "Test-block token costs were not reconstructed; calibration per-query costs stand in as a proxy, not measured test totals."
}
```

The accompanying [saved JSON](results_test-report_2026-09-09.json) contains the full-precision results, paired bootstrap comparisons and provenance. I have not changed that file or the original figure.

## What these results do not establish

I cannot claim a forecasting advantage, matched-coverage superiority or a demonstrated benefit from querying more models. Calibration was reused to select C, choose thresholds and report results. The intervals do not account for that selection, and the reactive nearest-coverage rule was chosen after viewing calibration. Test results have now been examined, so later development cannot treat this block as fresh held-out evidence.

The jointly answered comparisons use shared answer days, not a matched-coverage guarantee. The own-answer comparisons instead use each policy's issued forecasts. I keep both because they answer different questions, not because either removes the selection and coverage limitations.

Intervals for correction/harm benefit, adaptive refits for council subsets and shared confirmatory/exploratory final-read integration remain outside this update. No tier-1 escalation was run. The formal Gate C FAIL remains, and this report neither approves an amendment nor authorises another final evaluation.
