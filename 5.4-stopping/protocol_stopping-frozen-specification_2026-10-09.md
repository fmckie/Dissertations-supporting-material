# Study 2 A2 analysis specification

## Build and authority

I created this folder on 8 October 2026 at 22.50.23 UTC and completed the step 5 freeze on 9 October after verifying the fresh Colab CPU receipt and bounded calibration reload. I approved the revised scope of the step 5 freeze on 8 October and authorised this filing and commit on 9 October. I retain the same scope, with no fitting, threshold selection, collection, outcome access or Study 1S work. No notice is on file.

I retain the 9 October step 5 target, the exploratory window from 1 August through 15 October 2026 and the separate experiment freeze on 23 October. Collection and the proposed read after the 15 October XNYS close need my written authorisation for each step. The memory-based access account remains unverified in the [inventory](../../Access%20inventory.md). The reported balance is 308.94 compute units, checked on 8 October. I reserve 25 units for proposed Study 2 collection and 37 to 132 for later Study 1S work. The upper combined allowance with 25 percent contingency is 196.25, leaving 112.69. These estimates grant no execution authority.

## Retained identities

I reference the existing fitted files rather than copy them. Paths below are relative to the live project root.

| Input | SHA-256 |
|---|---|
| `Planning/colab_study2_a2.ipynb` | `bda3c75469f8accf2c448c7e3e5bb0e34ddbcf24da708d4228c0fbc7dec68f87` |
| `study2/controller/a2_fit_20261001T222331232009Z/controller.json` | `9bbeacf76cca3a2c0387bcf46a44caca224b730ec905f2746b55b3ea6e80a601` |
| `study2/controller/a2_fit_20261001T222331232009Z/selection.json` | `419de582865608601b2767421239b2e26f7fa8442ffd5cec6c5106fc47302e9d` |
| `study2/data_snapshot/a2_development_20261001T221720679337Z/manifest.json` | `70f89020d6eca698b5bdd3cdf1f04d4a11a4da303d9b1549af50888c0d9d7a71` |
| `study2/data_snapshot/a2_development_20261001T221720679337Z/market_history.csv` | `f7a5687832a4f92bb8e29b6cc088ce1f2d40438f93f22855048d08c499a301a1` |
| `study2/data_snapshot/a2_development_20261001T221720679337Z/council_development.jsonl` | `1342687e413cc3e1ac6cfa72d2b9a41b6d41e10a85094c7f345cf1ade52dff99` |
| `study2/executed/colab_study2_a2_20261005T141006Z.ipynb` | `35adee3eee345ec73edc8fcacfa1a0f45867e8f841cb10c0f4cb82efadceebe2` |

I keep one output-free notebook, this specification, the genuine [reload record](reload_checks.json), six dependency pins and [checksums](seal_stopping-hash-list_2026-10-09.txt). The checksum list binds the other four freeze files and the existing controller and selection using paths relative to the live project root. I exclude the checksum list itself. I keep both unchanged executed notebooks separately under `study2/executed/`, outside the five-file freeze folder.

## Policies and inputs

I retain Gemma, Granite, Llama, Phi and Nemo in that order. Fixed-1 buys Gemma. Fixed-2 buys both first members and uses Granite on disagreement. Fixed-5 uses the majority. Adaptive uses the retained logistic parameters with C values 10 and 0.01. It stops inclusively at `0.6273491236767608` on a unanimous prefix. A two-member tie buys all five. The primary never abstains on an eligible council. I do not substitute the printed Colab threshold `0.6273491236767607`.

I keep the market feature order `ret_1`, `absret_1`, `rv_5`, `rv_20`, `rv_ratio`, `vix_level`, `vix_chg_1`, `streak`. Every value uses only sessions through the preceding XNYS close. Standard deviations use `ddof=1`, VIX change is a raw difference and the signed streak is clipped at five. Paid inputs are `vote`, `confidence`, `logprob_mean`, `logprob_min`, `entropy_first`, `n_generated`, followed by prefix up count and unanimity. Labels never enter a prefix.

The later collector must supply one council record per date with `study`, `synthetic`, `fixture`, `outcome_date`, `input_cutoff`, ordered `features`, a `members` mapping and `attempts`. I require `study2`, false synthetic provenance and the preceding session cutoff. A missing council occupies its scheduled position. Missing members, failed parsing or nonfinite required inputs make that position ineligible without inspecting correctness. I reject duplicate, wrong-study, synthetic and off-schedule keys.

