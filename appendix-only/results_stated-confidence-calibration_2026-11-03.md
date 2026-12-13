# Post hoc calibration results, 3 November 2026

I authorised this post hoc analysis after all study reads. It ran locally on CPU, not in Colab.

On the 93 test councils, the frozen pipeline reproduced the original AUROCs of 0.499 for tier 0 and 0.542 for tier 1. The original C choices remain 10 and 1. The complete-council counts remain 272 training, 90 calibration and 93 test.

## Calibration results

I report 95% moving-block bootstrap intervals from 2,000 draws, 10-session blocks and seed 42. I used 10 equal-mass bins per member and 5 per failure predictor, with stable input-order ties. I resampled scheduled dates before exclusions and held fitted probabilities fixed.

| Series | n | ECE | 95% interval | Brier | 95% interval |
|---|---|---|---|---|---|
| Gemma | 458 | 0.1241 | 0.0912 to 0.1663 | 0.2645 | 0.2529 to 0.2770 |
| Granite | 458 | 0.1354 | 0.1004 to 0.1738 | 0.2688 | 0.2600 to 0.2759 |
| Llama | 458 | 0.1320 | 0.0949 to 0.1688 | 0.2651 | 0.2563 to 0.2728 |
| Phi | 455 | 0.1415 | 0.0935 to 0.1676 | 0.2707 | 0.2596 to 0.2803 |
| Nemo | 458 | 0.1243 | 0.0950 to 0.1686 | 0.2677 | 0.2558 to 0.2773 |
| Tier 0 | 93 | 0.1237 | 0.0723 to 0.2269 | 0.2582 | 0.2429 to 0.2705 |
| Tier 1 | 93 | 0.1027 | 0.0578 to 0.2300 | 0.2600 | 0.2286 to 0.2775 |

## Additional post hoc references

I retain ECE and the original Brier scores. The member summaries use the same eligible rows, and the gap intervals reuse the same moving-block draws. Positive gaps mean mean confidence exceeds accuracy.

| Member | n | Distinct confidence values | Mean confidence | Accuracy | Gap | 95% gap interval | Brier | Constant-0.5 Brier |
|---|---|---|---|---|---|---|---|---|
| Gemma | 458 | 3 | 0.6525 | 0.5284 | 0.1241 | 0.0853 to 0.1657 | 0.2645 | 0.2500 |
| Granite | 458 | 6 | 0.5941 | 0.4760 | 0.1181 | 0.0713 to 0.1594 | 0.2688 | 0.2500 |
| Llama | 458 | 7 | 0.6058 | 0.4738 | 0.1320 | 0.0902 to 0.1677 | 0.2651 | 0.2500 |
| Phi | 455 | 6 | 0.6251 | 0.4967 | 0.1284 | 0.0834 to 0.1668 | 0.2707 | 0.2500 |
| Nemo | 458 | 7 | 0.6173 | 0.5371 | 0.0802 | 0.0350 to 0.1180 | 0.2677 | 0.2500 |

I score the training-split majority-failure base rate as a constant probability on the same test dates. I do not estimate that constant from the test outcomes.

| Predictor | Training n | Training failures | Constant probability | Test n | Predictor Brier | Training-rate Brier reference |
|---|---|---|---|---|---|---|
| Tier 0 | 272 | 139 | 0.5110 | 93 | 0.2582 | 0.2514 |
| Tier 1 | 272 | 139 | 0.5110 | 93 | 0.2600 | 0.2514 |

## Exclusions

| Member | Scheduled | Eligible n | No parsed direction | Parsed direction without confidence |
|---|---|---|---|---|
| Gemma | 458 | 458 | 0 | 0 |
| Granite | 458 | 458 | 0 | 0 |
| Llama | 458 | 458 | 0 | 0 |
| Phi | 458 | 455 | 3 | 0 |
| Nemo | 458 | 458 | 0 | 0 |

## Filed outputs

I retain the [source notebook](colab_posthoc_calibration.ipynb), [executed notebook](notebook_stated-confidence-calibration_2026-11-03.ipynb) and [result JSON](executed/posthoc_calibration_20261103T122716Z.json). The JSON includes all bin counts and the regenerated probabilities for the 93 test dates.

![Post hoc reliability and bin counts](../Writing/figures/figA_calibration.png)

The run passed both original hand-worked checks, both new reference checks and all input identity checks. The input files and the test-read record are unchanged.

## Input identities

