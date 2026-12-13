# Study 2 exploratory results, 17 October 2026

**Exploratory, underpowered and non-confirmatory**

I report the completed read for 1 August to 15 October 2026 from the saved analysis. I retain all 53 scheduled and 53 eligible dates. I record Gate E as `not assessable in the exploratory window`, not as passed or failed.

## Saved paired results

I copy the values below exactly as saved, without rounding. I report cost as mean model queries per forecast and retain both nominal and actual queries.

| Policy | Accuracy | Coverage | Mean nominal queries | Mean actual queries |
|---|---|---|---|---|
| Fixed-1 | 0.3584905660377358 | 1.0 | 1.0 | 1.0 |
| Fixed-2 | 0.5660377358490566 | 1.0 | 2.0 | 2.0 |
| Fixed-5 | 0.37735849056603776 | 1.0 | 5.0 | 5.0 |
| Adaptive | 0.33962264150943394 | 1.0 | 2.1320754716981134 | 2.1320754716981134 |

## Saved preregistered contrasts

I retain the saved contrast names and percentile intervals. I define `B_A` as Adaptive accuracy minus Fixed-1 accuracy, following the [7 October pause-and-restart note](../study2/Pause%20and%20restart%20-%207%20October%202026.md#scientific-choices-i-must-retain). I use the saved bootstrap rather than run it again.

| Contrast | Point estimate | Saved percentile interval |
|---|---|---|
| `B_A` | -0.018867924528301886 | [-0.09433962264150944, 0.11320754716981132] |
| Adaptive minus Fixed-5 accuracy | -0.03773584905660377 | [-0.11320754716981132, 0.0] |
| Adaptive minus Fixed-5 nominal_queries | -2.8679245283018866 | [-3.3207547169811322, -2.339622641509434] |
| Adaptive minus Fixed-5 actual_queries | -2.8679245283018866 | [-3.3207547169811322, -2.339622641509434] |

I retain 2000 attempted and 2000 valid bootstrap draws for each listed contrast, with 0 invalid, 0 empty-support and 0 unknown-cost draws. The frozen `bootstrap_contrasts` code counts `np.ptp(values) == 0` separately for each draw. I report `zero_variation = 20` for Adaptive minus Fixed-5 accuracy, meaning that in 20 of the 2000 draws every resampled per-date difference was identical within that draw. I state this as a code fact only and retain 0 for the other listed contrasts. I retain the exploratory label rather than treat these intervals as a confirmatory result.

## What I take from the result

Adaptive used about 57% fewer queries than Fixed-5 in this window. I do not interpret that saving as an accuracy gain. The accuracy-difference interval, rounded here to [-0.113, 0.0], gives no evidence of an accuracy gain and cannot rule out a loss of about 11 percentage points.

I report that the interval for `B_A` spans zero. I treat Fixed-2's saved value as descriptive only, not a preregistered comparison, and keep it out of the preregistered contrast table rather than select a policy from this result.

## Post-read descriptive additions

1. After the completed read, I counted labels in the filed [outcomes.jsonl](../study2/reads/exploratory_20260801_20261015/outcomes.jsonl) and found 22 up-labelled dates, 31 down-labelled dates and 0 nulls among 53 data rows, giving an up-labelled share of 22/53, or 41.51% rounded; I added this descriptive line after the read, outside the preregistered analysis.
2. After the completed read, I used those filed label counts to calculate always-down accuracy of 31/53, or 58.49% rounded, and always-up accuracy of 22/53, or 41.51% rounded; I added these descriptive baselines after the read, outside the preregistered analysis.

I find that no policy exceeded the always-down baseline. I find that Fixed-1, Fixed-5 and Adaptive scored below both trivial baselines. I keep these post-read descriptions separate from the saved preregistered contrasts and intervals.

In this window I find no next-day directional skill in the council over the always-down baseline.

## Fixed-2 rule from frozen code

I checked the [frozen policy code](notebook_stopping-replay-before-run_2026-10-09.ipynb) rather than reconstruct forecasts from outcomes. In cell `freeze-policies`, `fixed(fetch, k)` queries `ORDER[:k]` and sets `decision = votes[-1] if k in (1, 2) else int(sum(votes) >= 3)`. The frozen order starts with `gemma3-4b` then `granite33-8b`, so Fixed-2 always returns Granite's vote at two queries, whether the two models agree or split. I state this as a code fact only, without recomputing any policy result.

## Limitations and deviations

- I have only 53 dates in this exploratory window. I keep the underpowered, non-confirmatory label and do not assess Gate E.
- I could not retrieve FRED data in Colab, so I used the [separately signed Mac fetch](../study2/authorisations/2026-10-15-step7-outcome-read.md#mac-snapshot-acquisition-amendment) at `2026-10-17T12:28:13Z` for the 15 October close. This access failure does not show that FRED deliberately blocked Colab.
- I kept the failed inputs attempt and the [signed correction of `authorised_by` to `user`](../study2/authorisations/2026-10-15-step7-outcome-read.md#input-decision-correction). The saved error alone does not show that this mismatch caused the failure.
- I kept the failed labels attempt and the [signed switch to file-based acquisition](../study2/authorisations/2026-10-15-step7-outcome-read.md#signed-amended-labels-decision). I leave the detailed access account and its uncertainties in the [authorisation note](../study2/authorisations/2026-10-15-step7-outcome-read.md#mac-snapshot-acquisition-amendment).
- I kept the failed read and my report that the reader source was missing from the Drive root. The [signed read correction](../study2/authorisations/2026-10-15-step7-outcome-read.md#read-decision-correction) records why I concluded that it stopped before replay reading, claim creation or outcome access, and authorises only one fresh attempt.
- I added diagnostic cells during the failed labels and read attempts, outside the agreed procedure. I report their output and the FRED access probes in the [authorisation notes](../study2/authorisations/2026-10-15-step7-outcome-read.md). These are my reports, not saved diagnostic or probe evidence; I have no saved read diagnostic and no longer have that runtime.

## Link to Study 1

I place this result beside the [recorded Study 1 closure](../PROJECT-TRACKER.md#3-experiments), with tier 0 AUROC 0.499 and tier 1 AUROC 0.542, both null. I do not treat Study 2's lower query use as evidence that the failure meta-predictor worked, because the questions and endpoints differ. I therefore keep Study 1's null result and Study 2's uncertain accuracy-cost trade-off distinct, without claiming that adaptive querying cannot work elsewhere.

## Evidence and access

I use the three signed and saved sources below for the result and its access history. The claim records `2026-10-17T14:18:59.300057+00:00`, after the correction signed at `2026-10-17T14:11:08Z`, and the analysis records completion at `2026-10-17T14:19:00.432224+00:00`.

| Source | SHA-256 |
|---|---|
| [Claim](../study2/reads/exploratory_20260801_20261015/claim.json) | `28eb70dd193f55c3b0900967e01bd23439f350cea58c71f578ac288384aa9a4a` |
| [Analysis](../study2/reads/exploratory_20260801_20261015/analysis.json) | `679edd665a33a65859dce448fd2d83e5e2da6417bfce7d4a29a4ad322de14338` |
| [Signed preparation and read decisions](../study2/authorisations/2026-10-15-step7-outcome-read.md) | `28d5760c3c928f73abb374e3bf2ac0430c171797045513a1b059d6ea6aabe4fe` |

I separately filed the 3,130-byte outcomes download at `2026-10-17T14:31:13.927810Z`, after checking SHA-256 `31b25b35c2415f13033f984aba082d343b91ac1b2ca7288911331f326279f13e` against the signed identity. I copied it byte for byte and used only label counts for the explicitly authorised post-read share and trivial baselines. I checked the Fixed-2 rule in the committed frozen notebook with SHA-256 `f10efac1acd4cc9b2b2e333361da48ad5c190c456daf3104231ff76046e6f2a0`, without executing it. I kept labels separate from forecasts and did not recalculate policy results or rerun the reader. I worked offline without Drive access and left snapshots, inputs and replay closed.

## Study 2 exploratory results and limits

The summary was not sent and no further approval was recorded.

I have completed the 53-date Study 2 read and label the result "Exploratory, underpowered and non-confirmatory", with Gate E not assessable. Adaptive used about 57% fewer queries than Fixed-5 at full coverage, but its accuracy-difference interval [-0.113, 0.0] gives no evidence of a gain and cannot rule out a loss of about 11 percentage points. No policy beat the always-down baseline, and the interval for Adaptive minus Fixed-1 accuracy spans zero. Fixed-2's frozen rule always uses Granite's vote alone at two queries, and I treat its result as descriptive only, not a preregistered comparison. I keep the query saving separate from Study 1's null meta-predictor result and explain the deviations in the results note.

## Tracker proposals for approval

I leave [PROJECT-TRACKER.md](../PROJECT-TRACKER.md) unchanged. I have neither approved nor applied the following proposals here.

| Row | Current record | Proposed update |
|---|---|---|
| E-10 | IN PROGRESS, with a next action still awaiting step 6 collection authority | I propose `EXPLORATORY READ COMPLETE; GATE E NOT ASSESSABLE`, supported by the filed claim and analysis in commit `417bcb1`. I would replace the pre-collection next action with reviewing the exploratory findings and preparing a summary for review, without claiming a confirmatory verdict. |
| D-06 | DECIDED, with the sealed exploratory and separate confirmatory rules | I propose adding the completed 17 October exploratory read and its non-confirmatory label to the evidence, while retaining the decision, benefit criterion, confirmation rules and read boundaries unchanged. |
| E-11 | NOT STARTED, with the experiment freeze on 23 October and E-10 as its dependency | I propose recording that the exploratory read is complete and linking its evidence, without marking the project freeze complete or changing its date. |
| Section 7 blocker row for E-09, E-10, E-11 and W-05 | The unresolved chain points back to the earlier rows | If the E-10 proposal is approved, I would reflect exploratory completion in this blocker row while keeping the project freeze and dissertation draft unfinished. |

I propose no automatic change to W-05 from this results note alone, no change to the unsent status and no new experiment or outcome-read authority. I leave the separately flagged deadline discrepancies outside these proposals.
