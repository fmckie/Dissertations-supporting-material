# Exploratory protocol, adaptive querying on the frozen council

*Written 7 September 2026, after the pre-registered Gate C failed for the second time. Hashed by `hash_protocol.py` into `protocol_hash.txt` before any full-window council prediction exists. This document is post-hoc by construction and says so: it was written after a sealed gate failed, and every result it produces is reported under that label. It does not amend, reinterpret or replace `../preregistration.md` (seal `77c44451f2b5a3c3d62dcf56ef4c830d59bde474852b913dd9e604957ad441c8`), which stays the confirmatory record.*

## 1. Standing facts this protocol inherits and cannot change

- **Gate C failed and the verdict stands.** Run `20260907T151525Z` (`../gate_c_results/20260907T151525Z/gate_c_report.md`): disagreement 0.6441 against the sealed band 0.10 to 0.60, every other criterion passed. `../../Note - Gate C Provenance Audit, 7 September 2026.md` traces the band to my 30 July draft and reports, label-blind, that the failure is broad heterogeneity with a bootstrap interval containing 0.60. None of that changes the verdict. This protocol is written because the sealed gate is not the only question the data can answer, not because the gate was wrong.
- **The roster is frozen.** The first council prediction was written to disk on 7 September 2026 (preregistration line 54), so the five members are fixed as sealed, in sealed order: `gemma3-4b`, `granite33-8b`, `llama32-3b`, `phi35-mini`, `mistral-nemo-12b`, at the pinned revisions in `../config.yaml`. No member is added, removed or reordered here, and no result of this arm may be used to argue for a roster change.
- **The seal is untouched.** `preregistration.md`, `config.yaml`, `splits.json` and both data snapshots remain as hashed under `77c44451`. This protocol has its own hash and its own file; the two seals are independent and neither validates the other.
- **The splits are the sealed splits.** Train 2024-10-02 to 2025-11-04 (274 rows), calibration 2025-11-05 to 2026-03-18 (91), test 2026-03-19 to 2026-07-31 (93), from `../splits.json`. Nothing here may recut, shift or reweight them.
- **The test block is read once.** Preregistration line 85 applies to this arm in full. Every exploratory metric on the test block is computed in the same single invocation as the confirmatory metrics, from one loaded frame, so the sentence stays literally true. Before that invocation nothing in this arm may load a test-block row, label or vote.
- **Prompts, decoding and the parser are sealed.** The full-window council run uses `../04_council_run.py` with no mode flag, which reads every prompt, token budget and decoding value from the sealed `config.yaml` and parses with the sealed `council_parser.py`. This arm adds no prompt and no generation setting.

## 2. Provenance of the question

The 18 August 2026 design advice predates this protocol: the cost unit is model queries per forecast with token counts and model identity alongside (line 4); the core comparison is fixed one-, two- and five-model policies against an adaptive policy deciding when further computation is worthwhile (line 6); the adaptive policy starts with one model and uses cheap signals to accept, query a second, escalate to the full council or abstain (line 11); the first version keeps a fixed model ordering and one simple classifier (line 13); the council runs once, everything is stored, and policies replay offline (line 15). The tracker records these as D-08 to D-14, decisions I received before this protocol.

The question was not pre-registered. The sealed document names a different primary endpoint (AUROC for `majority_wrong` against persistence) and six replay policies of which "the cheapest model alone", "the full council by majority" and "reactive abstention on a vote margin" survive here as Fixed-1, Fixed-5 and a control. The rest of this arm is new and is labelled so.

## 3. Question

On a session where the first member in the fixed order has answered, do signals available at that moment identify the sessions on which querying further members would change the decision, or improve it, well enough that an adaptive policy reaches an accuracy-coverage-cost operating point that no fixed policy reaches?

## 4. Fixed query order

Position order as sealed: 1 `gemma3-4b`, 2 `granite33-8b`, 3 `llama32-3b`, 4 `phi35-mini`, 5 `mistral-nemo-12b`. Chosen because it is already sealed and was fixed on access and cutoff grounds before any vote existed; the one alternative considered, ascending parameter count (`llama32-3b`, `gemma3-4b`, `phi35-mini`, `granite33-8b`, `mistral-nemo-12b`), is declared here as the single robustness variant and is not the primary order. No third order will be tried.

## 5. Policies, all replayed offline from one stored full-window run