| Input | SHA-256 | Identity basis |
|---|---|---|
| `mvp/council_full_results/20260907T202302Z/council_log.parquet` | `289427986bfd67db26093c0f28f75ab13bbca7c6efb44192fb3356cef443de7f` | Filed bundle checksum |
| `mvp/features.parquet` | `f1ceecdcdcd6e5939e86897c4cbf0e66620f9bd63542ccb89137b792c71721c6` | Local byte pin, also checked against filed content fingerprint |
| `mvp/daily_panel.parquet` | `65eacb8051b467a3437dc0f8edd88a6b6e9f18ec75e8a538220da81828e00c85` | Local byte pin, also checked against filed content fingerprint |
| `mvp/council_full_results/20260907T202302Z/config.yaml` | `4e904740bf5e661a89a53966e2463ff1d8eeb9bbe02cb5b774b070a63bcb345f` | Original seal and tier 1 source check |
| `mvp/council_full_results/20260907T202302Z/splits.json` | `78083f4169e191e024dcea758ebe3f00498ec5d1cc6e4f7cd70b4710864f5357` | Original seal and tier 1 source check |
| `mvp/council_full_results/20260907T202302Z/preregistration_seal.json` | `c9c1a708c4ec8ee3e48c39ebe1784e3f3edc73b4f0c9dd49903a1da2f436f92d` | Compared with filed Git revision 700801ee21b9ba5d055600ea9122f7bcd268063b |
| `mvp/council_full_results/20260907T202302Z/sha256sums.txt` | `3581d5d445d85eee2cf37f9df8a1ce8e4c66256da5813cd815476f6f440a3187` | Filed bundle receipt, locally byte-pinned |
| `mvp/referee.py` | `502311dce8a3fae58c7cbc41c0ac424b926f598a76a85cff3c5f55fa9ce07f74` | Tier 1 source check |
| `mvp/paths.py` | `a10043ccca5c74d10d775decaccc1c5a8a20a23ecc82cc43eda9e3d0c70326ba` | Tier 1 source check |
| `mvp/exploratory/adaptive.py` | `dfa3c0b7489c568582f30d1c43a13edd4ef498de8d3785e8185d7ec63486d54f` | Tier 1 source check |
| `mvp/exploratory/confirmatory.py` | `4eff66ef14c3096cfbc60b9a026bc8be7d4c2c5d16212c0dc303b7d6f2bf0a76` | Tier 1 source check |
| `mvp/exploratory/replay.py` | `d0b77b90fa10672f58ab089b243d7c553003795d7662e6c176157617e5aab1c2` | Tier 1 source check |
| `mvp/exploratory/reports/final_20260909T161618Z.json` | `41b57cef2258efc498f4104005ff0f051603be844beb0625b8e9f69129560143` | Thesis figures input identity |
| `mvp/executed/colab_tier1_escalation_20260916T133319Z.ipynb` | `f3af10f3fd631f9ab4e559b2cceb5066938bc86d874147ed3b55c80674057030` | Original input shown in the saved output |
| `5.2-real-returns/notebook_warning-after-gemma-reply_2026-09-16.ipynb` | `9fddd9cfb8149c70c4ecb6a82884fc1f265a47df411bdd568837c442aa05886e` | Reader input checked by the revised notebook |
| `mvp/exploratory/test_read_at.json` | `b54dfd60c34f3c28bc93ebda1d6f9e9cccb25d81d40e4e03779481ff7ab44cea` | Local byte pin of the unchanged original read record |
| `Writing/colab_thesis_figures.ipynb` | `f443bb8995d3ea6c539268def46ec0f01d8686538eb04a87617e3e20bf043a8b` | Local byte pin of the supplied figure-style notebook |

The filed daily-panel content fingerprint is `03cad66348f1dfd9aaa89f82b8ab6a3a10621ad2239f85cde5c66ae259f4dca2`. The filed feature content fingerprint is `fa7b8db999d292aa5bb03e9dad49eaa2b61c5eef3ee1bbac9b688bb7eecd9bb0`.

## Limitations

Because tied confidence values are split by date order in the equal-mass point-estimate bins, I read the member reliability curves as showing the overall gap, not a confidence-accuracy relationship. With about 19 rows per bin, failure-probability ECE is near its sampling noise floor.

## Scope

I report member confidence across all scheduled splits and failure probabilities on the already-read test block. These post hoc diagnostics do not change either study verdict or establish a new held-out result.
