# Stored-output checks, results, 22 October 2026

*Filed 22 October 2026 as E-19 in the [project tracker](../PROJECT-TRACKER.md). Post-read and exploratory. I take every number below from the printed outputs of the [executed notebook](notebook_stored-output-checks_2026-10-22.ipynb). I had read every vote, label and path in it before, so nothing here tests a hypothesis afresh, changes a registered result or authorises an experiment. I assume neither further approval nor notification.*

## What I found

The council leans towards repeating yesterday's move by about the same amount on every synthetic path, whatever the path itself does. Across the nine P0 and P1 paths its copy effect runs from 0.579 to 0.656, with no order by phi. The paths' own copy effects run from -0.190 at phi = -0.30 to 0.266 on one of the phi = 0.30 paths. The council therefore applies a fixed "same as yesterday" lean rather than adapting to the pattern it is forecasting.

The copy effect is the probability of an up vote after an up day minus the probability after a down day. A value of 0.6 means the council majority says up 60 percentage points more often after an up day than after a down day. A council that always repeated yesterday would score 1, so this is a strong lean, not a strict rule.

I trust the inputs behind this. All 28 inputs matched their filed hashes, and my joins of votes to dates and labels reproduced all 16 accuracies that earlier analyses had filed. The referee's fitting code reached near-zero training loss in both cases where it had to. Part 3 turned up no simple mistake in the stored votes, replies or labels.

I address point 6 of 22 October here and points 7 and 8 in Parts 2 and 3.

## Receipts and run checks

| Original file unless marked as a reader copy | SHA-256 | Bytes |
|---|---|---|
| [`executed/colab_stored_output_checks_20261022T150832Z.ipynb`](notebook_stored-output-checks_2026-10-22.ipynb) | `fe755edcdfc4a68ff524fa50bf3ca24118d83bea3a53f8223ba89cddbef00917` | 111,977 |
| Reader copy of the notebook | `8225780c444d6e545cb97a0e994e256f6e14141814a9cbc8ae6084659bbe62b6` | 111,802 |
| [`executed/copy_effect_by_phi.png`](executed/copy_effect_by_phi.png) | `1236ec4566f923e862be5fd265d0b64ef680d1428abd2c007fc037d29b8223e4` | 84,778 |

Both original files matched the downloads byte for byte. The filename stamp records when I filed the notebook, not when it ran, because Colab saved no run times in it. All 33 cells of the original executed copy have the same IDs and source text as the [committed source](../colab_stored_output_checks.ipynb) from commit `1b95bbd`. Its 17 code cells ran in order, with execution counts 1 to 17 and no error or stderr output. The runtime printed Python 3.13.16, NumPy 2.1.3 and pandas 2.2.3. The figure is 1500 by 900 pixels at 200 dots per inch.

## Part 1. Does the council copy yesterday?

The table gives the council majority's copy effect on every panel and the path's own copy effect for comparison. For Study 1 and Study 2 the second column is the real market's copy effect over the same dates. Complete councils are those with all five answers parsed. Every council interval kept all 2000 bootstrap resamples.

| Panel | Process | phi | Complete councils | Council copy effect (95% interval) | Path's own copy effect (95% interval) |
|---|---|---|---|---|---|
| Study 1 | real |  | 455 | 0.537 (0.462 to 0.600) | -0.008 (-0.085 to 0.087) |
| Study 2 | real |  | 53 | 0.463 (0.243 to 0.667) | -0.010 (-0.324 to 0.177) |
| `cell_1` | P0 | 0.00 | 455 | 0.606 (0.536 to 0.660) | -0.044 (-0.137 to 0.042) |
| `cell_2` | P1 | -0.09 | 455 | 0.656 (0.588 to 0.720) | -0.040 (-0.132 to 0.048) |
| `cell_3` | P1 | 0.30 | 457 | 0.637 (0.568 to 0.688) | 0.191 (0.102 to 0.275) |
| `cell_4` | P1 | -0.30 | 456 | 0.610 (0.532 to 0.675) | -0.190 (-0.281 to -0.103) |
| `cell_5` | P2 |  | 455 | 0.649 (0.585 to 0.713) | 0.087 (0.006 to 0.165) |
| `cell_6` | P2 |  | 457 | 0.570 (0.494 to 0.624) | 0.015 (-0.063 to 0.090) |
| `cell_7` | P3 |  | 456 | 0.555 (0.482 to 0.622) | 0.036 (-0.056 to 0.150) |
| `cell_8` | P3 |  | 457 | 0.541 (0.470 to 0.608) | -0.012 (-0.099 to 0.074) |
| `cell_9` | P1 | 0.15 | 456 | 0.579 (0.510 to 0.648) | 0.092 (-0.000 to 0.176) |
| `cell_10` | P3 |  | 456 | 0.520 (0.439 to 0.592) | -0.012 (-0.092 to 0.069) |
| `cell_3_R2` | P1 | 0.30 | 458 | 0.652 (0.596 to 0.714) | 0.195 (0.112 to 0.288) |
| `cell_3_R3` | P1 | 0.30 | 457 | 0.618 (0.556 to 0.677) | 0.266 (0.170 to 0.357) |
| `cell_3_R4` | P1 | 0.30 | 457 | 0.633 (0.570 to 0.687) | 0.210 (0.090 to 0.306) |
| `cell_3_R5` | P1 | 0.30 | 455 | 0.626 (0.552 to 0.684) | 0.218 (0.110 to 0.309) |

