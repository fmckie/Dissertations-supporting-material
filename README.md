# Supporting material

For the paper "Knowing When It Is Wrong: Anticipating Ensemble Uncertainty from Pre-Inference Signals", by William Finlay McKie.

## How to find things

I grouped the supporting files by section of the paper. For example, I put the evidence for Section 5.2 in `5.2-real-returns/`. I start each file name with the file type. I use `protocol` for the rules of a test or analysis, `seal` for the original file hashes or the checks for this edition, and `notebook` for code and any saved results. I use `results` for a written note or, in one case, a file of numbers. The other prefixes are `data`, `figure` and `settings`. A notebook and its results note share the same analysis name and date, with one exception. The results for the vote-split notebook in `5.1-generated-returns/` are in `5.2-real-returns/results_vote-split_2026-10-29.md`. MAP.md describes the files in each folder.

| Folder | What it holds |
|---|---|
| `5.1-generated-returns/` | Supports Section 5.1: the generated-returns study (its protocol, seal, the 14 generated paths and the main analysis), the later checks reported in that section, and Stage B. |
| `5.2-real-returns/` | Supports Section 5.2: the real-returns test (its registration and seals, the pilot check and the September test report), the test after Gemma's reply, the vote split and the narrow-vote test. |
| `5.3-maths-control/` | Supports Section 5.3: the maths control (its protocol, notebook and results) and the two reply-signal analyses. |
| `5.4-stopping/` | The folder holds the stopping policy's fit, frozen specification, decisions and replay on the later dates, and the two correction-target analyses. Table A1 also lists the shared-error analysis under Section 5.4. Section 6 discusses the result. |
| `appendix-only/` | Holds the one analysis that Table A1 marks "Appendix only", which sets stated confidence against accuracy. |
| `filed-record-only/` | Holds the analyses that Table A1 marks "Filed record only": the checks on the generated volatility and regime paths, and the two development checks of 9 September 2026. |
| `figures/` | Holds the paper's eight figure images, named by figure number, and the three notebooks that draw five of them. |
| `shared/` | Holds the files that several sections use: the settings, the date splits, the price file sources and the vote logs. |

A notebook with `-before-run` before the date contains the code as I fixed it before the run, with no results. The date usually gives the run date, but some results notes record when I filed the output, not when it ran. The two dates in `5.4-stopping/data_stopping-decisions_2026-08-01-to-2026-10-15.json` give the window under review. Protocol and seal dates refer to the original decisions. I first sealed the real-returns rules on 5 August 2026. The 7 September amendment changed the roster. The 18 September amendment covered stopping. Only the amended rules are here, in an edited copy.

## How to check the files

A seal records which files were fixed and when. A matching SHA-256 identifies the same bytes. It cannot show that I followed the rule or that the design was sound. I chose Stage B and the amended stopping rules after seeing earlier results. I fixed each before reading its own results.

The three earlier real-returns seals are unchanged. The current real-returns, generated-returns and Stage B records and the stopping list give checks for this edition. They use the working paths in [MAP.md](MAP.md). The dates and decisions in them belong to the originals. The new hashes neither show what was sealed then nor authorise another run.

| File | Original date | What the record covers |
|---|---|---|
| `5.2-real-returns/earlier-seals/seal_real-returns_2026-08-05-1649.json` | 5 August 2026, 16:49:46 UTC | The first sealed version of the real-returns rules: the registration, the settings, the date splits and the two price files. `shared/settings_date-splits_2026-08-05.json` is unchanged since this seal and matches it. The versions of the registration and settings that it hashes were later amended and are not included. The two price files are not included. |
| `5.2-real-returns/earlier-seals/seal_real-returns_2026-08-05-2306.json` | 5 August 2026, 23:06:16 UTC | A later sealed version of the same five files, made the same day. `shared/settings_date-splits_2026-08-05.json` matches it. The versions of the registration and settings that it hashes are not included, and the two price files are not included. It names an earlier seal of 23:05:36 that is not included. |
| `5.2-real-returns/earlier-seals/seal_real-returns_2026-09-07-1441.json` | 7 September 2026, 14:41:38 UTC | The same five files after the roster amendment. `shared/settings_date-splits_2026-08-05.json` matches it. The versions of the registration and settings that it hashes are not included, and the two price files are not included. |
| `5.2-real-returns/seal_real-returns_2026-09-18.json` | 18 September 2026, 09:22:23 UTC | Reader checks for the edited real-returns protocol and settings and the unchanged date splits. The two original price hashes are included, but the price files are not. |
| `5.1-generated-returns/seal_generated-returns_2026-10-07.json` | 7 October 2026, 17:01:51 UTC | Reader checks for the edited protocol and the unchanged generator notebook and calendar inside `5.1-generated-returns/data_generated-paths_2026-10-07.zip`. The protocol and record inside the ZIP match their copies here. The paths have not changed. |
| `5.1-generated-returns/seal_stage-b_2026-12-03.json` | 3 December 2026, 11:34:39 UTC | Reader checks for the edited Stage B protocol, unchanged notebook from before the run and calendar inside the ZIP. The original decision went against the failed check (0.706 against 0.722). The seal came after the 2 December deadline, before the Stage B forecasts. |
| `5.4-stopping/seal_stopping-hash-list_2026-10-09.txt` | No date is recorded in the file. The original folder name, which appears in the paths it lists, carries 8 October 2026, 22:50:23 UTC. The specification says the freeze was completed on 9 October 2026. | Reader hash list, 11 December 2026. It checks the edited specification and the unchanged notebook from before the run. Four entries refer to omitted files: the reload checks, dependencies and two fitted policy files. The replay still requires the original list. |

