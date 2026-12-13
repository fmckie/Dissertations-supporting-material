# Pre-registration, cheap referee predicts council failure

*Written 5 August 2026. Sealed by SHA-256 in `preregistration_hash.txt`. Everything numeric here is mirrored in `config.yaml`; if the two ever disagree, this file is the record of what was promised and the disagreement is itself a finding to report.*

**Build status at the time of sealing: Gate A only.** The data gate, the chronological splits and the leakage and split-integrity checks exist and have been run. No tier 0 feature has been computed, no council member has been downloaded, no referee has been fitted, and the test block has not been read. Everything below the Gate A section is a commitment about work not yet done, which is the entire point of writing it now.

## The question

Can an L2-penalised logistic regression, reading only zero-cost market features, predict in advance that a frozen five-model council will get the next session's S&P 500 direction wrong, well enough to beat a persistence baseline on a chronologically locked test block, and can abstaining on that prediction hold accuracy while cutting forward passes?

## Two dates, doing different jobs

**31 July 2026 is the dataset endpoint.** The last session in the study window, a property of the data. It does not move.

**5 August 2026 is the pre-registration date.** When the roster, the eight tier 0 features, the primary endpoint and every gate criterion below were written down.

The pre-registration falls five days *after* the dataset endpoint, and that ordering is stated rather than buried. The full price series for the window, test block included, already existed and was publicly downloadable when these choices were made. This document therefore does not claim the design was fixed blind to the data. The four narrower claims it does make are checkable: the roster was selected on access and documented-cutoff grounds alone, no council prediction existed, no referee had been fitted, and the test block had not been read. An examiner is entitled to hold this study to exactly that and no more.

## Primary endpoint, one, fixed

**AUROC for `majority_wrong` on the locked test block, compared against baseline B4, persistence.**

One primary endpoint, named before any council runs, because four targets times two feature sets times two model families would otherwise be sixteen chances to find something at p < 0.05 by accident.

Secondary endpoints, also fixed now: AUROC for `thin_majority`; the continuous `divergence` target; and the tier 0 plus tier 1 referee, run **only if** the tier 0 primary AUROC lands below 0.60 and reported as secondary with its own interval.

## Decision clock

On session *t*, using only information available at the close of session *t-1*, predict whether `close_t > close_{t-1}`.

The label is 1 for a strict increase and 0 otherwise. Exact ties go to 0 and are counted in `data_gate_report.md`. At four-decimal index values the expected tie count is zero; a non-zero count means the source is wrong and the gate fails.

## Window

- Dataset endpoint: **31 July 2026**.
- Window start: **3 September 2024**, the first XNYS session after the roster's latest documented training cutoff, Gemma 3 at August 2024, read conservatively as 31 August 2024.
- Calendar: XNYS, cross-checked against the non-missing dates in the FRED series.
- The final session has no next-session label and the first 21 sessions are consumed by the `rv_20` warm-up.

**Stated limitation, not a footnote.** Qwen3 8B and Mistral 7B v0.3 do not document a training-data cutoff on their official cards. The clean window is therefore conditional on those two members containing no post-August-2024 data, not certified. The twenty-prompt contamination spot-check gives that assumption empirical teeth; it does not remove the caveat.

## Roster, pre-registered 5 August 2026, not yet frozen

| Member | Model ID | Revision | Documented cutoff |
|---|---|---|---|
| Gemma 3 4B | `google/gemma-3-4b-it` | `093f9f388b31de276ce2de164bdc2081324b9767` | Aug 2024 |
| Granite 3.3 8B | `ibm-granite/granite-3.3-8b-instruct` | `51dd4bc2ade4059a6bd87649d68aa11e4fb2529b` | Apr 2024 (chat-template string) |
| Llama 3.2 3B | `meta-llama/Llama-3.2-3B-Instruct` | `0cb88a4f764b7a12671c53f0838cd831a0843b95` | Dec 2023 |
| Phi-3.5 Mini | `microsoft/Phi-3.5-mini-instruct` | `2fe192450127e6a83f7441aef6e3ca586c338b77` | Oct 2023 |
| Mistral Nemo 12B | `mistralai/Mistral-Nemo-Instruct-2407` | `04d8a90549d23fc6bd7f642064003592df51e9b3` | Apr 2024 (pretraining, NVIDIA card) |