The `cell_9` path interval prints its lower end as -0.000, a small negative value that rounds to zero.

![Copy effect against phi for the council majority and the synthetic path itself, Study 1S P0 and P1](executed/copy_effect_by_phi.png)

On every Study 1S path the council's interval sits wholly above the path's own. The lowest council lower end, 0.439 on `cell_10`, still exceeds the highest path upper end, 0.357 on `cell_3_R3`. The council's copy effect does not climb with phi. Its highest value, 0.656, comes at phi = -0.09 and its lowest P1 value, 0.579, at phi = 0.15.

At phi = -0.30 (`cell_4`) the council's copy effect is 0.610, from 0.532 to 0.675, while the path's own is -0.190, from -0.281 to -0.103. I wrote this reading rule into the notebook before the Colab run printed anything. A positive council value with an interval above zero, on a path whose own value is negative, means the council copies yesterday against the pattern it is forecasting. The rule is met.

The P2 and P3 paths agree. There the council runs from 0.520 to 0.649 while the paths' own values run from -0.012 to 0.087. On real data the council copies too. Study 1 gives 0.537, from 0.462 to 0.600, against the market's -0.008, from -0.085 to 0.087. Study 2 gives 0.463, from 0.243 to 0.667, against -0.010, from -0.324 to 0.177. Its 53 days make both intervals wide.

The scheduled majority accuracies reproduced in Part 3 fit this picture. Copying yesterday helps when a path tends to continue yesterday's move and hurts when it tends to reverse it. `cell_4` at phi = -0.30 scored 0.450, the cell 1 control scored 0.480 and the five phi = 0.30 paths scored 0.574 to 0.631. The [Study 1S main read](results_main-analysis_2026-10-18.md#what-i-take-from-the-pattern) read this pattern as trend-following. These checks name a simple behaviour that would produce it, though only as an association.

### Each model

I give each member's copy effect as a point estimate only, with no interval.

| Panel | Gemma | Granite | Llama | Phi | Nemo |
|---|---|---|---|---|---|
| Study 1 | 0.360 | 0.585 | 0.479 | 0.471 | 0.525 |
| Study 2 | 0.135 | 0.591 | 0.227 | 0.418 | 0.419 |
| `cell_1` | 0.378 | 0.521 | 0.474 | 0.518 | 0.563 |
| `cell_2` | 0.371 | 0.554 | 0.554 | 0.586 | 0.532 |
| `cell_3` | 0.490 | 0.605 | 0.482 | 0.543 | 0.604 |
| `cell_4` | 0.282 | 0.578 | 0.508 | 0.525 | 0.478 |
| `cell_5` | 0.440 | 0.577 | 0.489 | 0.583 | 0.614 |
| `cell_6` | 0.333 | 0.589 | 0.507 | 0.499 | 0.524 |
| `cell_7` | 0.333 | 0.618 | 0.568 | 0.488 | 0.487 |
| `cell_8` | 0.316 | 0.600 | 0.604 | 0.474 | 0.416 |
| `cell_9` | 0.387 | 0.589 | 0.504 | 0.518 | 0.538 |
| `cell_10` | 0.286 | 0.581 | 0.560 | 0.442 | 0.433 |
| `cell_3_R2` | 0.490 | 0.625 | 0.524 | 0.614 | 0.633 |
| `cell_3_R3` | 0.476 | 0.691 | 0.624 | 0.560 | 0.643 |
| `cell_3_R4` | 0.526 | 0.559 | 0.498 | 0.580 | 0.649 |
| `cell_3_R5` | 0.440 | 0.556 | 0.521 | 0.548 | 0.602 |

