# Stage B go or no-go rule, fixed before the ceiling run, 30 November 2026

*Filed 30 November 2026, before the Colab run of the [ceiling notebook](../Analysis/colab_failure_ceiling_and_power.ipynb), which I call Stage A. Stage B is a new ensemble run on two fresh synthetic paths, at phi = +0.60 and phi = -0.60. This note fixes the rule that lets Stage B go ahead and the predictions it would test. It authorises no run, seals nothing and changes no notebook or tracker row. I assume neither further approval nor notification.*

[Back to Planning](MAP.md) | [Project map](../MAP.md)

## The rule

Stage B goes ahead only if the optimal direction accuracy at phi = +0.60 is at or above 0.722. That is the most any forecaster could score on the path in the long run. I read it from the `optimal_accuracy` column on the `phi = +0.60` row of the first ceilings table in the executed Colab copy, at the three decimals it prints. A printed 0.722 or more is a go, and 0.721 or less is a no-go. I run the notebook unchanged from commit `43602f8`, with SHA-256 `ad29093a39f89de4eff3e6f9b92c9b4c9168d4b644ce90988bff06d60425778a`.

## Why 0.722

The threshold is Gemma's accuracy on the 500 maths questions in the [E-21 results note](../5.3-maths-control/results_maths-control_2026-11-23.md). I ran the maths control because each question has one right answer, so Stage B should test the market task at a setting about as answerable. I ask that a perfect reader of the pattern could at least match Gemma, the first member in the query order.

The five members scored 0.550 to 0.778. I reject Llama's 0.550 because settings I have already run clear it. The [Study 1S pre-registration](protocol_generated-returns_2026-10-07.md) gives best direction accuracies of 0.551 at phi = +0.15 and 0.598 at both signs of 0.30. I reject Phi 3.5 Mini's 0.778 because it asks the path to be as answerable as maths was for the strongest member. I allow no margin below 0.722, because a margin would be a second number chosen today.

The comparison is not like for like. One side is a best possible accuracy and the other is what one model did score, so a go does not mean the ensemble will reach 0.722.

## What I knew when I fixed this

I fix the rule before the filed run, but it is not blind. The quantity follows from the generator's equations. The session that proposed the threshold had also run the notebook once on a local machine, in a scratch folder outside the repository, and that run printed the value. The session reported the copy-ensemble ceilings and the toy ensemble's vote-split scores from that run to me. It did not report this value. I leave every value from that run out of this note.

The Colab run therefore confirms a fixed quantity. This note protects the threshold, which I do not move after the run. If the rule gives a no-go, I do not switch to a stronger setting to pass it. A stronger setting is a new design and needs its own dated decision.

## What Stage B asks, after E-19

The [stored-output checks](results_stored-output-checks_2026-10-22.md) (E-19) found that the ensemble majority leans towards repeating yesterday's move by about the same amount on every P0 and P1 path. Its copy effect, the probability of an up vote after an up day minus the probability after a down day, ran from 0.579 to 0.656 with no order by phi. At phi = -0.30 it was 0.610 on a path whose own copy effect was -0.190.

Two explanations fit that. Under the first, the ensemble reads the pattern in the returns it is shown. Under the second, it follows a fixed habit of repeating yesterday. At phi = +0.60 copying fits the pattern, so both predict the same result. At phi = -0.60 copying is wrong, so they predict opposite results, and that path decides. The phi = -0.30 path could not decide it. The majority scored 0.450 there against 0.410 for yesterday's sign, and the [E-22 results note](results_simple-baselines_2026-11-26.md) reported that its figure could not separate the two.

| Quantity | Path | If the ensemble reads the pattern | If the ensemble follows a fixed habit |
|---|---|---|---|
| Copy effect of the majority | phi = +0.60 | Above zero | Above zero, near the filed 0.579 to 0.656 |
| Copy effect of the majority | phi = -0.60 | Below zero | Above zero, near the filed 0.579 to 0.656 |
| Majority accuracy | phi = +0.60 | Above 0.50 | Above 0.50 |
| Majority accuracy | phi = -0.60 | Above 0.50 | Below 0.50 |
| Vote split against a wrong majority, as an AUROC | phi = +0.60 | Above 0.50 | Above 0.50 |
| Vote split against a wrong majority, as an AUROC | phi = -0.60 | Above 0.50 | Below 0.50 |

I read the -0.60 path on its copy effect and its majority accuracy, with 95% intervals. I read a fixed habit if the copy effect interval sits above zero and the accuracy interval sits below 0.50. I read the pattern if the copy effect interval sits below zero and the accuracy interval sits above 0.50. Any other outcome I report as not separated. The Stage B protocol fixes the interval method and seed at sealing.

The vote split is the project's own warning signal. Under the habit, I expect a unanimous ensemble at phi = -0.60 to be wrong more often than a split one, which is the break I am looking for. I report the vote-split rows beside the reading and do not use them to decide, because their predictions rest on the toy ensemble in the ceiling notebook, whose members err independently. I copy the toy's sizes into the Stage B protocol from the filed Colab copy, not from the scratch run.

## The decision Stage B still needs

A go from the rule is not a decision to run. Stage B is a new model experiment after the experiment freeze of 23 October 2026, which tracker row E-11 records. It needs my explicit decision, recorded at the time and dated, before I generate any path. This note is not that decision.

If the Stage B protocol is not sealed by the end of 2 December 2026, Stage B does not run. It becomes Future Work in the paper, with the predictions above stated as they stand. A no-go from the rule sends it there in the same way. I reject letting the seal date slip, because the final paper is due on 15 December 2026.

## Verdict, added 30 November 2026

I add this after the Colab run of the same day. The executed copy prints 0.706 for the optimal direction accuracy at phi = +0.60. The rule above reads a printed 0.721 or less as a no-go, so the verdict is no-go. Stage B does not run. It becomes Future Work in the paper, with the predictions in the table above stated as they stand. I do not move the threshold, and I propose no other setting. The [results note](results_generator-ceiling-and-power_2026-11-30.md) holds the receipts. The sections above stay as I filed them before the run.
