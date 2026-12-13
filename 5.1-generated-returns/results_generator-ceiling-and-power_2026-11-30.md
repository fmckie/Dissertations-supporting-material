# Failure ceiling and power, results, 30 November 2026

*Filed 30 November 2026 under row E-27 in the [project tracker](../PROJECT-TRACKER.md). Post hoc and exploratory. I take every number below from the printed outputs of the [executed notebook](notebook_generator-ceiling-and-power_2026-11-30.ipynb) and none from the scratch local run that came before it. The ceilings come from the Study 1S generator equations alone, and the notebook reads no stored vote, label or outcome. The observed scores it sets beside them are typed in from filed notes, not recomputed. Counts of paths are my own, and I say "by my count" where I use them. I computed every ceiling after the Study 1, Study 1S and Study 2 reads, so nothing here tests a hypothesis afresh or changes a registered result. Study 1S keeps zero primary passes out of nine. I assume neither further approval nor notification.*

## What I found

A ceiling is the best AUROC that any predictor of a wrong majority could reach on a setting in the long run. It needs a rule for how the ensemble votes, so the notebook uses two. The copy ensemble votes yesterday's sign, and the optimal ensemble votes the more likely direction under the true process. The notebook prints them as the copy council and the optimal council.

No ceiling among the ten Study 1S cells reaches the registered bar of 0.60. The run printed 0.595 as the highest for the copy ensemble and 0.583 as the highest for the optimal ensemble. The 0.595 is cell 8, where the ceiling is shown a regime that no predictor saw, so it is an upper bound.

On the strongest registered momentum setting the market-input score reached most of its ceiling. At phi = +0.30 the copy ceiling is 0.584. The filed tier 0 score pooled over the five paths is 0.568, which the notebook puts at 0.815 of the gap between chance and that ceiling. The mean of the five single-path scores is 0.583, at 0.985 of the gap. Single paths are too noisy to read this way. Their shares run from -0.217 to 3.089.

A 93-date test block could rarely have shown a real signal. For a score sitting exactly on the phi = +0.30 ceiling, the run printed a 0.28 chance that an ordinary 95% interval clears 0.50 on one test block, and 0.87 on the five-path pool.

The ceiling rises as the pattern strengthens in either direction. For the copy ensemble it is 0.522 with no pattern, 0.584 and 0.587 at phi = +0.30 and -0.30, and 0.679 and 0.684 at +0.60 and -0.60, two settings I never ran.

The filed vote-split scores sit on the side of 0.50 that the toy ensemble predicts on seven of the eight P1 paths, by my count. The toy predicts scores below 0.50 where moves reverse and above it where they continue. The filed scores are 0.475 and 0.479 at phi = -0.30 and -0.09, 0.518 at +0.15, and 0.529, 0.571, 0.562 and 0.580 on four of the phi = +0.30 paths. The exception is path 3R5 at 0.482. The notebook prints no interval for these scores, so I read their sides and claim no more.

## The go or no-go reading

I fixed a rule for a new ensemble run at phi = +0.60 and -0.60, which I call Stage B, in the [planning note](protocol_stage-b-go-or-no-go-rule_2026-11-30.md) before this run. Stage B goes ahead only if the optimal direction accuracy at phi = +0.60 is at or above 0.722, and a printed 0.721 or less is a no-go. The run printed 0.706 in the `optimal_accuracy` column on the `phi = +0.60` row of the first ceilings table. The verdict is no-go. Stage B does not run. It becomes Future Work with the predictions that note states. I do not move the threshold, and I propose no other setting.

That note records that the rule was not blind. It was also uncommitted when the run happened, so the order of rule and run rests on file times. Before I added the verdict to it, the note was last saved at 19:13 on 30 November, and the two downloads at 19:26 and 19:27, all GMT.

## What this does and does not answer

The ceilings give one reason the Study 1S comparisons could not pass. On the settings I ran, the long-run best score sits below 0.60, and a 93-date block seldom separates a score at that ceiling from chance. That describes the settings and the sample size. It is not a finding about the models' own signals, it does not change the registered result, and it does not show that any score would have passed with more dates.

It does not answer whether the ensemble's signals would follow the ceiling at a stronger setting. The toy predictions below are what Stage B would have tested, and they stay untested.

It says nothing about the real market. Real returns have no generator I can write down, so they have no ceiling in this sense.

## Ceilings by setting

The last column is the accuracy of the optimal ensemble's direction calls. Each value comes from 2 million simulated forecasts.

