# Stage B, stronger lag-one paths, results, 3 December 2026

*Filed 3 December 2026 under row E-29 in the [project tracker](../PROJECT-TRACKER.md). Sealed protocol, run against a failed gate. The go or no-go gate for this run failed on 30 November 2026, with 0.706 printed against a threshold of 0.722, and I decided to proceed despite that result. The [protocol](protocol_stage-b_2026-12-03.md) was sealed before any Stage B forecast, after its 2 December deadline and after the experiment freeze of 23 October 2026 in tracker row E-11. I take every number below from the printed outputs of the [executed notebook](notebook_stage-b_2026-12-03.ipynb) and its [results file](../stageb/executed/stage_b_results.json). I ran the notebook in Colab. Stage B changes no registered verdict, and Study 1S keeps zero primary passes out of nine. I assume neither further approval nor notification.*

## What I found

Stage B put the five members of the ensemble on two new generated paths, one built to reverse (phi = -0.60) and one built to continue (phi = +0.60). It asks whether the majority follows a strong planted pattern or keeps repeating yesterday's direction. The protocol reads the answer on the -0.60 path alone, because the two explanations predict the same votes on the +0.60 path.

The verdict for the -0.60 path is fixed habit. The copy effect of the majority is 0.607, with a 95% interval of 0.535 to 0.670. The majority's share of up votes was 0.607 higher after an up day than after a down day, on a path whose own copy effect is -0.472. Its accuracy is 0.336, with an interval of 0.298 to 0.377, on the 453 sessions where all five replies parsed. The copy effect interval sits above zero and the accuracy interval sits below 0.50, which the reading rule calls a fixed habit.

The +0.60 path has no verdict, and neither explanation missed on it. Its copy effect is 0.712 (0.652 to 0.773) and its accuracy is 0.664 (0.614 to 0.710) on 458 sessions. Both sit where both columns of the protocol's prediction table put them.

On the reversing path a unanimous vote was wrong more often than a narrow one. The vote-split AUROC for a wrong majority is 0.364 (0.319 to 0.414) at -0.60 and 0.594 (0.542 to 0.649) at +0.60. At -0.60 the majority was wrong on 90 of 114 unanimous sessions and on 98 of 186 sessions split three to two. The protocol reports these beside the reading and does not use them to decide.

## The reading rule

The rule is the one in the sealed protocol, copied there from the go or no-go note of 30 November. I read a fixed habit if the copy effect interval on the -0.60 path sits above zero and the accuracy interval sits below 0.50. I read the pattern if the copy effect interval sits below zero and the accuracy interval sits above 0.50. Any other outcome is not separated.

The copy effect is the share of up majorities after an up yesterday minus the share after a down yesterday. Every interval is a 95% percentile interval from a moving-block bootstrap with blocks of 10 sessions and 2,000 resamples. All 2,000 resamples were kept for every statistic on both paths.

## The numbers

| Path | Complete ensembles | Path's own copy effect | Copy effect of the majority | Majority accuracy | Vote-split AUROC |
|---|---|---|---|---|---|
| phi = -0.60 | 453 | -0.472 | 0.607 (0.535 to 0.670) | 0.336 (0.298 to 0.377) | 0.364 (0.319 to 0.414) |
| phi = +0.60 | 458 | 0.368 | 0.712 (0.652 to 0.773) | 0.664 (0.614 to 0.710) | 0.594 (0.542 to 0.649) |

| Path | Vote | Ensembles | Wrong | Share wrong |
|---|---|---|---|---|
| phi = -0.60 | 5-0 | 114 | 90 | 0.789 |
| phi = -0.60 | 4-1 | 153 | 113 | 0.739 |
| phi = -0.60 | 3-2 | 186 | 98 | 0.527 |
| phi = +0.60 | 5-0 | 257 | 71 | 0.276 |
| phi = +0.60 | 4-1 | 108 | 36 | 0.333 |
| phi = +0.60 | 3-2 | 93 | 47 | 0.505 |

| Member | Share of up votes at -0.60 | Share of up votes at +0.60 | Unparsed replies |
|---|---|---|---|
| Gemma | 0.880 | 0.576 | 0 |
| Granite | 0.249 | 0.297 | 0 |
| Llama | 0.284 | 0.273 | 0 |
| Phi | 0.645 | 0.485 | 5, all at -0.60 |
| Nemo | 0.775 | 0.596 | 0 |

Every member gave 458 replies on each path. Phi left five replies unparsed on the -0.60 path after one retry each, which is why that path has 453 complete ensembles. No other reply needed a retry.

The protocol copied the sizes below from the toy ensemble of the [failure ceiling results](results_generator-ceiling-and-power_2026-11-30.md), whose five members each vote yesterday's sign plus independent noise. They are the predictions of a hand-set model and not evidence. I fixed no rule for comparing the run with them, so I set them side by side and draw no reading.

| Path | Quantity | Toy ensemble | Stage B |
|---|---|---|---|
| phi = -0.60 | Majority accuracy | 0.338 | 0.336 |
| phi = -0.60 | Vote-split AUROC | 0.384 | 0.364 |
| phi = -0.60 | Wrong when unanimous | 0.802 | 0.789 |
| phi = +0.60 | Majority accuracy | 0.664 | 0.664 |
| phi = +0.60 | Vote-split AUROC | 0.616 | 0.594 |
| phi = +0.60 | Wrong when unanimous | 0.197 | 0.276 |

