# Simple baselines, results, 26 November 2026

*Filed 26 November 2026 under row E-22 in the [project tracker](../PROJECT-TRACKER.md). Post hoc and exploratory. I take every number below from the printed outputs of the [executed notebook](notebook_simple-baselines_2026-11-26.ipynb) and none from the local dry run that came before it. The panel counts and interval widths are my own arithmetic on those printed values. I had read every vote, label and path in it before, so nothing here tests a hypothesis afresh, changes a registered result or authorises an experiment. The Study 1 nulls, the Study 2 exploratory read and the Study 1S primaries stand as filed. I claim no significance and assume neither further approval nor notification.*

## What I found

The five-member majority does not beat yesterday's sign on any of the sixteen panels. I fixed the rule in the notebook before the Colab run. I read "beyond basic patterns" on a panel only where the interval for the majority minus yesterday's sign, over the panel's full schedule, sits above zero. The run printed 0 of 16. The point estimate is negative on 12 panels and positive on 4, and it runs from -0.132 on Study 2 to 0.039 on `cell_4`.

When the majority departs from yesterday's sign, it is wrong more often than right on 12 of the 16 panels. The second rule sets the majority's accuracy on those dates against 0.5, and the run printed 4 of 16 above it. The four are `cell_2`, `cell_4`, `cell_10` and `cell_3_R5`, the same four panels whose point estimate in the first contrast is positive. On Study 1 the majority departs on 103 of 455 complete councils and is right on 0.485 of those dates.

Two plain fitted models do at least as well as the majority on most test blocks. As printed, the AR(1) is above the majority on 10 of 16 test blocks, level on 2 and below on 4. The logistic regression is above it on 9 of 15, level on 3 and below on 3. I rank no forecaster from these counts, because one accuracy on 93 dates carries a standard error of about 0.05.

On the real market the majority trails always saying up. Over the 458 Study 1 dates the paired difference is -0.074, with an interval from -0.109 to -0.020. On the 93 test dates it is -0.022, from -0.097 to 0.065, which is the 0.559 against 0.581 already in the draft.

I trust the inputs behind this. All 28 inputs matched their filed hashes, and my joins of votes to dates and labels reproduced all 16 majority accuracies that earlier analyses had filed.

I take up the second question of 26 November.

## What this does and does not answer

I ask whether the models pick up anything beyond basic patterns in recent returns. On direction accuracy I find no sign that they do. By the rule I fixed, the majority beats yesterday's sign on no panel, and on 12 of 16 panels its departures from that rule are wrong more often than right. Two small fitted models match or beat it on most test blocks, and on the Study 1 dates it trails always saying up. The [stored-output checks](results_stored-output-checks_2026-10-22.md) had already found that the council leans towards repeating yesterday's move. These results are consistent with a council that mostly repeats yesterday's sign and gains nothing I can measure on the dates where it does not.

The analysis does not show that the council is worse than yesterday's sign. Fifteen of the sixteen full-schedule intervals include zero. On the 458-date panels each interval is 0.068 to 0.090 wide, and a true difference of two points in either direction fits inside 12 of the sixteen. I can say I found no gain. I cannot say there is a loss.

It does not show what the models read. Accuracy cannot separate a model that uses only yesterday's return from one that uses all ten and gains nothing from the other nine.

It says little about the real market taken alone. On Study 1 yesterday's sign scores 0.502 over 458 dates and the ten-day sign 0.487, so the sign of recent returns held almost no pattern there for any forecaster to pick up. Always up scores 0.566 because that is the share of up days. A pattern exists by construction only on the synthetic paths. On the five phi = 0.30 paths the rule that reads it scores above the majority on four over the full schedule.

It is not a fresh test, and it does not touch the project's main question. I had read every outcome before, and I chose yesterday's sign as the main comparison after the stored-output checks had shown the copy lean. Whether a failure predictor can tell when the council is wrong is a separate question. The Study 1 nulls, the Study 2 exploratory read and the Study 1S primaries stand as filed.

The simple forecasters are a floor, not a ceiling. I kept one training block and one fixed penalty so that no tuning choice needs defending, and a tuned model could score higher than these do.

## Receipts and run checks