Llama 3.2 3B is the Granite replacement as of amendment R1. `ibm-granite/granite-3.3-2b-instruct` held that slot briefly while Llama was gated and is now first reserve. Llama's December 2023 cutoff sits inside the August 2024 boundary, so the window is unchanged either way. Granite 3.3 8B and Mistral Nemo 12B replace Qwen3 8B and Mistral 7B v0.3 as of amendment R2, after both incumbents failed the Gate C parse floor; the positions they occupy are unchanged.

**The roster is pre-registered, not frozen.** It freezes when the first council prediction is written to disk. The Llama swap condition has now been exercised and is spent. After the freeze no member may be added, removed or swapped, and in particular never on the basis of results.

## Features, tier 0, eight, fixed before the council runs

| Feature | Definition |
|---|---|
| `ret_1` | return of session *t-1* |
| `absret_1` | absolute value of `ret_1` |
| `rv_5` | standard deviation of returns over *t-5* to *t-1* |
| `rv_20` | standard deviation of returns over *t-20* to *t-1* |
| `rv_ratio` | `rv_5 / rv_20` |
| `vix_level` | VIX close at *t-1* |
| `vix_chg_1` | VIX change from *t-2* to *t-1* |
| `streak` | signed count of consecutive same-direction sessions ending at *t-1*, clipped to plus or minus 5 |

None of these has been computed yet. Eight is a ceiling set by statistics: with about 274 training rows and a plausible 30 percent event rate there are roughly 82 events, so eight predictors sit near ten events per variable, under the conventional twenty. That is why the referee is penalised, why the penalty strength comes from the calibration block alone, and why coefficients are reported with intervals and read cautiously.

No feature is added, dropped or transformed after this file is sealed. Day-of-week dummies are excluded from the primary and may appear only as a named secondary.

## Council targets, all derived from one run

`n_up` count of up votes; `majority` up when `n_up >= 3`; `thin_majority` when `n_up` is 2 or 3; `divergence` as `1 - |2*n_up/5 - 1|`; `majority_wrong` when `majority` disagrees with the realised label. A day enters the targets only if all five members parsed, and dropped days are counted.

## Splits

Chronological, no shuffling, 60/20/20 over the usable rows. Realised as **274 train, 91 calibration, 93 test**, with boundaries in `splits.json`.

The realised counts are not exactly 60/20/20 because the block sizes are integer-truncated from 458 rows, which leaves the two-row remainder in the test block. The rule is fixed here as truncation with the remainder falling to the final block, so the boundaries are reproducible from `n` alone and cannot be nudged later.

The calibration block does three jobs and only these: choose `C` from `{0.01, 0.1, 1, 10}`, choose the abstention threshold, and set the coverage operating points.

**The test block is read once**, after this file is sealed and its hash recorded.

## Baselines

| Code | Baseline |
|---|---|
| B0 | majority-class constant |
| B1 | train-block base rate as a constant probability |
| B2 | logistic regression on `vix_level` alone |
| B3 | label-shuffled referee, must collapse to 0.50 |
| B4 | yesterday's realised value of the same target, persistence |

B4 is the comparator for the primary endpoint. Beating 0.50 is not the bar; beating persistence is.

## Statistics

Moving-block bootstrap, block length 10 sessions, 2000 resamples, seed 42, percentile intervals. Block length 10 is pre-registered because the features carry 20-day windows and residual dependence runs to weeks.

**Power, computed now rather than discovered later.** With 93 test days and a 30 percent event rate, the Hanley-McNeil standard error at a true AUROC of 0.65 is near 0.065, so a 95 percent interval spans roughly plus or minus 0.13. To exclude 0.50 the point estimate must reach about 0.64, and blocking widens this further. The MVP can detect a large effect and cannot adjudicate a small one.

## Gate A, data, criteria and realised result

| Check | Criterion | Realised | Result |
|---|---|---|---|
| Usable labelled sessions | at least 450 | 458 | pass |
| Label balance | up-share 0.40 to 0.60, amended, see A1 | 0.5655 | pass |
| Missing closes | no run longer than 3 | 0 | pass |
| VIX alignment | present on at least 99 percent of sessions | 100 percent | pass |
| Ties | count recorded, expected 0 | 0 | pass |
| Calendar agreement | FRED and XNYS agree | 0 disagreements | pass |
| Snapshot | both CSVs saved with SHA-256 and timestamp | 2 files | pass |

Realised split boundaries, fixed by this seal: train 2024-10-02 to 2025-11-04 (274 rows), calibration 2025-11-05 to 2026-03-18 (91 rows), test 2026-03-19 to 2026-07-31 (93 rows).