The maths protocol still says “Draft, 12 November 2026. UNSEALED” on line 3. The 20 November seal is in the project tracker, not here. It covers the original protocol and the unchanged notebook from before the run. The results note distinguishes the original and reader hashes.

## What is not here

I put this copy together to accompany the paper. It does not contain every input needed to repeat the runs. I left out my project tracker, my experiment log, the August project definition, working records of file access and run completion, saved intermediate outputs, and scripts and notebook drafts from earlier stages. The saved outputs and results notes give the values behind the paper's results. Some counts need arithmetic. The maths majority was right on 382 questions (401 majorities less 19 wrong). In Table C2, the denominators for real returns are 214 wrong votes by Gemma (96 + 118) and 241 right votes (121 + 120).

Six specific things are not here.

- The scripts that ran the September 2026 real-returns test. Its results are in `5.2-real-returns/results_test-report_2026-09-09.md` and `5.2-real-returns/results_test-report_2026-09-09.json`.
- The raw vote log of the 60-session pilot. The pilot's checks are printed in `5.2-real-returns/notebook_pilot-check_2026-09-07.ipynb` and reported in `5.2-real-returns/results_pilot-check_2026-09-07.md`.
- The fitted coefficients of the stopping policy. Its threshold is printed in `5.4-stopping/notebook_stopping-policy-fit_2026-10-01.ipynb`.
- The printed numbers of the stopping replay. The executed replay notebook prints only a completion record, and the numbers are in `5.4-stopping/results_stopping-replay_2026-10-17.md`.
- My experiment log, which Table A1 of the paper names for the test after Gemma's reply. That result is in `5.2-real-returns/notebook_warning-after-gemma-reply_2026-09-16.ipynb`.
- The signed scope document for the shared-error analysis in Table A1. I give the result in `5.4-stopping/results_shared-errors_2026-10-20.md` and the executed notebook `5.4-stopping/notebook_shared-errors_2026-10-20.ipynb`.

The S&P 500 and VIX price series are not included because I do not have permission to redistribute them. `shared/data_price-file-sources_2026-08-05.json` records the source link, download time, size and SHA-256 hash of each file I used. A download made today will contain later dates, so its hash will not match. The file of market inputs and replies for the 53 later dates is left out for the same reason, because it holds VIX closes. The members' replies on those dates are in `shared/data_votes-later-window_2026-10-15.jsonl`, which holds no prices.

Raw maths replies are withheld, as the paper states, because a reply can quote a GSM-Symbolic question and that licence is CC BY-NC-ND 4.0.

Figures D3 and D4 are included as images only, because the code that relabelled them was not kept. Their plotted values are in:

- D3: `5.1-generated-returns/notebook_main-analysis_2026-10-18.ipynb`, cell 85, output 2, columns `auroc`, `auc_low` and `auc_high`, before any reply, and output 5, columns `tier1_auroc` and `tier1_ci95`, after Gemma. The real-market row is in `5.2-real-returns/results_test-report_2026-09-09.json`, key `result.confirmatory`, and `5.2-real-returns/notebook_warning-after-gemma-reply_2026-09-16.ipynb`, cell 20.
- D4: `5.1-generated-returns/notebook_generator-ceiling-and-power_2026-11-30.ipynb`, cell 13, column `copy_ceiling`, and cell 28, column `disagreement_auroc`, for the two lines. The circles are column `auroc` in cell 85, output 2, of `5.1-generated-returns/notebook_main-analysis_2026-10-18.ipynb`. The squares are in `5.1-generated-returns/notebook_vote-split-generated-returns_2026-10-29.ipynb`, cell 14.

## Cross-referencing the dissertation

I organised the supporting material by dissertation section and renamed the files to make each analysis easier to locate. [MAP.md](MAP.md) lists the corresponding original file names and paths.

Two notebooks retain earlier figure numbers. `fig3_copy_effect` corresponds to Figure C1 in the dissertation, and `fig3_accuracy_calls` corresponds to Figure 2.