| Original file unless marked as a reader copy | SHA-256 | Bytes |
|---|---|---|
| [`executed/colab_simple_baselines_20261126T153238Z.ipynb`](notebook_simple-baselines_2026-11-26.ipynb) | `03aad6e13a59d41858ae9c227486afa485e5d8d739ef542ae1109a3603675189` | 121,855 |
| Reader copy of the notebook | `bd64b2b7827d8d570a0c3b2dc97922937bfc1367e277a2bf86c9f0424c0dc314` | 121,718 |
| [`executed/simple_baselines_by_phi.png`](executed/simple_baselines_by_phi.png) | `c31c29f04f5198c457329198ceb5f4b25dea8ff665ec9ebe6a15a011c75d86a2` | 102,642 |

Both original files matched the downloads byte for byte. The filename stamp records when I filed the notebook, not when it ran, because Colab saved no run times in it. All 23 cells of the original executed copy have the same source text as the [source notebook](colab_simple_baselines.ipynb), which stays output-free. The source is uncommitted, so I record its SHA-256 at the comparison, `e5479edf210c5b857592c3e672c7bd5aa199524331389e3dffb2f7c4441f4f19`, in place of a commit. The 10 code cells ran in order, with execution counts 1 to 10 and no error or stderr output. The runtime printed NumPy 2.4.6 and pandas 2.2.3. The figure is 1500 by 900 pixels.

The run printed `inputs matching their filed hashes = 28` and `filed majority accuracies reproduced = 16`. It counted 3 rejected answers on Study 1 and none on Study 2. Passing each return through the prompt's two-decimal format changed at most 3 forecasts of yesterday's sign and at most 2 of the ten-day sign on any panel.

## Does the majority beat a simple rule?

The table gives the paired difference in accuracy, the majority minus each rule, over every scheduled date of each panel. Each interval is a 95% moving-block bootstrap interval with seed 42, 2,000 resamples and blocks of 10 sessions. A missing or incomplete council counts as wrong for the majority. Study 2 has 53 dates and every other panel has 458.

| Panel | Process | phi | Dates | Majority minus yesterday's sign (95% interval) | Majority minus always up (95% interval) |
|---|---|---|---|---|---|
| Study 1 | real |  | 458 | -0.011 (-0.052 to 0.035) | -0.074 (-0.109 to -0.020) |
| Study 2 | real |  | 53 | -0.132 (-0.208 to 0.057) | -0.038 (-0.094 to 0.094) |
| `cell_1` | P0 | 0.00 | 458 | -0.002 (-0.039 to 0.037) | -0.033 (-0.083 to 0.017) |
| `cell_2` | P1 | -0.09 | 458 | 0.007 (-0.024 to 0.044) | -0.046 (-0.096 to 0.013) |
| `cell_3` | P1 | 0.30 | 458 | -0.022 (-0.063 to 0.017) | 0.092 (0.026 to 0.162) |
| `cell_4` | P1 | -0.30 | 458 | 0.039 (-0.007 to 0.083) | -0.098 (-0.144 to -0.048) |
| `cell_5` | P2 |  | 458 | -0.013 (-0.050 to 0.024) | 0.037 (-0.028 to 0.118) |
| `cell_6` | P2 |  | 458 | -0.015 (-0.055 to 0.026) | -0.041 (-0.092 to 0.007) |
| `cell_7` | P3 |  | 458 | -0.013 (-0.055 to 0.024) | -0.048 (-0.098 to 0.011) |
| `cell_8` | P3 |  | 458 | -0.009 (-0.052 to 0.037) | -0.068 (-0.111 to -0.022) |
| `cell_9` | P1 | 0.15 | 458 | -0.048 (-0.092 to -0.011) | -0.031 (-0.079 to 0.011) |
| `cell_10` | P3 |  | 458 | 0.013 (-0.026 to 0.050) | -0.068 (-0.109 to -0.024) |
| `cell_3_R2` | P1 | 0.30 | 458 | -0.028 (-0.066 to 0.009) | 0.050 (-0.013 to 0.118) |
| `cell_3_R3` | P1 | 0.30 | 458 | -0.004 (-0.044 to 0.039) | 0.090 (0.024 to 0.162) |
| `cell_3_R4` | P1 | 0.30 | 458 | -0.017 (-0.057 to 0.022) | 0.094 (0.020 to 0.168) |
| `cell_3_R5` | P1 | 0.30 | 458 | 0.009 (-0.031 to 0.046) | 0.103 (0.046 to 0.151) |

No interval for the majority minus yesterday's sign sits above zero, so the rule gives "beyond basic patterns" on no panel. Fifteen of the sixteen intervals include zero. The sixteenth, `cell_9` at phi = 0.15, sits wholly below it, from -0.092 to -0.011. I claim no significance for that panel. With sixteen 95% intervals, one that excludes zero is about what chance alone would produce.

