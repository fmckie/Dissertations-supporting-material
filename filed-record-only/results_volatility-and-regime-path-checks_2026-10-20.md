# Study 1S deferred P2 and P3 diagnostics

*20 October 2026. Post-main-read and descriptive. I retain zero registered primary passes.*

[Analysis map](MAP.md) | [Signed authority](../study1s/authorisations/2026-10-20-deferred-diagnostics.md) | [Filing verification](../mvp/executed/study1s_deferred_diagnostics_20261020T110108Z/verification.md) | [Saved diagnostics](../mvp/executed/study1s_deferred_diagnostics_20261020T110108Z/diagnostics.json) | [18 October main-read results](../5.1-generated-returns/results_main-analysis_2026-10-18.md)

I report the single authorised CPU attempt completed at `2026-10-20T11:01:12.578036+00:00`. The filed default-checks receipt records nine passing groups. Both notebooks have 16 executed code cells and no saved error or non-empty stderr output. Source, authority, streams, input identities and output hashes pass the filing checks. I reran neither notebook nor diagnostic.

## P2 measured sign ceilings

I use the saved conditional-probability means, not a fresh simulation or the earlier approximate 0.52 reference. Each cell retains 1,000,000 values after 500 discarded transitions. Analysis root 4200 supplies only child 27 for cell 5 and child 28 for cell 6. MCSE is the sample SD of 100 consecutive batch means, each covering 10,000 values, divided by the square root of 100. The numerical interval is the estimate plus or minus 1.96 MCSE.

I report proportions, with six decimal places except eight for MCSE. The saved JSON retains full precision. Majority accuracy uses all 458 scheduled forecasts, including training and calibration, with incomplete councils counted as wrong. Its intervals are the already-filed empirical 95 percent intervals, not numerical precision intervals or new test-only estimates.

| Cell | Alpha | Beta | Measured sign ceiling | MCSE | Approximate 95% numerical interval | Saved majority accuracy | Saved 95% empirical interval | Accuracy minus ceiling |
|---|---|---|---|---|---|---|---|---|
| 5 | 0.105 | 0.863 | 0.523838 | 0.00004067 | [0.523758, 0.523918] | 0.530568 | [0.486900, 0.574236] | +0.006730 |
| 6 | 0.250 | 0.718 | 0.531177 | 0.00006830 | [0.531043, 0.531311] | 0.500000 | [0.456332, 0.548035] | -0.031177 |

Cell 5's observed accuracy is slightly above its estimated reference and cell 6's is below. Each empirical interval contains its reference. I make no new test or interval for either difference, and a finite-path accuracy above a long-run reference does not establish a contradiction. MCSE describes numerical variation only. It excludes parameter uncertainty, finite-burn-in bias and the uncertainty of observed accuracy. Long batches do not guarantee independent batch means. Cell 6 lacks a finite fourth return moment, although these conditional probabilities are bounded.

The ceiling quantity and streams were registered. The million-value length, batching and precision formula were fixed after the main read, before this attempt. I leave the sealed protocol and earlier report unchanged rather than present these implementation choices as preregistered.

## P3 realised occupancy

I use the saved counts for cells 7, 10 and 8 in kappa order 1, 2 and 3. State 0 means bull and state 1 means bear. All scheduled dates remain included irrespective of council completeness. I round proportions to six decimals.

| Cell | Kappa | Window | Dates | Bull count | Bear count | Bull proportion | Bear proportion |
|---|---|---|---|---|---|---|---|
| 7 | 1 | All retained | 479 | 454 | 25 | 0.947808 | 0.052192 |
| 7 | 1 | All forecasts | 458 | 433 | 25 | 0.945415 | 0.054585 |
| 7 | 1 | Training | 274 | 261 | 13 | 0.952555 | 0.047445 |
| 7 | 1 | Calibration | 91 | 91 | 0 | 1.000000 | 0.000000 |
| 7 | 1 | Test | 93 | 81 | 12 | 0.870968 | 0.129032 |
| 10 | 2 | All retained | 479 | 440 | 39 | 0.918580 | 0.081420 |
| 10 | 2 | All forecasts | 458 | 419 | 39 | 0.914847 | 0.085153 |
| 10 | 2 | Training | 274 | 257 | 17 | 0.937956 | 0.062044 |
| 10 | 2 | Calibration | 91 | 69 | 22 | 0.758242 | 0.241758 |
| 10 | 2 | Test | 93 | 93 | 0 | 1.000000 | 0.000000 |
| 8 | 3 | All retained | 479 | 417 | 62 | 0.870564 | 0.129436 |
| 8 | 3 | All forecasts | 458 | 396 | 62 | 0.864629 | 0.135371 |
| 8 | 3 | Training | 274 | 212 | 62 | 0.773723 | 0.226277 |
| 8 | 3 | Calibration | 91 | 91 | 0 | 1.000000 | 0.000000 |
| 8 | 3 | Test | 93 | 93 | 0 | 1.000000 | 0.000000 |

