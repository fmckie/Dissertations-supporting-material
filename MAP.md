# Map of the supporting material

**Reader edition, 11 December 2026.** The saved outputs belong to the original runs. The reader copies include edits to prose and input checks.

## Guides

- `README.md`: Where to find the results and which records I left out.
- `MAP.md`: The file list and the table of original names.

## How to read a folder and file name

I named each study folder after the section it supports. For example, I keep the files for Section 5.2 in `5.2-real-returns`.

In most file names I separate the file type, analysis and date with underscores. The narrow-vote notebook is one example.

`5.2-real-returns/notebook_narrow-vote-test_2026-12-03.ipynb`

- `5.2-real-returns` is the folder: this file supports Section 5.2 of the paper.
- `notebook` is the kind of file: code and, in this case, printed results.
- `narrow-vote-test` is the analysis it belongs to.
- `2026-12-03` is the date of this run. Some results notes record the filing time rather than the run time.

The written results for the same analysis are in `results_narrow-vote-test_2026-12-03.md`, in the same folder. A notebook and its results note share the same analysis name and date, so the two can be read side by side. The one exception is the vote-split notebook in `5.1-generated-returns`, whose results are written up in `5.2-real-returns/results_vote-split_2026-10-29.md`.

Three names differ. The real-returns protocol carries two dates, the date it was registered and the date it was amended. The images of Figures D3 and D4 carry no date.

The kinds of file are:

| Name starts with | What it is |
|---|---|
| `protocol` | The written rules for a test or analysis |
| `seal` | Original hashes or checks for the reader copies |
| `notebook` | Code and, where available, saved results |
| `results` | The results of an analysis: a written note, or in one case a file of numbers |
| `data` | Stored replies, generated paths, stopping decisions, and the record of where the price files came from |
| `figure` | An image used in the paper |
| `settings` | Prompts, model settings and date splits |

A notebook marked `-before-run` has no results. These three notebooks are unchanged. Elsewhere, “executed” describes the original run whose output is shown, not a run of the edited copy. Protocol and seal dates refer to the original records.

## `5.1-generated-returns/`

Supports Section 5.1: the generated-returns study (its protocol, seal, the 14 generated paths and the main analysis), the later checks reported in that section, and Stage B.

- `protocol_generated-returns_2026-10-07.md`: Reader copy of the protocol fixed on 7 October 2026: path settings, primary comparison and pass rule.
- `seal_generated-returns_2026-10-07.json`: Reader hashes for the protocol, generator notebook and calendar. The original seal preceded path generation.
- `notebook_path-generation_2026-10-07.ipynb`: Reader copy with the original output from generating the 14 paths.
- `data_generated-paths_2026-10-07.zip`: The 14 original paths with a revised protocol, hash record and manifest. The generator notebook and calendar are unchanged.
- `notebook_main-analysis-random-walk-only_2026-10-08.ipynb`: First run of the main analysis, on the random walk control path alone.
- `notebook_main-analysis_2026-10-18.ipynb`: Executed main analysis on all 14 paths: the warning scores before any reply and after Gemma's reply, and the majority's accuracy.
- `results_main-analysis_2026-10-18.md`: Results note for the main analysis. No generated primary comparison passed.
- `notebook_generator-ceiling-and-power_2026-11-30.ipynb`: Executed calculation of the best warning score any predictor could reach on each path, and of the chance that a test block would detect it.
- `results_generator-ceiling-and-power_2026-11-30.md`: Results note. Neither generator ceiling reached the threshold.
- `notebook_stored-output-checks_2026-10-22.ipynb`: Executed checks on the stored forecasts: whether the majority copies yesterday's direction on the generated paths, on real returns and on the later dates.
- `results_stored-output-checks_2026-10-22.md`: Results note for those checks. The majority favoured yesterday's direction whatever the path did.
- `notebook_simple-baselines_2026-11-26.ipynb`: Executed comparison of the majority with yesterday's sign and two fitted forecasters, on all 16 return series.
- `results_simple-baselines_2026-11-26.md`: Results note. No paired interval favoured the majority over yesterday's sign.
- `notebook_vote-split-generated-returns_2026-10-29.ipynb`: Executed vote-split score for a wrong majority on each generated path. Its results are written up in `5.2-real-returns/results_vote-split_2026-10-29.md`.
- `protocol_stage-b-go-or-no-go-rule_2026-11-30.md`: The go or no-go rule for Stage B, fixed on 30 November 2026, with the failed check added the same day.
- `protocol_stage-b_2026-12-03.md`: Reader copy of the Stage B protocol fixed on 3 December 2026 before any Stage B forecast.
- `seal_stage-b_2026-12-03.json`: Reader checks for the Stage B protocol, notebook and calendar. The record retains the failed check and the late seal.
- `notebook_stage-b-before-run_2026-12-03.ipynb`: Stage B notebook as sealed on 3 December 2026. It holds the two path settings and the seeds.
- `notebook_stage-b_2026-12-03.ipynb`: Executed Stage B run on the two stronger lag-one paths.
- `results_stage-b_2026-12-03.md`: Results note. The majority favoured yesterday's direction on the Stage B reversal path.