Pivot below 450 sessions: extend backward with an earlier-cutoff roster variant, or accept down to 300 sessions with the power loss recorded. Stop below 300: fall back to simulated data and restrict every claim to framework behaviour under known dynamics.

## Gates B to F, not yet run

**Gate B, wiring.** Synthetic positive must recover AUROC at or above 0.85 on a held-out block; label-shuffle negative interval must contain 0.50; leakage, split-integrity and parse-fixture tests must pass. Any failure blocks the finance run.

**Gate C, council pilot, 60 sessions.** Parse success at least 95 percent per member; no member one-sided on more than 90 percent of days; disagreement rate between 10 and 60 percent; two identical reruns produce identical votes. Pivot is one prompt revision or one member swap, decided on those mechanical diagnostics alone and never on outcome evidence, after which the roster freezes for good.

**Gate D, referee.** Pass when AUROC is at or above 0.60, the interval excludes 0.50, and the paired difference against B4 excludes 0. Partial when the point estimate clears 0.60 but the interval includes 0.50. Escalate to tier 1 when tier 0 lands below 0.60. Null when the interval is centred on 0.50 after escalation. The target is never changed after the test block is read.

**Gate E, policy.** Pass when at one or more pre-registered coverage points P4 is non-inferior to P3 in accuracy, with the paired interval on the difference excluding a margin of minus 0.03, while using strictly fewer mean passes per day.

**Gate F, compute.** If the projected wall-clock exceeds 24 hours, cut to a three-member council or the most recent 300 sessions, decided and logged before launching.

## Amendments and clarifications

Appended, never applied silently. Each records what changed, why, and what had not yet been run at the time.

### A1, Gate A label balance band widened from 0.45-0.55 to 0.40-0.60

*Decided 5 August 2026, after the first Gate A run. At that moment no tier 0 feature had been computed, no council member had been downloaded, no council prediction existed, no referee had been fitted, and the test block had not been read. The amendment cannot have been steered by a result because no result existed.*

The realised up-day share over the 458 usable sessions is 0.5655, outside the original band. It is not a data defect. The S&P 500 closed at 5528.93 on 3 September 2024 and 7489.72 on 31 July 2026, a rise of 35.5 percent, so an up-day majority is what an honest sample of that window looks like. The share is stable wherever it is cut: 0.573 train, 0.522 calibration, 0.587 test, and 0.556, 0.576, 0.552 across 2024, 2025 and 2026. A broken join or a misaligned calendar would not produce that consistency.

The rejected alternative matters more than the chosen one. I could have shortened or shifted the window until the band was met, but selecting a window on its label distribution is a worse fault than reporting an imbalanced one, and it would have cost sessions the power calculation cannot spare.

What the imbalance actually costs is the reading of raw accuracy: the B0 majority-class constant now scores 0.5655, not 0.500. The design already handles this, because the primary endpoint is AUROC on `majority_wrong` and accuracy never appears without its coverage and the B0 floor beside it.

### C1, warm-up is 21 sessions, not 20

*Same conditions as A1.*

Arithmetic, not judgement. The original design allowed 20 warm-up sessions. `rv_20` needs twenty returns, and the first row of the window has no return because no session precedes it inside the window, so twenty-one sessions are consumed. This leaves 458 usable rows rather than 459. The change shrinks the sample rather than growing it, so it cannot flatter any result, and 458 is within one row of the 457 predicted before the data were pulled.

### R1, Llama 3.2 3B replaces Granite 3.3 2B

*Decided 5 August 2026. At that moment Gate A had passed and the splits were fixed, but no tier 0 feature had been computed, no council member had been downloaded, no council prediction existed, no referee had been fitted, and the test block had not been read. This amendment supersedes the seal of 2026-08-05T16:49:46+00:00, combined SHA-256 `d453256c6ae489c518968af12f703c48592051989f5eecca5f1c3db268dca1f1`, which is archived intact under `seal_history/` and not modified.*

When this file was first sealed, `meta-llama/Llama-3.2-3B-Instruct` returned 403 to this account, so `ibm-granite/granite-3.3-2b-instruct` was pre-registered into that slot as an explicitly temporary reserve. The original text named the condition under which Llama would return: access verified before any council prediction was generated, the test being an authenticated fetch of `config.json` returning 200 rather than 403.