| Setting | phi | Copy ceiling | Optimal ceiling | Optimal direction accuracy |
|---|---|---|---|---|
| Cell 1, no dial | 0.00 | 0.522 | 0.500 | 0.522 |
| Cell 2 | -0.09 | 0.536 | 0.527 | 0.534 |
| Cell 9 | +0.15 | 0.546 | 0.542 | 0.551 |
| Cell 3 | +0.30 | 0.584 | 0.583 | 0.599 |
| Cell 4 | -0.30 | 0.587 | 0.582 | 0.598 |
| Not run | +0.45 | 0.628 | 0.628 | 0.650 |
| Not run | +0.60 | 0.679 | 0.679 | 0.706 |
| Not run | -0.60 | 0.684 | 0.679 | 0.705 |

On the two P2 cells the copy ceilings are 0.528 and 0.538. On the three P3 cells they are 0.549, 0.573 and 0.595, each with the regime revealed. The repeat with 20 million forecasts and a second seed printed `settings flagged = 0`, so no ceiling moved by more than 0.01.

## What the toy ensemble predicts

The toy has five members that each vote yesterday's sign plus independent noise, set so that its copy effect prints as 0.612. The last column is the number of forecasts that gives 80% power for an ordinary 95% interval on the vote split to exclude 0.50. One path holds 458 forecasts.

| phi | Majority accuracy | Vote-split AUROC | Wrong when unanimous | Forecasts needed |
|---|---|---|---|---|
| -0.60 | 0.338 | 0.384 | 0.802 | 215 |
| -0.30 | 0.422 | 0.445 | 0.653 | 898 |
| -0.09 | 0.477 | 0.484 | 0.546 | 9,772 |
| 0.00 | 0.501 | 0.500 | 0.500 | no effect to detect |
| +0.15 | 0.540 | 0.526 | 0.424 | 3,778 |
| +0.30 | 0.579 | 0.554 | 0.348 | 929 |
| +0.60 | 0.664 | 0.616 | 0.197 | 216 |

These are the predictions of a hand-set model, not evidence. They give sizes for the fixed-habit column of the planning note.

## Receipts and run checks

| File | SHA-256 | Bytes |
|---|---|---|
| [`executed/colab_failure_ceiling_and_power_20261130T193134Z.ipynb`](notebook_generator-ceiling-and-power_2026-11-30.ipynb) | `33c201e39a0063b51906b525705b12854b31d4705bd5500bec25a77e12f1f70b` | 238,826 |
| [`executed/failure_ceiling_by_phi.png`](executed/failure_ceiling_by_phi.png) | `8701e775816761fea278f9444af1ac24a13ddea767677d8555defc1c733329b9` | 135,441 |

Both original files matched the downloads byte for byte. The filename stamp records when I filed the notebook, not when it ran, because Colab saved no run times in it. All 34 cells of the executed copy have the same IDs and source text as the [source notebook](colab_failure_ceiling_and_power.ipynb) from commit `43602f8`, with SHA-256 `ad29093a39f89de4eff3e6f9b92c9b4c9168d4b644ce90988bff06d60425778a`, which stays output-free. The 16 code cells ran in order, with execution counts 1 to 16 and no error or stderr output. Two of them print nothing. The fifth defines two helpers, and the eleventh types in the filed scores and asserts their mean. The runtime printed Python 3.13.18, NumPy 2.4.6, SciPy 1.16.3, scikit-learn 1.6.1, pandas 2.2.3 and Matplotlib 3.10.0. The figure is 1323 by 862 pixels.

The run printed `registered direction ceilings reproduced`. That check holds the optimal accuracies to the pre-registered 0.522, 0.534, 0.551 and 0.598 within 0.003, and the run printed 0.599 at phi = +0.30. The hand-worked two-value check printed 0.800.

## Figure

![AUROC for a wrong majority against phi, with the copy ceiling, the toy vote split and the filed Study 1S scores](executed/failure_ceiling_by_phi.png)

The solid line is the copy ceiling, lowest with no pattern and rising on both sides. The dashed line is the toy's vote split, which crosses 0.50 at phi = 0. Circles are the filed tier 0 scores and squares the filed vote-split scores, one per path. The filed source predates my change of term, so the figure's labels say council.

## Limits

Every ceiling assumes a rule for how the ensemble votes. The real ensemble sits between the two reference rules, so its own ceiling could differ from both. The P3 ceilings reveal a regime that no predictor saw. Each ceiling is a long-run value, and a 93-date block can land above it by chance, as path 3R5 did at 0.694.

The observed scores are single paths apart from the pool. The vote-split scores are post hoc and cover the full period, where the two tiers cover the test block, so I set each beside the ceiling and not beside the other. The toy's members err independently, and the real members share errors. The sample sizes use a standard error that ignores serial dependence, so I read them as minimums.