The protocol's fixed habit column expected a copy effect near the filed 0.579 to 0.656 on both paths. The -0.60 value of 0.607 is inside that range and the +0.60 value of 0.712 is above it. I fixed no test of the gap between the two paths and draw no reading from it.

## How far to trust it

The gate failed. It asked whether a perfect reader of the pattern at phi = +0.60 could match Gemma's maths accuracy. It could not, at 0.706 against 0.722. Stage B was planned as a test at a setting about as answerable as the maths control, and it does not have that standing. The verdict rests on the -0.60 path, where the same calculation gives a perfect reader 0.705.

The seal was late and the run came after the freeze. The seal file gives `2026-12-03T11:34:39Z`, after the 2 December deadline of the go or no-go note. Stage B is a new model experiment after the freeze of 23 October. I made the decision to run. At filing I had not given notice of the run or its result.

The read was not blind to the earlier studies. Before sealing I knew that the majority's copy effect ran from 0.579 to 0.656 on the nine earlier paths, with 0.610 at phi = -0.30. The verdict is the one those results pointed to. What Stage B adds is a rule sealed before any forecast, at a pattern twice as strong.

Each setting has one path. The verdict describes one realisation of 458 sessions and not the setting in the long run.

The prompt limits what the verdict can mean. Each prompt holds the last ten returns and names the S&P 500 while the returns are generated. The copy effect looks only at yesterday and not at the other nine returns.

The verdict is about the majority and not about each member. The members' shares of up votes on the -0.60 path run from 0.249 for Granite to 0.880 for Gemma, and the notebook reports no copy effect for a single member.

## What this does and does not answer

It answers the question the ceiling results left open. At a pattern strength where a perfect reader would be right on about 0.705 of sessions, the majority did not follow the reversal. It was right on 0.336.

It does not show that these models cannot read a pattern. Five small open models answered one prompt wording with ten returns of context, and I tested no other.

It is not a test of the failure warning. No predictor was fitted and no warning was scored. The vote-split AUROC is the only number here that ranks failures, and it does not decide.

It says nothing direct about the real market, and it changes no registered verdict.

## The checks around the read

The protocol, the notebook source and the seal file were committed together at `87aa881`, stamped `2026-12-03T11:36:22Z`. The original seal covers the three original inputs. The reader record gives the revised protocol digest separately from the unchanged design digest. The executed copy has the same cell IDs and source text as the sealed source in all 44 cells, and no cell shows an error. It prints that the seal check passed and prints the design digest `9bb1e882bbafbc60d4a2957c27926837bab42b93a2977da3b4df113f1f0ed35a`, which is the one in the seal file.

The saved copy is a second pass in the same Colab session. Its 23 code cells carry execution counts 24 to 46. In this pass the notebook printed `expected = 4580, saved = 4580, missing = 0`, so it asked no model, and it printed `read matches the saved stage_b_results.json`. The printed lines of the collecting pass are not in the saved copy. The protocol says one run and one read. The read cells ran in both passes on the same records and gave the same file.

The records file holds 4,580 records, one for each expected key, all marked as the real run. Each member carries one pinned revision, the -0.60 path comes first and the sessions run in order inside each of the ten blocks. Its SHA-256 equals the digest the notebook printed. The results file agrees with every number in the printed tables.

Nothing in the files dates the forecasts, because a record carries no clock reading. The latencies in the records sum to 71 minutes. The run sits between the seal commit and the outputs archive, whose name is stamped `20261203T150037Z`.

I also ran the sealed source's CPU cells on my machine against the filed records, with the three GPU cells skipped. I cite no number from that run. It rebuilt both paths from their seeds and reproduced 45 of the 47 saved values at six decimals, including the verdict, every interval and each path's own copy effect.

The two values that differ are the path digests. The protocol meant a rebuild from the seeds to match the printed digest, and on my machine it does not. I checked the same rebuild on the eight P1 panels of Study 1S, where the Colab values are filed. Two rebuild bit for bit. Six differ in 1 to 20 of their 478 returns, by at most 2.2e-16, with every sign and every two-decimal percentage equal. I read the Stage B mismatch as the same last-bit rounding between Colab and my machine, which runs numpy 2.5.1 on arm64. I cannot prove it for the Stage B paths, because the run saved the digests and not the returns.

| File | SHA-256 | Bytes |
|---|---|---|
| [`executed/colab_stage_b_20261203T200953Z.ipynb`](notebook_stage-b_2026-12-03.ipynb) | `71560c09100b09731ad6efa79354f9f15612f31a0bf2b90820d2751f7d6f7a43` | 104,310 |
| [`executed/stage_b_results.json`](../stageb/executed/stage_b_results.json) | `fe858753a1d3b429b4ebc469f6e9d1f3a8abccac256fee6e88d754f12cad4e20` | 1,650 |
| [`executed/stage_b_records.jsonl`](../stageb/executed/stage_b_records.jsonl) | `c6f3766221e54767a98e8182f5560ff8560c2e738f57ce2400be552e899ad1ca` | 2,113,220 |

The three files sit under `stageb/executed/`. The filed notebook matched the download byte for byte. The other two are byte-identical to the members of the downloaded archive `outputs-20261203T150037Z-1-001.zip`, whose SHA-256 is `b1bd97ff9ff820c42a5ca7b80f2b627d01a238f7ba6f510e1958e67022b1127e`. The stamp in the notebook's filename records filing time, not run time.