The largest point estimate in the majority's favour is 0.039 on `cell_4`, from -0.007 to 0.083. That is the phi = -0.30 path, where yesterday's sign itself scores 0.410 over the schedule, its lowest value in Table 2. The largest against the majority is -0.132 on Study 2, from -0.208 to 0.057, on 53 dates.

The reading rule does not cover the contrast with always up, which I report beside it as planned. Its interval sits wholly below zero on Study 1, `cell_4`, `cell_8` and `cell_10`. It sits wholly above zero on `cell_3`, `cell_3_R3`, `cell_3_R4` and `cell_3_R5`, four of the five phi = 0.30 paths. The majority's point estimate is above always up on six panels, and on each of the six yesterday's sign also scores above always up in Table 2. The majority beats always up only where yesterday's sign does too.

The same contrasts on the test block follow. They are there to set beside Table 1, and the reading rule does not apply to them. Study 2 has no separate test block, so it appears only in the table above.

| Panel | Dates | Majority minus yesterday's sign (95% interval) | Majority minus always up (95% interval) |
|---|---|---|---|
| Study 1 | 93 | 0.032 (-0.054 to 0.140) | -0.022 (-0.097 to 0.065) |
| `cell_1` | 93 | -0.011 (-0.086 to 0.065) | -0.022 (-0.129 to 0.118) |
| `cell_2` | 93 | 0.054 (0.000 to 0.129) | 0.000 (-0.129 to 0.086) |
| `cell_3` | 93 | -0.065 (-0.140 to 0.011) | -0.011 (-0.097 to 0.054) |
| `cell_4` | 93 | 0.032 (-0.097 to 0.151) | -0.043 (-0.140 to 0.129) |
| `cell_5` | 93 | -0.032 (-0.151 to 0.043) | 0.075 (-0.065 to 0.258) |
| `cell_6` | 93 | -0.097 (-0.172 to -0.011) | -0.065 (-0.183 to 0.075) |
| `cell_7` | 93 | 0.054 (-0.011 to 0.140) | 0.022 (-0.075 to 0.097) |
| `cell_8` | 93 | 0.011 (-0.097 to 0.108) | -0.108 (-0.194 to -0.032) |
| `cell_9` | 93 | -0.032 (-0.119 to 0.032) | -0.043 (-0.172 to 0.000) |
| `cell_10` | 93 | 0.022 (-0.075 to 0.118) | -0.151 (-0.204 to -0.075) |
| `cell_3_R2` | 93 | -0.011 (-0.140 to 0.065) | 0.065 (-0.097 to 0.161) |
| `cell_3_R3` | 93 | -0.032 (-0.129 to 0.054) | 0.075 (-0.054 to 0.258) |
| `cell_3_R4` | 93 | 0.043 (-0.043 to 0.118) | 0.172 (-0.022 to 0.333) |
| `cell_3_R5` | 93 | -0.043 (-0.129 to 0.033) | 0.215 (0.054 to 0.312) |

On the test block the majority minus yesterday's sign is positive on 7 panels and negative on 8. No interval sits above zero. On `cell_2` the lower end prints as 0.000, which I do not count as above. One interval sits wholly below zero, on `cell_6`, from -0.172 to -0.011.

## When the majority departs from yesterday's sign, is it right?

On a date where the majority agrees with yesterday's sign the two score the same, so the whole of the first contrast comes from the dates where they differ. The table counts those dates among complete councils, over each panel's full schedule, with the majority's accuracy on them.

| Panel | Process | phi | Complete councils | Departures | Share | Majority accuracy on departures |
|---|---|---|---|---|---|---|
| Study 1 | real |  | 455 | 103 | 0.226 | 0.485 |
| Study 2 | real |  | 53 | 15 | 0.283 | 0.267 |
| `cell_1` | P0 | 0.00 | 455 | 89 | 0.196 | 0.494 |
| `cell_2` | P1 | -0.09 | 455 | 77 | 0.169 | 0.519 |
| `cell_3` | P1 | 0.30 | 457 | 83 | 0.182 | 0.446 |
| `cell_4` | P1 | -0.30 | 456 | 85 | 0.186 | 0.612 |
| `cell_5` | P2 |  | 455 | 80 | 0.176 | 0.475 |
| `cell_6` | P2 |  | 457 | 97 | 0.212 | 0.464 |
| `cell_7` | P3 |  | 456 | 95 | 0.208 | 0.474 |
| `cell_8` | P3 |  | 457 | 99 | 0.217 | 0.485 |
| `cell_9` | P1 | 0.15 | 456 | 94 | 0.206 | 0.394 |
| `cell_10` | P3 |  | 456 | 99 | 0.217 | 0.535 |
| `cell_3_R2` | P1 | 0.30 | 458 | 81 | 0.177 | 0.420 |
| `cell_3_R3` | P1 | 0.30 | 457 | 84 | 0.184 | 0.488 |
| `cell_3_R4` | P1 | 0.30 | 457 | 82 | 0.179 | 0.451 |
| `cell_3_R5` | P1 | 0.30 | 455 | 84 | 0.185 | 0.536 |