Gemma copies less than Granite, Llama and Phi. Its copy effect is below Granite's and Phi's on all 16 panels and below Llama's on 14 of 16. The two exceptions are `cell_3`, where Gemma has 0.490 and Llama 0.482, and `cell_3_R4`, where Gemma has 0.526 and Llama 0.498. Gemma is also below Nemo on all 16. On the Study 1S paths Gemma runs from 0.282 to 0.526, against 0.521 to 0.691 for Granite, 0.474 to 0.624 for Llama and 0.442 to 0.614 for Phi. On Study 1 and Study 2 it has 0.360 and 0.135.

Gemma's share of up calls also runs from 0.638 to 0.843 on the Study 1S paths, shown in Part 3. A member that leans that hard one way has less room to change its answer with yesterday. The outputs cannot tell me how much of Gemma's lower copy effect comes from that lean.

## Part 2. Can the referee reach zero training loss?

The fitting code passed. The notebook printed 272 complete training councils, a majority-wrong share of 0.511 and a full rank of 9 of 9 for the nine-row matrix.

| Case | Rows | Training accuracy | Log loss | Base-rate loss |
|---|---|---|---|---|
| 1. Nine rows, real target | 9 | 1 | 3.299e-05 | |
| 2. Planted target | 274 | 1 | 1.769e-05 | |
| 3. Real target | 272 | 0.5478 | 0.6774 | 0.6929 |

Cases 1 and 2 fall far below the 0.01 bar, at 3.299e-05 and 1.769e-05, about 0.000033 and 0.000018. The code can therefore fit labels exactly when an exact fit exists. Case 3 lands only a little below the base-rate loss and far above zero. By the reading I fixed before the run, the eight features carry little about council failure even on the rows they were fitted to, and nothing suggests that the target leaked into them. These numbers match my local run of Part 2 on the same Study 1 files earlier on 22 October.

## Part 3. Simple mistakes

I found no simple mistake in what these checks cover. A failure in any of the assertions earlier in the notebook would have stopped the run, so the hashes, the single answer per member and date, the date joins and the training block boundaries all held.

Re-reading each parsed reply gave the stored vote every time, and every parsed reply carried the direction pattern.

| Panel | Parsed replies | Without the direction pattern | Mismatched |
|---|---|---|---|
| Study 1 | 2287 | 0 | 0 |
| Study 2 | 265 | 0 | 0 |
| `cell_1` | 2287 | 0 | 0 |
| `cell_2` | 2287 | 0 | 0 |
| `cell_3` | 2289 | 0 | 0 |
| `cell_4` | 2288 | 0 | 0 |
| `cell_5` | 2287 | 0 | 0 |
| `cell_6` | 2289 | 0 | 0 |
| `cell_7` | 2288 | 0 | 0 |
| `cell_8` | 2289 | 0 | 0 |
| `cell_9` | 2288 | 0 | 0 |
| `cell_10` | 2288 | 0 | 0 |
| `cell_3_R2` | 2290 | 0 | 0 |
| `cell_3_R3` | 2289 | 0 | 0 |
| `cell_3_R4` | 2289 | 0 | 0 |
| `cell_3_R5` | 2287 | 0 | 0 |

In Study 1, `ret_1` equals the previous session's return, and on Study 1 and all fourteen Study 1S panels every label agrees with its closes. The Study 2 read inputs carry no price panel, so I relied on the frozen Study 2 feature build there.

My joins reproduced every filed majority accuracy. Study 1 is its 93-day test block and the rest cover their full schedules, counting a missing council as wrong.