## `5.2-real-returns/`

Supports Section 5.2: the real-returns test (its registration and seals, the pilot check and the September test report), the test after Gemma's reply, the vote split and the narrow-vote test.

- `protocol_real-returns_registered-2026-08-05_amended-2026-09-18.md`: Reader copy of the 5 August registration with the amendments sealed by 18 September 2026, including the stopping rule in Section 5.4.
- `seal_real-returns_2026-09-18.json`: Reader hashes for the registration, settings and date splits, with the two original price hashes. The date refers to the original seal.
- `protocol_exploratory-test_2026-09-07.md`: Protocol written on 7 September 2026, after the pilot check failed, for the exploratory test on the first-window votes.
- `notebook_pilot-check_2026-09-07.ipynb`: Executed pilot check on 60 sessions. The disagreement rate fell outside the registered band.
- `results_pilot-check_2026-09-07.md`: Report of the same pilot check: the verdict and the value for each criterion.
- `results_test-report_2026-09-09.md`: Report of the 9 September 2026 test on the 93 test dates: the majority error warning before any reply, and the September policy replay.
- `results_test-report_2026-09-09.json`: The numbers behind that report.
- `notebook_warning-after-gemma-reply_2026-09-16.ipynb`: Executed test of the majority error warning after adding Gemma's reply.
- `notebook_vote-split_2026-10-29.ipynb`: Executed vote-split score for a wrong majority on real returns.
- `results_vote-split_2026-10-29.md`: Results note for the vote split, on real returns and on the generated paths.
- `notebook_narrow-vote-test_2026-12-03.ipynb`: Executed narrow-vote test: whether prior-close inputs rank the dates on which the vote splits three to two.
- `results_narrow-vote-test_2026-12-03.md`: Results note for the narrow-vote test.

### `5.2-real-returns/earlier-seals/`

Holds the three earlier seals of the real-returns registration, kept together as a run.

- `seal_real-returns_2026-08-05-1649.json`: First seal, 5 August 2026 at 16:49 UTC. It hashes earlier versions of the registration and settings, which are not included.
- `seal_real-returns_2026-08-05-2306.json`: Later seal of the same day, 23:06 UTC.
- `seal_real-returns_2026-09-07-1441.json`: Seal of 7 September 2026 at 14:41 UTC, after two members were replaced.

## `5.3-maths-control/`

Supports Section 5.3: the maths control (its protocol, notebook and results) and the two reply-signal analyses.

- `protocol_maths-control_2026-11-20.md`: Reader copy of the protocol recorded in the tracker on 20 November 2026. Line 3 still reads “Draft, 12 November 2026. UNSEALED”.
- `notebook_maths-control-before-run_2026-11-20.ipynb`: Maths control notebook as fixed on 20 November 2026. It holds the prompt and the settings.
- `notebook_maths-control_2026-11-23.ipynb`: Executed maths control analysis: the majority test and the maths stopping replay.
- `results_maths-control_2026-11-23.md`: Results note. Too few maths majorities were wrong to assess the majority test. It also reports the maths replay that Section 5.4 uses.
- `notebook_reply-signals-maths_2026-11-27.ipynb`: Executed analysis of each member's reply signals against its own wrong maths answers. It also draws Figure D5.
- `results_reply-signals-maths_2026-11-27.md`: Results note. Reply signals ranked members' own maths errors for all five members.
- `notebook_reply-signals-real-returns_2026-11-27.ipynb`: The same analysis run on the real-returns votes, as the comparison Section 5.3 reports.
- `results_reply-signals-real-returns_2026-11-27.md`: Results note. Combined reply signals ranked members' own errors on real returns for three members.