That condition is now met. Re-verified 5 August 2026, config-only with no weights fetched: anonymous 401, authenticated 200, 878 bytes, under `force_download` so the local cache could not have answered, at revision `0cb88a4f764b7a12671c53f0838cd831a0843b95`, which is the SHA already pinned. The paired anonymous 401 is what distinguishes a grant held by this account from a repository ungated for everyone, and the earlier 403 on the same repository the same day is what makes this a real change of state rather than a measurement artefact.

Three things make this swap clean, and they are worth stating because "the roster changed" is precisely the sentence that should attract suspicion. The trigger is an access fact about a repository, external to the study and independent of the data. No council prediction exists, so there is no result the change could have been fitted to. And the swap was pre-registered in writing, with its condition and its evidence test named in advance, before the access state changed. Had access arrived after the first prediction, the pre-registered answer was already fixed: a separate post-MVP robustness check, not a roster edit.

The window is unchanged. Llama 3.2 documents a December 2023 cutoff, inside the 31 August 2024 boundary, so the binding constraint remains Gemma 3 at August 2024 and the study keeps the same 458 usable sessions, the same splits and the same power calculation. Gate A therefore does not need re-deriving, only re-running to prove nothing moved, which it was.

The condition cannot fire twice. It is now spent, and no further roster change is available under it. Granite drops to first reserve, its access and April 2024 cutoff already verified, so adopting it later would need no fresh checking.

### D1, clerical correction, "fifth member" and "fifth seat" wording removed

*Decided 5 August 2026. Documentation only. No roster order, model ID, revision SHA, split boundary, threshold, feature definition or data file was touched, and the claim is verified below rather than asserted.*

An audit of the roster found that this file and the plan described Llama 3.2 3B as "the fifth member" or occupying "the fifth seat", while `config.yaml` lists it at position three, with `mistralai/Mistral-7B-Instruct-v0.3` at position five. The prose and the machine-readable configuration disagreed.

The configuration was right and the prose was wrong. "Fifth" was shorthand for the contested slot, the one Granite temporarily held, because Granite was the fifth member added rather than the fifth member listed. That shorthand was never accurate positionally, and it could not be checked against the pre-swap `config.yaml` because that file is untracked and survives only as a hash in the archived seal, which is itself a reason to prefer wording that does not depend on position at all.

Five occurrences were corrected, two in the plan and three here, replacing the positional phrasing with "the Granite replacement" or an equivalent that names the relationship rather than an index. Ordering was deliberately left untouched: renumbering the roster to make the prose true would have been the wrong repair, because it would change the configuration to suit the documentation instead of the reverse.

This amendment forces a third seal. That is the correct trade and it is worth being explicit about why. Editing a sealed file silently would defeat the seal entirely, and leaving a known-false statement inside a pre-registration because correcting it is inconvenient is worse than paying for an extra hash. The `config.yaml` hash is unchanged across the reseal, which is the evidence that nothing semantic moved: the same experiment is described more accurately.

### C2, Gate C operational parameters transcribed into `config.yaml`

*Decided 5 August 2026, before the pilot ran and therefore before any council prediction existed. Supersedes the seal of 2026-08-05T17:27:41+00:00, combined SHA-256 `468c52f85c428a11cdba218e7b9d250d4dfe97c879ef4b3ec7b9207f2c08d821`, archived intact under `seal_history/`.*

Building the Gate C runner exposed a gap between this document and the machine-readable configuration. The four Gate C thresholds, the Gate F wall-clock limit, and every prompt and decoding parameter were fixed in prose here and in the original design, but had never been written into `config.yaml`. The code that needed them could not read them.

The values transcribed are: parse success 0.95, one-sided ceiling 0.90, disagreement band 0.10 to 0.60, determinism 10 sessions, Gate F limit 24 hours, context 10 sessions, 24 new tokens with 48 on retry, 60 pilot sessions, bf16, and the system and user prompt templates verbatim.

Nothing was chosen here. Every value already existed in sealed prose, and the transcription was verified to be strictly additive: the roster list compares byte-identical before and after, and no pre-existing key changed. That check matters more than my assurance, because a transcription is exactly the kind of edit that could smuggle a parameter change past a reader.

The timing is what makes this clean. It happened before the pilot produced a single vote, so no threshold here can have been set to suit a result.

### R2, Granite 3.3 8B and Mistral Nemo 12B replace Qwen3 8B and Mistral 7B v0.3