| Panel | Recomputed | Filed | Matches |
|---|---|---|---|
| Study 1 test | 0.559 | 0.559 | True |
| Study 2 | 0.377 | 0.377 | True |
| `cell_1` | 0.480 | 0.480 | True |
| `cell_2` | 0.491 | 0.491 | True |
| `cell_3` | 0.574 | 0.574 | True |
| `cell_4` | 0.450 | 0.450 | True |
| `cell_5` | 0.531 | 0.531 | True |
| `cell_6` | 0.500 | 0.500 | True |
| `cell_7` | 0.515 | 0.515 | True |
| `cell_8` | 0.496 | 0.496 | True |
| `cell_9` | 0.500 | 0.500 | True |
| `cell_10` | 0.524 | 0.524 | True |
| `cell_3_R2` | 0.574 | 0.574 | True |
| `cell_3_R3` | 0.631 | 0.631 | True |
| `cell_3_R4` | 0.592 | 0.592 | True |
| `cell_3_R5` | 0.618 | 0.618 | True |

Phi is the only member with rejected answers. Its parsed share runs from 0.993 to 1.000, and every other member has 1.0 everywhere. Study 1 had 3 rejected answers and Study 2 had none.

The members lean strongly in opposite directions. The table gives each member's share of up calls.

| Panel | Gemma | Granite | Llama | Phi | Nemo |
|---|---|---|---|---|---|
| Study 1 | 0.793 | 0.330 | 0.275 | 0.618 | 0.771 |
| Study 2 | 0.830 | 0.245 | 0.094 | 0.528 | 0.755 |
| `cell_1` | 0.738 | 0.271 | 0.242 | 0.558 | 0.707 |
| `cell_2` | 0.766 | 0.306 | 0.306 | 0.589 | 0.740 |
| `cell_3` | 0.664 | 0.290 | 0.236 | 0.460 | 0.672 |
| `cell_4` | 0.841 | 0.317 | 0.288 | 0.621 | 0.784 |
| `cell_5` | 0.690 | 0.286 | 0.247 | 0.516 | 0.677 |
| `cell_6` | 0.795 | 0.319 | 0.279 | 0.617 | 0.760 |
| `cell_7` | 0.801 | 0.349 | 0.336 | 0.643 | 0.773 |
| `cell_8` | 0.823 | 0.358 | 0.360 | 0.656 | 0.814 |
| `cell_9` | 0.762 | 0.323 | 0.306 | 0.575 | 0.745 |
| `cell_10` | 0.843 | 0.349 | 0.347 | 0.695 | 0.823 |
| `cell_3_R2` | 0.679 | 0.332 | 0.288 | 0.533 | 0.699 |
| `cell_3_R3` | 0.718 | 0.376 | 0.382 | 0.613 | 0.699 |
| `cell_3_R4` | 0.638 | 0.277 | 0.269 | 0.525 | 0.664 |
| `cell_3_R5` | 0.716 | 0.301 | 0.306 | 0.554 | 0.705 |

On the Study 1S paths, Gemma, from 0.638 to 0.843, and Nemo, from 0.664 to 0.823, mostly say up. Granite, from 0.271 to 0.376, and Llama, from 0.236 to 0.382, mostly say down. Phi sits between, from 0.460 to 0.695. These pairs match the two error camps in the [shared-error results](../5.4-stopping/results_shared-errors_2026-10-20.md), Gemma with Nemo and Granite with Llama. I have not tested whether the lean explains the shared errors.

## Limits

Every input was read before, so these results are post-read and exploratory. I fixed how to read the copy effect before the Colab run printed it, but the votes and paths were not fresh, so this describes the council and cannot confirm a hypothesis.

The copy effect is correlational. It shows that the vote moves with yesterday's direction, not that the models reason "same as yesterday". The prompt lists yesterday's return last, and that placement could drive the pattern as much as the models do.

Each pattern comes from one generator, and apart from the five phi = 0.30 paths each setting has one path. I cannot separate a setting from the particular draw that represents it.

I look at yesterday only, not the other nine returns in each prompt, so a council that follows a longer trend could show a different picture. Study 2's 53 days give wide intervals, and the member values carry no intervals at all.

Prior work already reports that language-model stock forecasts over-extrapolate recent returns, source 5 in my [literature search](../Writing/Note%20-%20Literature%20Search%2C%20Thesis%20Support%2C%2020%20October%202026.md). These results confirm that pattern for five small open models on paths whose true dependence I set, rather than discover it. A clean test would fix the copy effect and its reading rule before generating fresh paths. That is parked candidate 5 in the [Study 3 list](../Planning/Parked%20-%20Study%203%20Candidates%2C%2015%20September%202026.md), which waits until after the 6 November draft.