## `5.4-stopping/`

The folder holds the stopping policy's fit, frozen specification, decisions and replay on the later dates, and the two correction-target analyses. Table A1 also lists the shared-error analysis under Section 5.4. Section 6 discusses the result.

- `notebook_stopping-policy-fit_2026-10-01.ipynb`: Executed fit of the stopping policy on the training and calibration dates. It prints the threshold.
- `protocol_stopping-frozen-specification_2026-10-09.md`: Reader copy of the policy and analysis specification frozen on 9 October 2026 before forecasts for the later dates.
- `notebook_stopping-replay-before-run_2026-10-09.ipynb`: Stopping replay notebook as frozen on 9 October 2026.
- `seal_stopping-hash-list_2026-10-09.txt`: Reader hashes, 11 December 2026, for the edited specification and the unchanged frozen notebook, with the four original entries for omitted files.
- `data_stopping-decisions_2026-08-01-to-2026-10-15.json`: Each policy's decision on each of the 53 later dates. The dates in the file name give the window under review.
- `notebook_stopping-replay_2026-10-17.ipynb`: Executed read of the stopping replay on the 53 later dates.
- `results_stopping-replay_2026-10-17.md`: Results note. Stopping saved calls at full coverage, and accuracy within the margin stayed unresolved.
- `notebook_correction-target-real-returns_2026-11-30.ipynb`: Executed comparison, on real returns, of training the policy on corrections against training it on changes.
- `results_correction-target-real-returns_2026-11-30.md`: Results note. Training on corrections did not establish a more accurate policy on real returns.
- `notebook_correction-target-maths_2026-11-30.ipynb`: The same comparison on the maths replies.
- `results_correction-target-maths_2026-11-30.md`: Results note. Training on corrections did not establish a more accurate maths policy.

- `notebook_shared-errors_2026-10-20.ipynb`: Executed analysis of the errors members share, on the generated paths and on the 53 later dates.
- `results_shared-errors_2026-10-20.md`: Results note: pairwise error correlations and the dates on which all five members were wrong.

## `appendix-only/`

Holds the one analysis that Table A1 marks "Appendix only", which sets stated confidence against accuracy.

- `notebook_stated-confidence-calibration_2026-11-03.ipynb`: Executed comparison of each member's stated confidence with its accuracy on the real-returns votes.
- `results_stated-confidence-calibration_2026-11-03.md`: Results note. Mean stated confidence exceeded accuracy.

## `filed-record-only/`

Holds the analyses that Table A1 marks "Filed record only": the checks on the generated volatility and regime paths, and the two development checks of 9 September 2026.

- `notebook_volatility-and-regime-path-checks_2026-10-20.ipynb`: Executed checks on the generated volatility and regime paths.
- `results_volatility-and-regime-path-checks_2026-10-20.md`: Results note for those checks.
- `results_opportunity-diagnostic_2026-09-09.md`: Development check of 9 September 2026: how often calling all five members corrects or harms the first answer.
- `results_recognisability-diagnostic_2026-09-09.md`: Development check of 9 September 2026: whether the dates of those corrections can be ranked in advance.

## `figures/`

Holds the paper's eight figure images, named by figure number, and the three notebooks that draw five of them.