Each paid member carries parsed status and all six paid fields. Attempts use the retained schema with study, path, run, date, member, attempt number, model identity, revision, prompt hash, cutoff, UTC start and finish, raw output, parse status, parsed flag, vote, confidence, paid signals and token counts. One retry is permitted only after a failed first parse. A missing attempt log is `null`, not an empty list. An empty list means a known unstarted council. A complete attempt log must agree with final paid member records. Missing logs leave costs unknown rather than remove an otherwise eligible council. Forward token counts are nonnegative integers. Historical unavailable input tokens stay unavailable, and overwritten historical output tokens are only lower bounds.

The later bounded outcome JSONL starts with one metadata line containing only `study`, `synthetic`, `fixture`, `window` and the 53 ordered `dates`. Real records require `study2` and false synthetic and fixture flags. The window is exactly 1 August through 15 October 2026. Exactly 53 following lines contain only `outcome_date` and `label`, in that order. Each starts with `{"outcome_date": "YYYY-MM-DD",` so I can check its scheduled date before decoding a label. Labels are integers zero or one. A null label is allowed only outside the eligible cohort. I reject wrong dates, duplicate fields, extra rows and missing eligible outcomes, retaining the claim after failure. I require a separately authorised bounded source, never a general market file containing the confirmation suffix.

## Schedule and summaries

I retain all 53 XNYS positions from 3 August through 15 October. All four primary policies share the complete-council eligibility mask fixed before outcomes. Coverage divides by 53, not by answered dates. I retain costs of abstentions and separately report incurred full-schedule collection costs for complete, partial and unstarted councils. Unknown cost remains unknown. Paired replay costs refer only to the common eligible dates and are not measured GPU savings.

I count adaptive rescues when Gemma is wrong and adaptive is right, and harms in the reverse case. I divide their difference by every eligible council, including early Gemma stops. I check equality with adaptive accuracy minus Fixed-1 accuracy. Canonical Fixed-5 rescues and harms use Gemma on the same dates regardless of adaptive escalation. I report adaptive minus Fixed-5 accuracy and retry-inclusive mean queries, nominal queries, available tokens, escalation counts, exclusions and coverage.

I retain the stored secondary stop and abstention points without another search. Secondary answered subsets are descriptive only, never the paired primary cohort. Queries include abstentions in their denominator. The reactive points that were unavailable remain unavailable. I do not use a secondary result to rescue the primary.

## Shared block bootstrap

I initialise `np.random.default_rng(42)` once per analysis. Each of exactly 2,000 attempted draws samples six starts uniformly with replacement from 0 through 43, concatenates six non-wrapping ten-position blocks and truncates to 53. I retain missing positions and repeated dates, apply eligibility after sampling, and use the same positions for every statistic. Every draw divides by its eligible count, not its escalation count.

Empty-support draws are invalid and are not replaced. I report valid, invalid and zero-variation draws per statistic. Constant nonempty contrasts are valid but degenerate, and one-class labels do not invalidate accuracy differences. I use two-sided 95 percent percentile intervals at 2.5 and 97.5 with NumPy's linear convention. If all valid draws agree I label a point interval. If none are valid I report no interval. Below ten eligible dates I report defined point estimates and counts without primary contrast intervals. At zero I report no primary accuracy, benefit or cost estimate while retaining known scheduled costs.

## Bounded calibration check

I decode only the 90 retained complete calibration dates, whose ordered lists must agree in controller and selection. I exclude 20 January 2026 rather than reselect completeness. I hash the manifest and both packet data files before decoding. A development date at position i and member at position j uses physical JSONL line `365*j + i + 1`. I select lines before parsing, decode exactly 450 records and check dates, identities and paid fields.

I select the union of 21 preceding closes for each calibration date. The permitted market history positions are `[274, 385)`, CSV lines 276 through 386 inclusive, from 7 October 2025 through 17 March 2026. I decode only needed rows and record their dates, columns and positions. I need no 18 March target close. I create no direction labels or calibration accuracy.