The retained calendar spans 3 September 2024 to 31 July 2026. Forecasts begin on 2 October 2024. Training ends on 4 November 2025, calibration runs from 5 November 2025 to 18 March 2026, and test runs from 19 March to 31 July 2026.

## P3 within-window transitions

I count adjacent pairs only within each window. I exclude its entering transition and never wrap the sequence. The training, calibration and test denominators sum to 455 rather than the all-forecast 457 because they omit two split boundaries.

| Cell | Window | Adjacent pairs | Bull to bull | Bull to bear | Bear to bull | Bear to bear | Switches |
|---|---|---|---|---|---|---|---|
| 7 | All retained | 478 | 451 | 2 | 2 | 23 | 4 |
| 7 | All forecasts | 457 | 430 | 2 | 2 | 23 | 4 |
| 7 | Training | 273 | 259 | 1 | 1 | 12 | 2 |
| 7 | Calibration | 90 | 90 | 0 | 0 | 0 | 0 |
| 7 | Test | 92 | 79 | 1 | 1 | 11 | 2 |
| 10 | All retained | 478 | 437 | 2 | 2 | 37 | 4 |
| 10 | All forecasts | 457 | 416 | 2 | 2 | 37 | 4 |
| 10 | Training | 273 | 255 | 1 | 1 | 16 | 2 |
| 10 | Calibration | 90 | 68 | 1 | 0 | 21 | 1 |
| 10 | Test | 92 | 92 | 0 | 0 | 0 | 0 |
| 8 | All retained | 478 | 413 | 3 | 3 | 59 | 6 |
| 8 | All forecasts | 457 | 392 | 3 | 3 | 59 | 6 |
| 8 | Training | 273 | 209 | 3 | 2 | 59 | 5 |
| 8 | Calibration | 90 | 90 | 0 | 0 | 0 | 0 |
| 8 | Test | 92 | 92 | 0 | 0 | 0 | 0 |

Cells 10 and 8 have no bear date or switch in their test windows. Cell 7 has 12 bear dates and two switches. I therefore cannot read these three test windows as balanced evaluations across regimes or attribute a favourable result to detecting transitions. These realised paths do not estimate uncertainty across unseen paths. I retain the existing ten-session bootstrap limitation for persistent regimes and P3's target-state oracle ceiling label, not an achievable council ceiling. I computed no new interval, ceiling or gate verdict.

## Proposed E-18 line, not applied

I have not yet approved the proposed replacement row below. I retain IN PROGRESS pending an explicit study-closure decision, rather than equate diagnostic completion with a primary pass. I have not edited the tracker or its history.

| ID | Item | Status | Blocked by | Evidence | Next action | Owner |
|---|---|---|---|---|---|---|
| E-18 | Study 1S, synthetic replication with ten base cells and four extra cell 3 paths | IN PROGRESS | Main read filed on 18 October with zero registered primary passes. The single signed P2/P3 diagnostic attempt completed on 20 October and its evidence is verified. Neither diagnostic remains deferred. I retain the historical control decision, reused control tier 0 and council provenance and tokenizer limitations. | Existing Study 1S evidence, the 18 October results note, signed deferred-diagnostics authority, filed checks and execution receipts, read record, diagnostics, verification and this post-main-read descriptive note | Review the completed reporting and separately decide study closure. No further read, retry, fit, collection or Study 2S execution is authorised. No notice is on file. | Author |

If I approve the change, the history will record the evidence and my decision. No other row changes and no other approval is implied.