- `notebook_figure-1_2026-12-08.ipynb`: Executed notebook that draws Figure 1.
- `figure_1-warning-before-any-reply_2026-12-08.png`: Figure 1. Scores for a wrong majority before any reply.
- `notebook_figures-c1-d1-d2_2026-12-04.ipynb`: Executed notebook that draws Figures C1, D1 and D2.
- `figure_c1-copy-effect_2026-12-04.png`: Figure C1. Copy effect of the majority and of each path.
- `notebook_figure-2_2026-12-08.ipynb`: Executed notebook that draws Figure 2.
- `figure_2-accuracy-and-calls_2026-12-08.png`: Figure 2. Accuracy and calls on the 53 later dates.
- `figure_d1-majority-accuracy-generated-returns_2026-12-04.png`: Figure D1. Majority direction accuracy on each generated path.
- `figure_d2-member-error-correlations_2026-12-04.png`: Figure D2. Correlations between members' errors.
- `figure_d3-warning-before-and-after-gemma-reply.png`: Figure D3. Scores for a wrong majority before any reply and after Gemma's reply. Image only.
- `figure_d4-error-ranking-by-lag-one-dependence.png`: Figure D4. Error ranking on generated returns by lag-one dependence. Image only.
- `figure_d5-maths-reply-signals_2026-11-27.png`: Figure D5. Score of each reply signal against a member's own wrong maths answers. Saved by the reply-signals run of 27 November 2026.

## `shared/`

Holds the files that several sections use: the settings, the date splits, the price file sources and the vote logs.

- `settings_prompts-and-members_amended-2026-09-18.yaml`: Reader copy of the 18 September settings. A comment changed. The prompts, member versions, split fractions and thresholds are unchanged.
- `settings_date-splits_2026-08-05.json`: The training, calibration and test date ranges. Unchanged since the first seal of 5 August 2026.
- `data_price-file-sources_2026-08-05.json`: Source link, download time, size and hash of the S&P 500 and VIX files, which are not included because I do not have permission to redistribute them.
- `data_votes-later-window_2026-10-15.jsonl`: All five members' replies and reply signals on the 53 later dates, 3 August to 15 October 2026.

### `shared/votes-first-window/`

Holds the five first-window vote logs, one per member.

- `data_votes-first-window-gemma_2026-09-07.jsonl`: Gemma (gemma3-4b): its reply and reply signals on each of the 458 first-window dates, 2 October 2024 to 31 July 2026.
- `data_votes-first-window-granite_2026-09-07.jsonl`: Granite (granite33-8b): its reply and reply signals on each of the 458 first-window dates, 2 October 2024 to 31 July 2026.
- `data_votes-first-window-llama_2026-09-07.jsonl`: Llama (llama32-3b): its reply and reply signals on each of the 458 first-window dates, 2 October 2024 to 31 July 2026.
- `data_votes-first-window-nemo_2026-09-07.jsonl`: Nemo (mistral-nemo-12b): its reply and reply signals on each of the 458 first-window dates, 2 October 2024 to 31 July 2026.
- `data_votes-first-window-phi_2026-09-07.jsonl`: Phi (phi35-mini): its reply and reply signals on each of the 458 first-window dates, 2 October 2024 to 31 July 2026.

## Original file names

I give the full working path for each file because different folders sometimes held files with the same name. The second column gives the name I use here. Some files have changed as well as moved.