The majority gives the same call as yesterday's sign on most dates. On the fifteen panels with 458 dates it departs on 77 to 103 complete councils, a share of 0.169 to 0.226. On Study 2 it departs on 15 of 53, a share of 0.283.

By the rule I fixed, a value above 0.5 means the departures add information and a value below 0.5 means they remove it. The value is above 0.5 on 4 panels and below it on 12. It runs from 0.267 on Study 2, on 15 departures, to 0.612 on `cell_4`, on 85.

I attach one caution to the four panels above 0.5. On a departure date the rule is right exactly when the majority is wrong, so the rule's own accuracy sets how hard 0.5 is to beat. Yesterday's sign scores 0.410 on `cell_4` and 0.485 on `cell_2` over the schedule in Table 2, so a departure made for no reason at all would be right more often than wrong there. On the five phi = 0.30 paths the rule scores 0.596 to 0.635, so a departure has to beat a strong rule, and four of the five values fall below 0.5. I did not fix a comparison against departures made at random before the run, so I report the 0.5 reading as fixed and add no second one.

The notebook asserts on every panel that this table agrees with the first contrast among complete councils, and the assert passed on all sixteen.

## Table 1 and Table 2

Table 1 scores the five forecasters, each member and the majority on the 93 test dates of Study 1 and of each Study 1S path, and on Study 2's 53 dates. The AR(1) and the logistic regression fit once on the training block and never see a test date. Study 2 uses the AR(1) fitted on the Study 1 training block and has no ten-return forecasters, so two of its cells are empty.

| Panel | Dates | Always up | Yesterday's sign | Ten-day sign | AR(1) | Logistic | Gemma | Granite | Llama | Phi | Nemo | Majority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Study 1 | 93 | 0.581 | 0.527 | 0.548 | 0.527 | 0.495 | 0.581 | 0.505 | 0.473 | 0.559 | 0.570 | 0.559 |
| Study 2 | 53 | 0.415 | 0.509 |  | 0.453 |  | 0.358 | 0.566 | 0.566 | 0.358 | 0.358 | 0.377 |
| `cell_1` | 93 | 0.495 | 0.484 | 0.452 | 0.473 | 0.495 | 0.516 | 0.538 | 0.516 | 0.452 | 0.484 | 0.473 |
| `cell_2` | 93 | 0.527 | 0.473 | 0.484 | 0.527 | 0.559 | 0.516 | 0.430 | 0.430 | 0.505 | 0.495 | 0.527 |
| `cell_3` | 93 | 0.548 | 0.602 | 0.538 | 0.591 | 0.548 | 0.505 | 0.581 | 0.538 | 0.495 | 0.548 | 0.538 |
| `cell_4` | 93 | 0.538 | 0.462 | 0.548 | 0.570 | 0.591 | 0.484 | 0.505 | 0.527 | 0.527 | 0.505 | 0.495 |
| `cell_5` | 93 | 0.484 | 0.591 | 0.581 | 0.452 | 0.559 | 0.505 | 0.548 | 0.548 | 0.570 | 0.516 | 0.559 |
| `cell_6` | 93 | 0.505 | 0.538 | 0.398 | 0.505 | 0.581 | 0.505 | 0.484 | 0.441 | 0.462 | 0.495 | 0.441 |
| `cell_7` | 93 | 0.570 | 0.538 | 0.570 | 0.538 | 0.591 | 0.559 | 0.538 | 0.548 | 0.602 | 0.527 | 0.591 |
| `cell_8` | 93 | 0.624 | 0.505 | 0.613 | 0.624 | 0.570 | 0.548 | 0.430 | 0.516 | 0.505 | 0.559 | 0.516 |
| `cell_9` | 93 | 0.516 | 0.505 | 0.495 | 0.495 | 0.484 | 0.462 | 0.538 | 0.495 | 0.473 | 0.484 | 0.473 |
| `cell_10` | 93 | 0.602 | 0.430 | 0.527 | 0.602 | 0.581 | 0.495 | 0.441 | 0.409 | 0.484 | 0.484 | 0.452 |
| `cell_3_R2` | 93 | 0.505 | 0.581 | 0.505 | 0.602 | 0.570 | 0.559 | 0.581 | 0.484 | 0.559 | 0.624 | 0.570 |
| `cell_3_R3` | 93 | 0.548 | 0.656 | 0.527 | 0.677 | 0.656 | 0.634 | 0.645 | 0.559 | 0.645 | 0.667 | 0.624 |
| `cell_3_R4` | 93 | 0.462 | 0.591 | 0.624 | 0.581 | 0.538 | 0.645 | 0.581 | 0.602 | 0.634 | 0.591 | 0.634 |
| `cell_3_R5` | 93 | 0.462 | 0.720 | 0.505 | 0.742 | 0.645 | 0.570 | 0.677 | 0.602 | 0.634 | 0.634 | 0.677 |