| Policy | Decision | Queries per forecast |
|---|---|---|
| Fixed-1 | vote of member 1 | 1 |
| Fixed-2 | members 1 and 2; if they agree, that vote; if they split, **abstain** | 2 |
| Fixed-3, Fixed-4 | majority of the first 3 or 4; a tie abstains | 3, 4 |
| Fixed-5 | council majority, `n_up >= 3` | 5 |
| Adaptive (version 1) | after each query k in 1 to 4, one L2 logistic regression reads the signals in section 6 and outputs a stop probability; stop and answer with the current majority if it exceeds the stop threshold, else query member k+1; after member 5, answer with the council majority. Abstain when the answer's confidence, as the classifier scores it, is below the abstain threshold. Both thresholds are chosen on the calibration block, once per coverage point | 1 to 5, reported as the mean |
| Control: always up | constant | 0 |
| Control: reactive abstention | run all five, abstain when the vote margin is below a calibration-chosen threshold | 5 |

Ties in Fixed-3 and Fixed-4 abstain rather than defer so that every fixed policy has a genuinely fixed cost. The abstain choice for Fixed-2 is the tracker D-05 default; the alternatives (defer to member 1, escalate to a third) are not run.

The classifier is `../referee.py`'s pipeline: standard scaler and L2 logistic regression, `C` from the sealed grid `{0.01, 0.1, 1, 10}` chosen on the calibration block, `liblinear`, seed 42. Nothing about it is new.

## 6. Signals the adaptive classifier may read after query k

- Zero-cost, from `../features.parquet`: the eight sealed tier 0 features for the session, unchanged.
- Paid, for each member j at or before k only: `vote`, `confidence`, `logprob_mean`, `logprob_min`, `entropy_first`, `n_generated`, as stored per row by the runner.
- Derived from the k votes only: the running count of up votes and whether the k votes are unanimous.

Nothing from a member beyond k. No label. No realised return, close or any function of the session's own outcome. No feature is added, dropped or transformed after this file is hashed.

## 7. Targets

- `flip_k`: the k-query decision differs from the Fixed-1 decision. Label-free.
- `benefit_k`: the k-query decision is correct and the Fixed-1 decision is wrong, minus the reverse. Uses the label; computed only inside the read-once rule.
- `worth_querying_k`: `flip_k` is true and the flip is beneficial. The training target for the stop classifier at query k is "the final council decision differs from the current k-query decision", fitted on train rows only.

The sealed `majority_wrong` target is not re-fitted, re-scored or reinterpreted by this arm.

## 8. Metrics, declared now

Per policy and per coverage point in the sealed set {1.0, 0.75, 0.50, 0.25}: accuracy on answered sessions; coverage; mean queries per forecast; input and output token counts and model identity for each query; the accuracy-coverage-cost frontier as one table and one figure. Paired accuracy difference, adaptive minus each fixed policy at matched coverage, with the moving-block bootstrap from `../referee.py` (block 10, 2000 resamples, seed 42, percentile interval). Flip rate F(k) and paired benefit of flips for k = 2 to 5, with intervals.

Leave-one-out: every metric above recomputed on each of the five four-member councils and each of the ten three-member councils, the query order held fixed and the dropped member skipped. Reported as a stability table. This is the diagnostic proposed on 6 August; it is descriptive and changes no roster.

## 9. Reading rule, fixed now

There is no scalar cutoff. The adaptive policy is reported as reaching a better operating point if, at any declared coverage point, its accuracy interval is non-inferior to Fixed-5 at the sealed margin of 0.03 while its mean queries per forecast are strictly lower, or if it reaches a coverage-accuracy point no fixed policy reaches. Otherwise the arm reports a null. Either outcome is reported in full. No threshold in this document was set by looking at the pilot votes, the pilot analyses, or any label.

## 10. Split discipline and the read-once rule, as procedure

1. The full-window council run covers all 458 usable sessions and writes `../council_log.parquet`. It is generation, not analysis, and reads no label.
2. Label-free diagnostics (F(k), pairwise and leave-one-out disagreement) may run on the whole log at any time.
3. Classifier fitting, `C` selection and both thresholds use train and calibration rows only.
4. The test block is loaded once, in one invocation that also computes the confirmatory metrics, behind an explicit `--final` flag; the script records the timestamp of that first read in its report and refuses to run twice.
5. Anything not declared in sections 4 to 9 that is later computed on the test block is reported as a third tier, "unplanned", or not reported.

## 11. What this protocol does not do

It does not decide whether the sealed Gate C criterion should be amended (that is amendment A2, awaiting a decision, tracker D-01). It does not change any tracker status. It does not run any inference; the full-window run is a separate step and needs its own filed bundle before any replay. It does not touch `../preregistration.md`, `../config.yaml`, `../splits.json`, the data snapshots or either Gate C result directory.