I compare the retained source definitions and parameters against a separate disk reload on the same decoded inputs. I compare both stage scores per date with `rtol=1e-10` and `atol=1e-12`, while requiring exact feature order, classes, parameters, threshold representation, decisions, stop stages, member paths and nominal and actual query counts. Tolerance cannot excuse a changed decision. I retain per-date evidence, maximum difference and genuine failure or pass. An interrupted or failed real run stops further attempts pending disclosure.

This is implementation agreement on bounded inputs, not independent proof against an unrecorded historical score-to-date table. Bounded rolling features can change floating-point rounding near the inclusive threshold. I stop rather than round the threshold, widen reads or repeat selection.

## One-time outcome read

The real calibration and outcome invocations are disabled on run-all. Calibration needs its separately recorded runtime opt-in. The later outcome read needs written authority for this freeze and window, an explicit treatment of unresolved access history, matching frozen and pre-read input hashes, a fixed eligibility mask, the verified 15 October XNYS close and a bounded outcome source. A boolean is not authority.

After prerequisites I exclusively create `study2/reads/exploratory_20260801_20261015/claim.json` on persistent storage. I record actual UTC time, authority reference and analysis identity, flush and close before opening the outcome file, including for hashing. An existing claim refuses execution. Failure retains it without deletion, retry or recovery states. Step 5 tests only invented files under temporary directories.

## Interpretation and completion

I label each exploratory report `Exploratory, underpowered and non-confirmatory`. No October result can pass Gate E. Future confirmatory context requires a benefit lower bound above zero, an adaptive-minus-Fixed-5 accuracy lower bound above minus 0.03, strictly lower actual mean queries, 225 complete councils and 20 canonical rescues. This freeze grants no access to the suffix beginning 16 October.

I verified the fresh Colab CPU receipt supplied on 9 October. Its saved summary reports nine invented check groups passed, 90 calibration dates compared, maximum score difference zero and a passed reload. The record contains all 90 retained dates in order. Both stage scores, policy decisions and query paths match on every date. Parameters and post-reload hashes match, and `outcome_access` is false. The record gives a reload start of 13.46.22 UTC and finish of 13.46.30 UTC on 9 October. These are recorded reload times, not a duration for the whole Colab session.

I compared all 19 original code cells and 19 Markdown cells with `2134c45`. Every source text is identical. The one appended opt-in cell mounts Drive before setting `LIVE` to `/content/drive/MyDrive/Study2_A2_step5_20261009/Knowing When It Is Wrong`, enables calibration and records my authorisation. It never touches `RUN_OUTCOMES`. The saved execution counts are 1 through 18 for the preceding code, 20 for the opt-in and 21 for the final cell. The earlier final-cell output is not retained. No saved error appears in this receipt. The source remains output-free with null execution counts and SHA-256 `f10efac1acd4cc9b2b2e333361da48ad5c190c456daf3104231ff76046e6f2a0`, matching the reload record.

I also retain the earlier failed Part B attempt. Its 38 source cells match `6b21fb7`, and its saved error is `NameError` for missing `deepcopy` in `freeze-cost-tests`. Later cells are unexecuted and no opt-in cell is present. I reported no Drive mount, study data access or reload record in that attempt. Commit `2134c45` added the missing import before the successful fresh run. I do not treat the failed invented check as a calibration reload.

All three filed copies matched the downloads byte for byte. The time in the notebook name, 13.58.04 UTC on 9 October, dates the filing, not the run.

| Filed evidence | Bytes | SHA-256 |
|---|---|---|
| [Passed Colab receipt](../../executed/colab_study2_a2_freeze_20261009T135804Z.ipynb) | 94482 | `b83e7267a6a304ac4dc8645354ba8e305bee62aaa44c4832bd192489a52809a9` |
| [Failed Part B receipt](../../executed/colab_study2_a2_freeze_failed_20261009T135804Z.ipynb) | 96245 | `9fe93f8cf998b8582819286490fe3398d45f79a0341c10dd364e5ea03f0b87c6` |
| [Calibration reload record](reload_checks.json) | 212408 | `49f4640d35f21be189dbfe702b6abbfe393fe058edbcebf1746ba72166f8d49f` |

I completed filing without executing notebook cells. The fresh receipt establishes implementation agreement on the bounded calibration inputs, not forecasting benefit or a forward outcome result. Step 5 met the 9 October target. Step 6 collection and the later outcome read each still need my written authorisation and a decision on unresolved access history. I leave tracker statuses unchanged.