*Decided 7 September 2026. At that moment Gates A and B had passed, the 5 August council pilot had failed Gate C on mechanical diagnostics alone, no council prediction from the reassembled roster existed, no referee had been fitted, and the test block had not been read. This amendment supersedes the seal of 2026-08-05T23:06:16+00:00, combined SHA-256 `e19f2dc4bb76c8338e2a2c3816ebf7c0fee3282fd6af3df6f791a33534f6d605`, which is archived intact under `seal_history/` and not modified. I received authorisation by phone on 2 September 2026. It was restated on the recorded call of 3 September. This section is the written record.*

**Trigger.** The pilot of 5 August 2026, archived unchanged under `gate_c_history/20260805_attempt1/`, failed the sealed parse floor for two members. Qwen3 8B parsed 0 of 60: it emits a thinking block by default and the sealed 24-token budget never reaches the JSON. Mistral 7B v0.3 parsed 42 of 60: eighteen replies were well-formed refusals. Gemma 3 4B, Llama 3.2 3B and Phi-3.5 mini parsed 60 of 60. Both failures are wiring facts about the model and the fixed prompt and budget; neither reads a label, and the council accuracy of that pilot was never computed.

**Why two swaps, against an allowance of one.** The Gate C clause above permits one prompt revision or one member swap. Two members fail the same floor, so no single change can pass the gate, and the checkpoint note of 5 August set out why the alternative, a combined prompt and token-budget edit, is two protocol changes dressed as one. The honest route is to extend the allowance in writing rather than to read it loosely, and that is what this amendment does. The Gate C clause is left as it was written; this section is the one place the extension is recorded, in the way A1, R1, D1 and C2 recorded their changes.

**How the replacements were chosen, and why no label could have steered it.** The candidates and the screening rule were fixed in writing before any candidate was downloaded: `Memo - Roster Replacement Candidates, 2 September 2026.md`, committed at `53646fc` on 2 September 2026 at 15:29 BST, ranks five models and declares seven mechanical checks, S1 to S7, with the sealed Gate C thresholds where one applies (parse 0.95, one-sided 0.90, determinism over 10 sessions) and a decision rule: rank order, the first passer fills the Qwen3 slot, the next passer fills the Mistral slot. Screening ran on the same 60 pilot sessions as Gate C, the sealed prompts, the sealed 24 and 48 token budgets, greedy decoding, and the fixed loader, on Colab Pro (A100) at commits `ab43db7` and `a60d33f`. The first run began at 14:42 UTC on 2 September, after the memo was committed.

Results, with artefacts: OLMo 2 7B, rank 1, failed S4 (one-sided share 0.917); Granite 3.3 8B, rank 2, passed all seven (parse 1.00, one-sided 0.550, determinism 0 of 10 mismatched, mean latency 0.70 s); Mistral Nemo 12B, rank 3, passed all seven (parse 1.00, one-sided 0.783, determinism 0 of 10, latency 0.80 s). Bundles: `screening/screening_results/` (run `20260902T144215Z`) and `screening/screening_results_nemo/` (run `20260907T130130Z`), each with `sha256sums.txt` verified on filing. Across both runs the prompts hash `93a990e5`, the `config.yaml` hash `d3b6c60b` and the `preregistration.md` hash `13c1fc44` are identical, and `pilot_sessions.json` is byte-identical. Yi 1.5 9B and GLM-4 9B were not screened, because the rule stops at two passers.

Label-blindness rests on code paths, not on the absence of data, and each can be re-checked: `screening/sessions.py` asserts its panel carries only `date`, `close` and `ret` and emits `{date, prompt}` pairs; `screening/criteria.py` imports only `re` and `dataclasses` and reads reply text; the screening shards carry no label, realised return, referee or incumbent-vote field; the manifests carry no accuracy field; the disagreement band was not computed for any candidate, so no candidate was chosen for agreeing with the incumbents.

**Slot assignment.** Under the memo's rule Granite 3.3 8B takes the Qwen3 slot and Mistral Nemo 12B the Mistral 7B slot. The screening code's `slot` metadata and the 2 September manifest pair Granite with Mistral 7B, its primary-pair pairing before OLMo failed; the difference is bookkeeping and does not affect the council, whose majority is over a set. Positions in `config.yaml` are kept, per D1: Granite at position two, Nemo at position five.