Counting panels as printed, the majority is above the AR(1) on 4 of 16 test blocks, level on 2 and below on 10. Against the logistic regression it is above on 3 of 15, level on 3 and below on 9. Against yesterday's sign it is above on 7 of 16 and below on 9. Against always up it is above on 6, level on 1 and below on 9. Against the ten-day sign it is above on 9 of 15, level on 1 and below on 5. These counts describe the table and no more. I named no forecaster in advance as the one to beat on the test block, and at 93 dates a gap of a few points between two columns of one row is noise.

On Study 1 always up scores 0.581, the majority 0.559, the ten-day sign 0.548, yesterday's sign and the AR(1) 0.527 each, and the logistic regression 0.495. Gemma equals always up at 0.581. On Study 2 the majority scores 0.377, below always up at 0.415, the AR(1) at 0.453 and yesterday's sign at 0.509. Granite and Llama score 0.566 there, and Gemma, Phi and Nemo score 0.358.

The fitted coefficients show that the AR(1) found the pattern I had set on each P1 path.

| Panel | phi | `a` | `b` | AR(1) share of up calls | Logistic share of up calls |
|---|---|---|---|---|---|
| Study 1 |  | 0.075 | -0.098 | 0.753 | 0.742 |
| `cell_1` | 0.00 | 0.043 | -0.074 | 0.720 | 0.548 |
| `cell_2` | -0.09 | 0.122 | -0.106 | 0.806 | 0.624 |
| `cell_3` | 0.30 | -0.021 | 0.257 | 0.505 | 0.613 |
| `cell_4` | -0.30 | 0.115 | -0.322 | 0.538 | 0.559 |
| `cell_5` |  | 0.058 | -0.057 | 0.753 | 0.516 |
| `cell_6` |  | 0.118 | -0.024 | 1.000 | 0.817 |
| `cell_7` |  | 0.114 | 0.090 | 0.946 | 0.806 |
| `cell_8` |  | 0.097 | 0.025 | 1.000 | 0.581 |
| `cell_9` | 0.15 | 0.114 | 0.141 | 0.785 | 0.688 |
| `cell_10` |  | 0.141 | -0.061 | 1.000 | 0.785 |
| `cell_3_R2` | 0.30 | 0.029 | 0.286 | 0.559 | 0.527 |
| `cell_3_R3` | 0.30 | 0.158 | 0.279 | 0.720 | 0.591 |
| `cell_3_R4` | 0.30 | 0.091 | 0.314 | 0.495 | 0.495 |
| `cell_3_R5` | 0.30 | 0.059 | 0.274 | 0.548 | 0.516 |

The slope `b` is -0.322 at phi = -0.30, -0.106 at phi = -0.09, 0.141 at phi = 0.15 and 0.257 to 0.314 on the five phi = 0.30 paths. On Study 1 it is -0.098. On `cell_6`, `cell_8` and `cell_10` the AR(1) said up on every test date, so its Table 1 column repeats always up there.

Table 2 covers all 458 scheduled dates with the three rules that need no fitting. I keep the two fitted forecasters out because 274 of those dates trained them. Study 2 is not in it because its 53 dates are all in Table 1.

