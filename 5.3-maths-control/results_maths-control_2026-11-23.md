# Maths positive control, 23 November 2026

**The registered primary outcome is not assessable.** The council gave a wrong majority answer on 19 of the 401 questions with a majority. I set a floor of 20 failures before the run. The vote split ranked wrong against correct majorities with an AUROC of 0.709, but its 95% interval (0.464 to 0.915) includes 0.50. With the same estimate and interval, 20 failures would have given me a partial result, not a pass. The estimate clears 0.60 but the lower limit does not clear chance.

## Where the council went wrong

I count how many of the five members fall outside the largest group giving the same answer. A split of zero means all five agreed. I keep the questions without a majority out of this table because the primary asks when a majority answer is wrong, not when the council declines to answer.

| Vote split | Majority questions | Wrong majorities | Failure rate |
|---|---|---|---|
| 0 | 195 | 5 | 0.026 |
| 1 | 125 | 2 | 0.016 |
| 2 | 81 | 12 | 0.148 |

The failure rate was highest when only three members agreed. It did not rise at every step. For the intervals I resampled whole templates rather than individual questions because instances of a template share their structure. One of the 2,000 draws gave no defined primary AUROC.

## Counting declines as failures

On all 500 questions the vote split gave an AUROC of 0.953 (95% interval 0.880 to 0.993, no undefined draws). Declines have high splits by construction. If no three members agree, the split is higher than for any majority. Counting those questions as failures rewards the score for recognising a decline. I do not read 0.953 as evidence that the split ranks wrong majority answers that well.

## Gemma's doubt before the other votes

Gemma's doubt, the negative of its mean token log-probability, gave an AUROC of 0.630 for council failure (95% interval 0.431 to 0.767). I kept all 401 majority questions because each had a finite doubt score. One draw gave no defined AUROC. Unlike the vote split, doubt is available after one member answers, but its interval includes chance.

## Accuracy and queries

I count a decline or an unreadable answer as wrong. Coverage is the share of questions the policy answers. I charge one query per member asked, not one per generation attempt.

| Policy | Accuracy on all questions | Coverage | Mean queries per question |
|---|---|---|---|
| Fixed-1 (Gemma) | 0.722 | 0.974 | 1.000 |
| Fixed-2 (return Granite) | 0.748 | 0.992 | 2.000 |
| Fixed-5 (majority) | 0.764 | 0.802 | 5.000 |
| Adaptive | 0.760 | 0.882 | 2.148 |

I set the adaptive threshold at the median Gemma doubt of 0.028 without using the answer key. All 500 scores were finite. I kept a readable Gemma answer at or below the threshold. Otherwise I asked Granite and stopped if the two agreed. If they did not, I took the full council majority or declined. Adaptive saved 57.0% of the queries against Fixed-5. Its accuracy minus Fixed-5 accuracy was −0.004 (95% interval −0.038 to +0.028). That interval allows both a loss and a gain. Fixed-2 reached 0.748 at 2.0 queries. I have no interval for its gap to adaptive. The [saved figure](executed/e21_maths_control_20261123T212008Z/maths_control_accuracy_against_queries.png) marks the registered threshold separately from the other thresholds.

## What each member contributed

Each entry is a share of the 500 questions. I count an answer as readable if I could parse it on either attempt. The loose rule takes an answer from the text when the JSON rule finds none.

| Member | Readable | Retried | Loose parse | Accuracy |
|---|---|---|---|---|
| Gemma 3 4B | 0.974 | 0.060 | 0.012 | 0.722 |
| Granite 3.3 8B | 0.992 | 0.114 | 0.022 | 0.748 |
| Llama 3.2 3B | 0.994 | 0.012 | 0.000 | 0.550 |
| Phi 3.5 Mini | 1.000 | 0.036 | 0.028 | 0.778 |
| Mistral Nemo 12B | 1.000 | 0.058 | 0.024 | 0.772 |

Gemma needed a retry on 6.0% of questions and still gave no readable answer after either attempt on 2.6% (one minus its readable share). Phi and Nemo each beat Fixed-5 on all-question accuracy. Both gave readable answers throughout. Fixed-5 got no credit when it declined, even if one of those members gave the right answer. This comparison does not say either member was more accurate on the questions with a majority.

## What the pilot selected

The [pilot decision](executed/e21_maths_control_20261123T212008Z/pilot_decision.json) records a failure rate of 0.2167. The parse rule passed and I kept `main`, not `p1`. My difficulty rule counted both wrong majorities and declines against the 10% threshold. My primary counted only wrong majorities towards the floor of 20. The pilot therefore tested the wrong quantity for deciding whether I would have enough primary failures.

## Collection and the single read

The [pilot](executed/e21_maths_control_20261123T212008Z/pilot.ipynb) and both main collection copies print `NVIDIA A100-SXM4-40GB`. Main collection took two sessions. The [first](executed/e21_maths_control_20261123T212008Z/main_partial.ipynb) records 500 questions each for Gemma, Granite, Llama and Phi before a `KeyboardInterrupt`. The [resumed session](executed/e21_maths_control_20261123T212008Z/main_resumed.ipynb) records Nemo's 500 and freezes 2,500 records. The pilot and resumed main stop at their intended `SystemExit` messages. The GPU lines identify the device at setup, not for each reply.

I recall pasting the answers hash into the protocol hash line after the freeze. My first analysis attempt stopped at the answers hash check before it wrote a claim or parsed any replies. I have no saved traceback for that attempt. The [sealed source](notebook_maths-control-before-run_2026-11-20.ipynb) checks the answers hash, creates the claim only if none exists, then loads the answers. The [saved analysis](notebook_maths-control_2026-11-23.ipynb) runs from execution count 20 to 42, with Drive already mounted. I did not start that analysis in a fresh runtime. The counts do not identify its hardware, and the analysis prints no GPU model.

The [claim](executed/e21_maths_control_20261123T212008Z/analysis_claim.json) records the read at 21:16:07 UTC on 23 November. Its protocol SHA-256, `9c0fdc69ea917176d54a4a9e2e52bd5db975a9d96a85895c9d0c7db0d05f20f5`, identifies the protocol at seal commit `448f841`. The [reader copy](protocol_maths-control_2026-11-20.md) has SHA-256 `53ca2e08d3a49d8f9de687397c110f0ec235b4fc92ab6e5c68aa04687f1d6bde`. Its answers SHA-256, `12912c8d2befc9f63c3bc6186f3348e55e92ed3db0bb8936f447fd9de0c4525b`, matches both the main freeze output and the extracted file. The evidence folder stamp dates the Drive download, not the read. I kept the raw replies outside the repository because they can quote benchmark questions.

## What this changes for the market studies

This control neither supports nor undermines my reading that next-day market direction left little for the council's signals to predict. On maths I saw too few wrong majorities to settle the registered question. Counting declines answers a different question. I leave the market verdicts unchanged. I will not rerun the control, switch to `p1` or lower the floor.