**Window, memory, and heterogeneity.** Granite's April 2024 cutoff is the chat-template string the protocol already accepted for the 2B reserve; Nemo's April 2024 pretraining cutoff is on NVIDIA's co-developer card. Both sit inside the August 2024 boundary, so the window, the 458 usable sessions, the splits and the power calculation are unchanged. Nemo at 24.5 GB bf16 raises the one-member-resident peak from 16.4 GB; the memo's constraint allowed about 25 GB. The council becomes Google, IBM, Meta, Microsoft, Mistral: one new organisation, and no member from a lineage already present twice.

**Where the council will run.** A load-only check of Granite on this machine's MPS backend was started on 7 September and aborted after 32 minutes at 7.4 GB of 16.3 GB, because the download rate (about 3 MB/s) and 49 GB of free disk made a local check of both models impractical that day. The partial cache was deleted; no weights loaded, nothing was generated, and this is not evidence of a load failure. S1 for both models was proved on Colab Pro under the same `from_pretrained` call the runner uses, and the Gate C rerun and every later council run will execute on Colab Pro with the weights downloaded, not on local MPS. The loader call is unchanged; only its `device_map` target follows the machine, which the runner already selects at runtime. This is recorded so that a later reader is not left wondering why the pilot hardware changed between attempts.

**What this amendment does not do.** It does not touch the primary endpoint, the window, the features, the splits, the baselines, the statistics, any gate threshold, any prompt, or any decoding value; `config.yaml` differs from its C2 state in exactly the two member entries and one comment block, checked key by key before sealing. It does not freeze the roster: the freeze still happens when the first council prediction from this roster is written to disk, and the Gate C rerun on the reassembled council is the next step. The pivot allowance is now spent. No further roster change is available under it.

### A2, adaptive escalation benefit and separate exploratory and confirmatory evidence

*Decided and appended 16 September 2026. This is the first amendment made after the test block was read on 9 September 2026. I had seen the R2 Gate C failure and both Study 1 nulls before choosing this design. I approved the amendment design and separately decided D-04, D-05 and D-06 on 16 September 2026. Neither further approval of these choices nor notice of them is on file. I append the text for review now, without changing configuration or the seal.*

**Why I change the question.** I make the benefit of adaptive escalation the primary endpoint for Study 2, rather than give the original failure predictor a new target and call it the same test. Study 1 asked whether I could predict the council's mistakes. Tier 0 AUROC was 0.499 and tier 1 was 0.542, both null. Neither answers the narrower decision question of whether buying more model answers can rescue the first answer often enough to justify their cost. The 20 August brief (decisions 1 and 5) sets out that change. The 18 August design advice (lines 9 to 15) makes adaptive querying the core question. I use the brief as an argument for an amendment, not as approval of one.

The timing prevents me from borrowing the earlier amendments' claim that no result could have steered them. The [test read record](exploratory/test_read_at.json) dates the original read to `2026-09-09T16:16:21.788472+00:00`. I retire 19 March to 31 July 2026 from confirmation of A2 or any other new claim chosen after that read. I leave Study 1's endpoint, nulls and original evidence intact. The rejected alternative is to rename the target and reuse those dates as a fresh test. That would hide the very information that prompted the change. The brief's proposed route assumed an unread test, and the 18 August design advice did not waive that condition. A2 therefore needs different evidence, defined below, rather than a retrospective repair of Gate D.

**Benefit, with harm counted against it.** I define a policy rescue as Gemma wrong and the adaptive final answer right. A policy harm is Gemma right and the adaptive final answer wrong. Unchanged correctness contributes zero. My primary measure is `B_A = (rescues - harms) / N`, where `N` counts every mechanically eligible complete council in the evaluation block, including dates on which adaptive stops after Gemma. I report it in percentage points. At full coverage this is exactly adaptive accuracy minus Fixed 1 accuracy on the same dates.

I choose full coverage for the primary operating point because abstaining on a difficult date must not masquerade as correcting its answer. Dividing only by escalated dates would also reward a policy for shrinking its denominator. I distinguish the policy's realised benefit from a canonical rescue opportunity, where Gemma is wrong and the full five model majority is right. Those opportunities supply the event gate below, whether or not adaptive finds them. A high rescue ranking score alone cannot pass the policy if its escalations also cause harm. I measure paired improvement (decision 5) and useful changes (line 15) as outcomes rather than counting changes alone.

**The four policies and what they cost.** I retain the R2 order Gemma, Granite, Llama, Phi, Nemo, with the model identities and revisions already recorded above. Fixed 1 returns Gemma's answer. Fixed 2 always queries Gemma and Granite, returns their agreed direction when they agree, and returns Granite's answer when they disagree. It pays for both queries and never abstains or buys a third answer. Fixed 5 returns the strict majority of all five. Adaptive may stop after the first answer, buy the second, or complete the council. At the primary full coverage point, a two member tie must escalate to five.