| Panel | Always up | Yesterday's sign | Ten-day sign | Gemma | Granite | Llama | Phi | Nemo | Majority |
|---|---|---|---|---|---|---|---|---|---|
| Study 1 | 0.566 | 0.502 | 0.487 | 0.528 | 0.476 | 0.474 | 0.493 | 0.537 | 0.491 |
| `cell_1` | 0.513 | 0.483 | 0.454 | 0.483 | 0.483 | 0.493 | 0.476 | 0.517 | 0.480 |
| `cell_2` | 0.537 | 0.485 | 0.498 | 0.509 | 0.476 | 0.476 | 0.487 | 0.496 | 0.491 |
| `cell_3` | 0.483 | 0.596 | 0.568 | 0.539 | 0.563 | 0.579 | 0.563 | 0.548 | 0.574 |
| `cell_4` | 0.548 | 0.410 | 0.476 | 0.498 | 0.441 | 0.443 | 0.456 | 0.485 | 0.450 |
| `cell_5` | 0.493 | 0.544 | 0.515 | 0.515 | 0.509 | 0.513 | 0.520 | 0.502 | 0.531 |
| `cell_6` | 0.541 | 0.515 | 0.483 | 0.520 | 0.467 | 0.454 | 0.513 | 0.507 | 0.500 |
| `cell_7` | 0.563 | 0.528 | 0.511 | 0.535 | 0.511 | 0.507 | 0.533 | 0.533 | 0.515 |
| `cell_8` | 0.563 | 0.504 | 0.511 | 0.522 | 0.454 | 0.461 | 0.493 | 0.544 | 0.496 |
| `cell_9` | 0.531 | 0.548 | 0.478 | 0.489 | 0.531 | 0.491 | 0.509 | 0.520 | 0.500 |
| `cell_10` | 0.592 | 0.511 | 0.566 | 0.531 | 0.465 | 0.467 | 0.531 | 0.528 | 0.524 |
| `cell_3_R2` | 0.524 | 0.603 | 0.513 | 0.596 | 0.559 | 0.541 | 0.576 | 0.594 | 0.574 |
| `cell_3_R3` | 0.541 | 0.635 | 0.548 | 0.631 | 0.603 | 0.570 | 0.633 | 0.620 | 0.631 |
| `cell_3_R4` | 0.498 | 0.609 | 0.557 | 0.585 | 0.587 | 0.574 | 0.596 | 0.603 | 0.592 |
| `cell_3_R5` | 0.515 | 0.609 | 0.524 | 0.576 | 0.559 | 0.546 | 0.592 | 0.596 | 0.618 |

Over the full schedule the majority is above yesterday's sign on 4 of 15 panels and below on 11. It is above always up on 6 and below on 9, and above the ten-day sign on 11 and below on 4. On Study 1 always up scores 0.566, yesterday's sign 0.502, the majority 0.491 and the ten-day sign 0.487.

## Figure

![Test-block accuracy against phi for the council majority, yesterday's sign and the fitted AR(1), Study 1S P0 and P1](executed/simple_baselines_by_phi.png)

The figure plots test-block accuracy against phi for the P0 control and the eight P1 paths. Before the run I wrote that points sitting with yesterday's sign would mean the council follows yesterday whatever the pattern is, and that points sitting with the AR(1) would mean it adapts. The figure cannot separate the two. The fixed rule and the fitted model stand far apart only at phi = -0.30, where the AR(1) scores 0.570 and yesterday's sign 0.462 on `cell_4`. The majority lands between them at 0.495, and that is one path of 93 dates. On the five phi = 0.30 paths the majority is below both on four and above both on `cell_3_R4`, at 0.634 against 0.591 and 0.581.

## Limits

Every outcome here had been read before, so these results are post hoc and exploratory. I fixed the two reading rules before the Colab run, but the votes and labels were not fresh, so the results describe the council and cannot confirm a hypothesis.

The samples are small. Each test block holds 93 dates and Study 2 holds 53, so one accuracy carries a standard error of about 0.05 on a test block and 0.07 on Study 2. The notebook printed 31 intervals for each contrast, 16 on full schedules and 15 on test blocks, and some would exclude zero by chance. I count panels and claim significance for none. Apart from the five phi = 0.30 paths, each synthetic setting has one generated path, so a result at one phi is one draw.

The scoring slightly disadvantages the majority. A missing or incomplete council counts as wrong for it, while a rule always answers. The complete-council counts run from 455 to 458 on the 458-date panels, so this costs the majority at most 3 dates on any of them.

The Study 2 row is the weakest. It has 53 dates, borrows its AR(1) from the Study 1 training block and has no ten-return forecasters.

Every rule reads the returns as the prompts displayed them, rounded to two decimals. I did not test what the models would do with unrounded numbers.