| Original path | Path in this repository |
|---|---|
| `Analysis/executed/colab_disagreement_endpoints_20261203T164323Z.ipynb` | `5.2-real-returns/notebook_narrow-vote-test_2026-12-03.ipynb` |
| `Analysis/executed/colab_failure_ceiling_and_power_20261130T193134Z.ipynb` | `5.1-generated-returns/notebook_generator-ceiling-and-power_2026-11-30.ipynb` |
| `Analysis/executed/colab_input_breakdown_20261127T164326Z.ipynb` | `5.3-maths-control/notebook_reply-signals-maths_2026-11-27.ipynb` |
| `Analysis/executed/colab_input_breakdown_market_20261127T185649Z.ipynb` | `5.3-maths-control/notebook_reply-signals-real-returns_2026-11-27.ipynb` |
| `Analysis/executed/colab_posthoc_calibration_20261103T122716Z.ipynb` | `appendix-only/notebook_stated-confidence-calibration_2026-11-03.ipynb` |
| `Analysis/executed/colab_querying_target_20261130T180710Z.ipynb` | `5.4-stopping/notebook_correction-target-maths_2026-11-30.ipynb` |
| `Analysis/executed/colab_querying_target_market_20261130T165951Z.ipynb` | `5.4-stopping/notebook_correction-target-real-returns_2026-11-30.ipynb` |
| `Analysis/executed/colab_simple_baselines_20261126T153238Z.ipynb` | `5.1-generated-returns/notebook_simple-baselines_2026-11-26.ipynb` |
| `Analysis/executed/colab_stored_output_checks_20261022T150832Z.ipynb` | `5.1-generated-returns/notebook_stored-output-checks_2026-10-22.ipynb` |
| `Analysis/executed/e21_maths_control_20261123T212008Z/analysis.ipynb` | `5.3-maths-control/notebook_maths-control_2026-11-23.ipynb` |
| `Analysis/executed/input_breakdown_single_inputs.png` | `figures/figure_d5-maths-reply-signals_2026-11-27.png` |
| `Analysis/Results - Disagreement Endpoint, 3 December 2026.md` | `5.2-real-returns/results_narrow-vote-test_2026-12-03.md` |
| `Analysis/Results - Exploratory Vote-Split, 29 October 2026.md` | `5.2-real-returns/results_vote-split_2026-10-29.md` |
| `Analysis/Results - Failure Ceiling and Power, 30 November 2026.md` | `5.1-generated-returns/results_generator-ceiling-and-power_2026-11-30.md` |
| `Analysis/Results - Failure-Predictor Input Breakdown on Real Returns, 27 November 2026.md` | `5.3-maths-control/results_reply-signals-real-returns_2026-11-27.md` |
| `Analysis/Results - Failure-Predictor Input Breakdown, 27 November 2026.md` | `5.3-maths-control/results_reply-signals-maths_2026-11-27.md` |
| `Analysis/Results - Maths Positive Control, 23 November 2026.md` | `5.3-maths-control/results_maths-control_2026-11-23.md` |
| `Analysis/Results - Post hoc Calibration, 3 November 2026.md` | `appendix-only/results_stated-confidence-calibration_2026-11-03.md` |
| `Analysis/Results - Querying Target on Real Returns, 30 November 2026.md` | `5.4-stopping/results_correction-target-real-returns_2026-11-30.md` |
| `Analysis/Results - Querying Target on the Maths Replies, 30 November 2026.md` | `5.4-stopping/results_correction-target-maths_2026-11-30.md` |
| `Analysis/Results - Shared-error Ceiling, 20 October 2026.md` | `5.4-stopping/results_shared-errors_2026-10-20.md` |
| `Analysis/Results - Simple Baselines, 26 November 2026.md` | `5.1-generated-returns/results_simple-baselines_2026-11-26.md` |
| `Analysis/Results - Stage B, Stronger Lag-One Paths, 3 December 2026.md` | `5.1-generated-returns/results_stage-b_2026-12-03.md` |
| `Analysis/Results - Stored-Output Checks, 22 October 2026.md` | `5.1-generated-returns/results_stored-output-checks_2026-10-22.md` |
| `Analysis/Results - Study 1S Deferred P2 and P3 Diagnostics, 20 October 2026.md` | `filed-record-only/results_volatility-and-regime-path-checks_2026-10-20.md` |
| `Analysis/Results - Study 1S Main Read, 18 October 2026.md` | `5.1-generated-returns/results_main-analysis_2026-10-18.md` |
| `Analysis/Results - Study 2 Exploratory Read, 17 October 2026.md` | `5.4-stopping/results_stopping-replay_2026-10-17.md` |
| `colab_maths_control.ipynb` | `5.3-maths-control/notebook_maths-control-before-run_2026-11-20.ipynb` |
| `colab_stage_b.ipynb` | `5.1-generated-returns/notebook_stage-b-before-run_2026-12-03.ipynb` |
| `mvp/colab_study1_vote_split_exploratory.ipynb` | `5.2-real-returns/notebook_vote-split_2026-10-29.ipynb` |
| `mvp/config.yaml` | `shared/settings_prompts-and-members_amended-2026-09-18.yaml` |
| `mvp/council_full_results/20260907T202302Z/runs/gemma3-4b.jsonl` | `shared/votes-first-window/data_votes-first-window-gemma_2026-09-07.jsonl` |
| `mvp/council_full_results/20260907T202302Z/runs/granite33-8b.jsonl` | `shared/votes-first-window/data_votes-first-window-granite_2026-09-07.jsonl` |
| `mvp/council_full_results/20260907T202302Z/runs/llama32-3b.jsonl` | `shared/votes-first-window/data_votes-first-window-llama_2026-09-07.jsonl` |
| `mvp/council_full_results/20260907T202302Z/runs/mistral-nemo-12b.jsonl` | `shared/votes-first-window/data_votes-first-window-nemo_2026-09-07.jsonl` |
| `mvp/council_full_results/20260907T202302Z/runs/phi35-mini.jsonl` | `shared/votes-first-window/data_votes-first-window-phi_2026-09-07.jsonl` |
| `mvp/data_snapshot/snapshot_meta.json` | `shared/data_price-file-sources_2026-08-05.json` |
| `mvp/executed/colab_gate_c_20260907T151525Z.ipynb` | `5.2-real-returns/notebook_pilot-check_2026-09-07.ipynb` |
| `mvp/executed/colab_study1s_analysis_all_paths_20261018T210259Z.ipynb` | `5.1-generated-returns/notebook_main-analysis_2026-10-18.ipynb` |
| `mvp/executed/colab_study1s_analysis_control_only_20261008T201737Z.ipynb` | `5.1-generated-returns/notebook_main-analysis-random-walk-only_2026-10-08.ipynb` |
| `mvp/executed/colab_study1s_deferred_diagnostics_20261020T110108Z.ipynb` | `filed-record-only/notebook_volatility-and-regime-path-checks_2026-10-20.ipynb` |
| `mvp/executed/colab_tier1_escalation_20260916T133319Z.ipynb` | `5.2-real-returns/notebook_warning-after-gemma-reply_2026-09-16.ipynb` |
| `mvp/executed/shared_error_ceiling_20261020T131709Z/colab_shared_error_ceiling.ipynb` | `5.4-stopping/notebook_shared-errors_2026-10-20.ipynb` |
| `mvp/exploratory/PROTOCOL.md` | `5.2-real-returns/protocol_exploratory-test_2026-09-07.md` |
| `mvp/exploratory/reports/final_20260909T161618Z.json` | `5.2-real-returns/results_test-report_2026-09-09.json` |
| `mvp/exploratory/reports/final_20260909T161618Z.md` | `5.2-real-returns/results_test-report_2026-09-09.md` |
| `mvp/gate_c_results/20260907T151525Z/gate_c_report.md` | `5.2-real-returns/results_pilot-check_2026-09-07.md` |
| `mvp/preregistration.md` | `5.2-real-returns/protocol_real-returns_registered-2026-08-05_amended-2026-09-18.md` |
| `mvp/preregistration_seal.json` | `5.2-real-returns/seal_real-returns_2026-09-18.json` |
| `mvp/seal_history/seal_20260805T164946+0000.json` | `5.2-real-returns/earlier-seals/seal_real-returns_2026-08-05-1649.json` |
| `mvp/seal_history/seal_20260805T230616+0000.json` | `5.2-real-returns/earlier-seals/seal_real-returns_2026-08-05-2306.json` |
| `mvp/seal_history/seal_20260907T144138+0000.json` | `5.2-real-returns/earlier-seals/seal_real-returns_2026-09-07-1441.json` |
| `mvp/splits.json` | `shared/settings_date-splits_2026-08-05.json` |
| `Planning/Draft - Preregistration, Maths Positive Control, 12 November 2026.md` | `5.3-maths-control/protocol_maths-control_2026-11-20.md` |
| `Planning/Note - Stage B Go or No-Go Rule, 30 November 2026.md` | `5.1-generated-returns/protocol_stage-b-go-or-no-go-rule_2026-11-30.md` |
| `Planning/Preregistration - Stage B, Stronger Lag-One Paths.md` | `5.1-generated-returns/protocol_stage-b_2026-12-03.md` |
| `Planning/Preregistration - Study 1S, Synthetic Replication, 24 September 2026.md` | `5.1-generated-returns/protocol_generated-returns_2026-10-07.md` |
| `Report - Post-MVP Opportunity Diagnostic, 9 September 2026.md` | `filed-record-only/results_opportunity-diagnostic_2026-09-09.md` |
| `Report - Post-MVP Recognisability Diagnostic, 9 September 2026.md` | `filed-record-only/results_recognisability-diagnostic_2026-09-09.md` |
| `stageb/executed/colab_stage_b_20261203T200953Z.ipynb` | `5.1-generated-returns/notebook_stage-b_2026-12-03.ipynb` |
| `stageb/preregistration_seal.json` | `5.1-generated-returns/seal_stage-b_2026-12-03.json` |
| `study1s/colab_vote_split_exploratory.ipynb` | `5.1-generated-returns/notebook_vote-split-generated-returns_2026-10-29.ipynb` |
| `study1s/executed/colab_study1s_generate_20261007T180104Z.ipynb` | `5.1-generated-returns/notebook_path-generation_2026-10-07.ipynb` |
| `study1s/executed/study1s_generated_panels_20261007.zip` | `5.1-generated-returns/data_generated-paths_2026-10-07.zip` |
| `study1s/preregistration_seal.json` | `5.1-generated-returns/seal_generated-returns_2026-10-07.json` |
| `study2/checks/local_fit_20261001T222326499949Z.ipynb` | `5.4-stopping/notebook_stopping-policy-fit_2026-10-01.ipynb` |
| `study2/controller/a2_freeze_20261008T225023661098Z/analysis_spec.md` | `5.4-stopping/protocol_stopping-frozen-specification_2026-10-09.md` |
| `study2/controller/a2_freeze_20261008T225023661098Z/colab_study2_a2_frozen.ipynb` | `5.4-stopping/notebook_stopping-replay-before-run_2026-10-09.ipynb` |
| `study2/controller/a2_freeze_20261008T225023661098Z/sha256sums.txt` | `5.4-stopping/seal_stopping-hash-list_2026-10-09.txt` |
| `study2/executed/attempts_20261014T151106594162Z_2026-10-15.jsonl` | `shared/data_votes-later-window_2026-10-15.jsonl` |
| `study2/executed/colab_study2_a2_outcome_read_20261017T142125Z.ipynb` | `5.4-stopping/notebook_stopping-replay_2026-10-17.ipynb` |
| `study2/reads/exploratory_20260801_20261015/replay.json` | `5.4-stopping/data_stopping-decisions_2026-08-01-to-2026-10-15.json` |
| `Writing/colab_figure1_warning_2026-12-08.ipynb` | `figures/notebook_figure-1_2026-12-08.ipynb` |
| `Writing/colab_figure3_accuracy_calls_2026-12-08.ipynb` | `figures/notebook_figure-2_2026-12-08.ipynb` |
| `Writing/colab_figure_relabel_2026-12-04.ipynb` | `figures/notebook_figures-c1-d1-d2_2026-12-04.ipynb` |
| `Writing/figures/fig1_failure_warning_v2.png` | `figures/figure_d3-warning-before-and-after-gemma-reply.png` |
| `Writing/figures/fig1_warning_2026-12-08.png` | `figures/figure_1-warning-before-any-reply_2026-12-08.png` |
| `Writing/figures/fig2_failure_ceiling_by_phi_v2.png` | `figures/figure_d4-error-ranking-by-lag-one-dependence.png` |
| `Writing/figures/fig3_accuracy_calls_2026-12-08.png` | `figures/figure_2-accuracy-and-calls_2026-12-08.png` |
| `Writing/figures/fig3_copy_effect_2026-12-04.png` | `figures/figure_c1-copy-effect_2026-12-04.png` |
| `Writing/figures/figD1_generated_accuracy_2026-12-04.png` | `figures/figure_d1-majority-accuracy-generated-returns_2026-12-04.png` |
| `Writing/figures/figD2_error_correlations_2026-12-04.png` | `figures/figure_d2-member-error-correlations_2026-12-04.png` |
| `mvp/council_full_results/20260907T202302Z/exploratory/PROTOCOL.md` | Not included, because it is an identical copy of the exploratory-test protocol of 7 September 2026 in `5.2-real-returns/`. |