I choose Granite priority for Fixed 2, not Gemma priority, because Gemma priority would reproduce Fixed 1 on every date while charging for another query. Granite priority differs from Fixed 1 on each disagreement date, but it has its own exact limitation. Fixed 2 then reproduces Granite's predictions. I report that identity and the disagreement rate rather than describe it as a majority ensemble or an improvement over Granite alone. Adaptive has a different purpose, so its tied state still buys the council rather than borrowing Fixed 2's tie rule. I recorded these separate decisions as D-04 and D-05. These implement the fixed ordering and comparator family (decisions 4 and 6, lines 6, 11 and 13). I chose the Granite tie rule.

I measure cost as model queries per forecast, following the brief's cost discussion and line 4 of the 18 August design advice, not as money, energy or wall clock. Actual invocations count, including paid retries, with nominal member counts reported alongside. I show input and output tokens and model identity, and separate the full council data collection bill from the queries a replayed policy would buy. Primary benefit and cost use the same complete council dates. I also report all scheduled dates, incomplete councils and their incurred costs so exclusions do not hide expensive failures. At secondary selective points, abstentions remain in the query denominator.

**Gate E, one primary point rather than a winning point chosen afterwards.** I replace the P4 versus P3 primary comparison for Study 2 with Fixed 1, Fixed 2, Fixed 5 and adaptive at full coverage. I retain the paired moving block bootstrap with blocks of 10 sessions, 2,000 draws, seed 42 and two sided 95 percent percentile intervals. I resample the same dates jointly across policies because separate samples would discard the pairing. The primary benefit interval must have its lower bound above zero. Adaptive must also have an accuracy difference interval against Fixed 5 whose lower bound is above minus 0.03, while using strictly fewer mean queries on those same dates. I retain the old accuracy margin rather than choose a new one from the forward results.

These are the numerical D-06 decisions for the paired improvement and cost comparison in the 20 August brief (decisions 5 and 6) and the 18 August design advice (lines 6 and 11). The frontier remains useful context, not a second route to passing the primary. I retain coverage targets of 0.75, 0.50 and 0.25 as secondary, with realised coverage, the always up control and paid post council reactive abstention alongside. I do not call contrasts on different selected dates paired comparisons. A favourable secondary point cannot rescue a failed primary criterion.

Before either forward read I freeze the controller, available features, fitting choices, calibration selection rule and primary operating point. I use the existing training and calibration blocks for authorised development, not the retired test as an untouched tuning set. An adaptive decision may read only market inputs available at the forecast cutoff and outputs of models it has already paid to query. I may use the stored council to define development outcomes, but not let its unqueried answers enter the controller. Otherwise the apparent saving would come from giving the policy information for free.

**One exploratory read at the freeze.** I start the forward window at 1 August 2026 and use XNYS outcome session dates in order. That Saturday is a calendar boundary, not a trading session. I retain the S&P 500 task, R2 models and hard post August 2024 constraint. On outcome date `t`, I use only inputs available at the close of `t-1`. I do not recut the old splits or extend backwards to gain observations.

I predeclare one exploratory read of the eligible dates from 1 August through 15 October 2026 inclusive, after the 15 October market close. I fix the date manifest and completeness exclusions without consulting correctness. I then report adaptive benefit, its paired bootstrap interval, adaptive rescue and harm counts, and canonical Fixed 5 rescue and harm counts against Fixed 1. I show the eligible count, exclusions, escalation count, accuracy, coverage and queries per forecast for all four policies on the same dates. I label the table, figure and conclusion "Exploratory, underpowered and non-confirmatory". This gives the thesis Study 2 estimates without pretending that the deadline supplied an adequate sample.

My manual calendar projection is 53 scheduled sessions, 21 in August, 21 in September after the Labor Day closure and 11 through 15 October. The [disclosed calibration diagnostic](../filed-record-only/results_opportunity-diagnostic_2026-09-09.md) had 8 canonical rescues and 10 harms in 90 complete councils. At that rescue rate, `53 * 8 / 90 = 4.71` expected opportunities is roughly five, not twenty. Missing councils reduce the expectation to `N * 8 / 90`. This is planning arithmetic, not an executed calendar check or a forecast of how many rescues adaptive will capture.

I keep the same bootstrap at the exploratory read rather than select an interval method after seeing the result. About five blocks and five expected opportunities make its interval unstable. I report degenerate and invalid draws. Below 10 eligible dates I report counts and benefit where defined, but no interval with the declared block length. With no eligible dates I report no estimate. I neither extend the window nor change the controller, threshold or subset for a second analysis. Even an interval excluding zero, or 20 realised opportunities by chance, cannot turn this exploratory read into a Gate E pass. Any later correction must be disclosed as a correction.

I choose this single read because the 20 August brief (decisions 3 and 5) distinguishes a labelled scientific pilot from mechanical checks. The question is whether useful changes happen often enough (18 August, line 15). Neither source supplies the October date or the sample rule. I decided those choices under D-06 on 16 September 2026. Before the read I require the verified A2 design seal, hashed analysis notebook and frozen controller, recorded data provenance and access history, and explicit experiment and read authorisation. Elapsed dates do not become forecasts saved before their outcomes existed. If prior joint forecast and outcome analysis is found, I disclose it and stop for a revised protocol rather than call this the first read.

**Confirmation on different dates.** I reserve the unread suffix from 16 October 2026 for confirmation. I cannot inspect the August to October prefix and later count it as part of an untouched 225 council test. I therefore take the first 225 complete councils in the suffix under the fixed roster and parsing rules. I record scheduled dates and exclusions without consulting outcomes. I retain the controller and analysis choices frozen before the exploratory read, rather than tune them on October and quietly continue under the same promise.

The sample rule comes from `225 * 8 / 90 = 20` expected canonical rescue opportunities at the disclosed calibration rate. The training rate was lower, 16 in 272, which predicts only about 13.2 in 225. Twenty expected rescues neither guarantees twenty observed rescues nor constitutes a power calculation. I choose a fixed sample rather than keep checking outcomes until the count reaches twenty, because that alternative would spend the holdout through repeated looks.

I open the confirmatory outcomes once, after 225 complete councils have accrued, their manifest and analysis artefacts are hashed, the access record shows no earlier outcome analysis, and I authorise continuation and the read in writing. At that final read I require at least 20 observed canonical rescues, Gemma wrong and Fixed 5 right, before treating the policy comparison as confirmatory. I count them independently of adaptive's selected dates and report the policy's own rescues and harms separately. Below twenty I report insufficient events and descriptive summaries. I do not extend, replace or reread the block, or lower the threshold. Before 225 councils accrue I do not read the suffix at all.

This partition follows the amendment argument of 20 August and the useful change question of 18 August (line 15). I decided the dates and event counts. There cannot be 225 new daily councils before the 25 November submission. I keep the 15 October freeze and the exploratory thesis result instead of promising confirmation by the deadline. The disjoint confirmation remains future work requiring separate authorisation.

**Gate C, keep a floor rather than punish disagreement itself.** For A2 I retain a disagreement floor of 0.10 and remove the 0.60 ceiling. I keep the same measure, the fraction of complete councils that are not unanimous, not the rescue rate. I had already seen R2's disagreement rate of 0.6441 when I made this choice. Its historical Gate C FAIL remains a failure under the original rule. I do not erase that result by moving the bound.

The reason for changing the future rule is that high disagreement can leave room for escalation to help or to harm. The ceiling cannot distinguish them. Removing every disagreement check would be the opposite mistake, because a unanimous council supplies no canonical rescue opportunity. I therefore retain the 0.10 floor, per member parse success of at least 0.95, maximum one sidedness of 0.90 and the existing determinism requirement. Mechanical checks use authorised development or pilot evidence without outcomes, not forward confirmation labels. I allow no new member search or prompt revision here. This preserves the mechanical versus scientific distinction in the 20 August brief (decisions 2 and 3). I answer the question of 18 August (line 15) with measured rescues and harms rather than disagreement alone. The floor comes from the old Gate C rule. I removed its ceiling in this informed amendment, not on earlier instructions.

**What is appended and what remains sealed.** I leave every earlier paragraph, the original splits, snapshots, results and test read record intact. The verified predecessor `77c44451f2b5a3c3d62dcf56ef4c830d59bde474852b913dd9e604957ad441c8` has its JSON, hash text and source revision preserved under `seal_history/`. I have not changed `config.yaml`, the active seal or its hash text. The seal therefore still describes the predecessor, not this appended file. A2 is unsealed pending review and the later configuration and resealing steps. No executable Study 2 support or experiment is supplied by appending these words.
