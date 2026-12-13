# Shared-error ceiling results

**Post-read and exploratory. Filed 20 October 2026.**

I report one signed CPU Colab attempt. I take the figures from [saved aggregate results](../mvp/executed/shared_error_ceiling_20261020T131709Z/shared_error_summary.json). This is not a new experiment or a rerun. The [verification](../mvp/executed/shared_error_ceiling_20261020T131709Z/verification.md) records passing authority, source, receipt and identity checks, with no saved errors. Thirteen remote council hashes are verified against their saved provenance, not independently rehashed on Drive. I retain the signed scope, earlier nulls, historical gates and unchanged tracker.

## Two-answer ceiling and unanimous errors

I define the oracle as correct whenever Gemma or the five-member majority is correct. It uses labels and bounds full-coverage selection between those two answers on the same complete councils. It is not a fitted controller or an implementable stopping rule. Granite's Fixed-2 tie answer is not a third oracle option.

I report accuracies as proportions rounded to four decimals. All means 458 scheduled forecasts from 2 October 2024 to 31 July 2026, including training and calibration. Test means 93 scheduled dates from 19 March to 31 July 2026. Study 2 uses its saved 53 eligible dates from 3 August to 15 October 2026. I keep all fourteen Study 1S paths separate, including the base `cell_3` and four replications. NA means no saved Study 1S Adaptive decisions, not zero accuracy.

Each policy and oracle value below uses the complete N shown. Missing dates have unknown unanimous-error status. The all-five-wrong count and rate also use complete N, not scheduled N. Joint Gemma-majority error is one minus the oracle accuracy and can exceed the all-five-wrong rate.

| Path | Window | Complete/scheduled N | Missing | Fixed-1 | Fixed-5 | Adaptive | Oracle | All-five-wrong count | All-five-wrong rate |
|---|---|---|---|---|---|---|---|---|---|
| cell_1 | All | 455/458 | 3 | 0.4835 | 0.4835 | NA | 0.5692 | 88 | 0.1934 |
| cell_1 | Test | 92/93 | 1 | 0.5109 | 0.4783 | NA | 0.5870 | 15 | 0.1630 |
| cell_2 | All | 455/458 | 3 | 0.5099 | 0.4945 | NA | 0.5912 | 94 | 0.2066 |
| cell_2 | Test | 92/93 | 1 | 0.5109 | 0.5326 | NA | 0.5870 | 21 | 0.2283 |
| cell_3 | All | 457/458 | 1 | 0.5405 | 0.5755 | NA | 0.6455 | 82 | 0.1794 |
| cell_3 | Test | 93/93 | 0 | 0.5054 | 0.5376 | NA | 0.6022 | 15 | 0.1613 |
| cell_4 | All | 456/458 | 2 | 0.4978 | 0.4518 | NA | 0.5877 | 81 | 0.1776 |
| cell_4 | Test | 93/93 | 0 | 0.4839 | 0.4946 | NA | 0.6022 | 15 | 0.1613 |
| cell_5 | All | 455/458 | 3 | 0.5143 | 0.5341 | NA | 0.6044 | 102 | 0.2242 |
| cell_5 | Test | 93/93 | 0 | 0.5054 | 0.5591 | NA | 0.6022 | 20 | 0.2151 |
| cell_6 | All | 457/458 | 1 | 0.5208 | 0.5011 | NA | 0.6039 | 88 | 0.1926 |
| cell_6 | Test | 93/93 | 0 | 0.5054 | 0.4409 | NA | 0.5806 | 14 | 0.1505 |
| cell_7 | All | 456/458 | 2 | 0.5351 | 0.5175 | NA | 0.6162 | 81 | 0.1776 |
| cell_7 | Test | 93/93 | 0 | 0.5591 | 0.5914 | NA | 0.6667 | 18 | 0.1935 |
| cell_8 | All | 457/458 | 1 | 0.5208 | 0.4967 | NA | 0.5930 | 95 | 0.2079 |
| cell_8 | Test | 92/93 | 1 | 0.5435 | 0.5217 | NA | 0.5978 | 21 | 0.2283 |
| cell_9 | All | 456/458 | 2 | 0.4912 | 0.5022 | NA | 0.5855 | 91 | 0.1996 |
| cell_9 | Test | 93/93 | 0 | 0.4624 | 0.4731 | NA | 0.5806 | 17 | 0.1828 |
| cell_10 | All | 456/458 | 2 | 0.5307 | 0.5263 | NA | 0.6031 | 84 | 0.1842 |
| cell_10 | Test | 92/93 | 1 | 0.4891 | 0.4565 | NA | 0.5109 | 18 | 0.1957 |
| cell_3_R2 | All | 458/458 | 0 | 0.5961 | 0.5742 | NA | 0.6528 | 82 | 0.1790 |
| cell_3_R2 | Test | 93/93 | 0 | 0.5591 | 0.5699 | NA | 0.6344 | 16 | 0.1720 |
| cell_3_R3 | All | 457/458 | 1 | 0.6302 | 0.6324 | NA | 0.6849 | 76 | 0.1663 |
| cell_3_R3 | Test | 93/93 | 0 | 0.6344 | 0.6237 | NA | 0.6774 | 11 | 0.1183 |
| cell_3_R4 | All | 457/458 | 1 | 0.5864 | 0.5930 | NA | 0.6455 | 79 | 0.1729 |
| cell_3_R4 | Test | 92/93 | 1 | 0.6522 | 0.6413 | NA | 0.6739 | 18 | 0.1957 |
| cell_3_R5 | All | 455/458 | 3 | 0.5802 | 0.6220 | NA | 0.6681 | 80 | 0.1758 |
| cell_3_R5 | Test | 93/93 | 0 | 0.5699 | 0.6774 | NA | 0.6882 | 14 | 0.1505 |
| Study 2 | Saved | 53/53 | 0 | 0.3585 | 0.3774 | 0.3396 | 0.5094 | 7 | 0.1321 |

On Study 2 the oracle gets 27/53 correct beside Gemma's 19/53, majority's 20/53 and Adaptive's 18/53. It leaves 26/53 joint errors, whereas only 7/53 are unanimous errors. The additional 19 joint-error dates show why one minus unanimous error is not this ceiling. Test ceilings across the separate Study 1S paths range from 0.5109 to 0.6882. I do not pool those paths or turn this post-read range into a significance claim.

## Member accuracy on scheduled support

I use scheduled accuracy here, counting unavailable votes as failures. Study 1S rows cover all 458 forecasts, not just the test dates. All members have the full scheduled valid N except Phi, whose valid N is explicit. The full-precision JSON also retains correct counts and valid-only accuracies. Fixed-5 uses the same scheduled denominator, so these values can differ from the complete-case table above.

| Path | Scheduled N | Gemma | Granite | Llama | Phi | Nemo | Phi valid N | Fixed-5 scheduled |
|---|---|---|---|---|---|---|---|---|
| cell_1 | 458 | 0.4825 | 0.4825 | 0.4934 | 0.4760 | 0.5175 | 455 | 0.4803 |
| cell_2 | 458 | 0.5087 | 0.4760 | 0.4760 | 0.4869 | 0.4956 | 455 | 0.4913 |
| cell_3 | 458 | 0.5393 | 0.5633 | 0.5786 | 0.5633 | 0.5480 | 457 | 0.5742 |
| cell_4 | 458 | 0.4978 | 0.4410 | 0.4432 | 0.4563 | 0.4847 | 456 | 0.4498 |
| cell_5 | 458 | 0.5153 | 0.5087 | 0.5131 | 0.5197 | 0.5022 | 455 | 0.5306 |
| cell_6 | 458 | 0.5197 | 0.4672 | 0.4541 | 0.5131 | 0.5066 | 457 | 0.5000 |
| cell_7 | 458 | 0.5349 | 0.5109 | 0.5066 | 0.5328 | 0.5328 | 456 | 0.5153 |
| cell_8 | 458 | 0.5218 | 0.4541 | 0.4607 | 0.4934 | 0.5437 | 457 | 0.4956 |
| cell_9 | 458 | 0.4891 | 0.5306 | 0.4913 | 0.5087 | 0.5197 | 456 | 0.5000 |
| cell_10 | 458 | 0.5306 | 0.4651 | 0.4672 | 0.5306 | 0.5284 | 456 | 0.5240 |
| cell_3_R2 | 458 | 0.5961 | 0.5590 | 0.5415 | 0.5764 | 0.5939 | 458 | 0.5742 |
| cell_3_R3 | 458 | 0.6310 | 0.6026 | 0.5699 | 0.6332 | 0.6201 | 457 | 0.6310 |
| cell_3_R4 | 458 | 0.5852 | 0.5873 | 0.5742 | 0.5961 | 0.6026 | 457 | 0.5917 |
| cell_3_R5 | 458 | 0.5764 | 0.5590 | 0.5459 | 0.5917 | 0.5961 | 455 | 0.6179 |
| Study 2 | 53 | 0.3585 | 0.5660 | 0.5660 | 0.3585 | 0.3585 | 53 | 0.3774 |

## Pairwise binary-error correlations

I report Pearson correlations of binary error indicators, also called phi correlations. I use the same complete councils for every pair within a path, over the all-forecast window rather than the test window. Study 2 retains its 53 saved eligible dates. G means Gemma, R Granite, L Llama, P Phi and N Nemo. GR therefore means the Gemma and Granite error pair. All 150 values are defined; I add no significance labels or intervals.

| Path | Complete N | GR | GL | GP | GN | RL | RP | RN | LP | LN | PN |
|---|---|---|---|---|---|---|---|---|---|---|---|
| cell_1 | 455 | 0.0407 | 0.0106 | 0.6215 | 0.7032 | 0.6792 | 0.3222 | 0.1311 | 0.3097 | 0.0730 | 0.6421 |
| cell_2 | 455 | 0.0735 | 0.0823 | 0.5918 | 0.7278 | 0.6476 | 0.3490 | 0.1339 | 0.4018 | 0.1339 | 0.6440 |
| cell_3 | 457 | 0.2398 | 0.1361 | 0.5717 | 0.7663 | 0.6745 | 0.5330 | 0.2251 | 0.4911 | 0.1120 | 0.5485 |
| cell_4 | 456 | -0.0535 | -0.1020 | 0.5102 | 0.7634 | 0.5599 | 0.3358 | 0.0670 | 0.2872 | 0.0097 | 0.5963 |
| cell_5 | 455 | 0.1908 | 0.1202 | 0.6304 | 0.7408 | 0.7361 | 0.4370 | 0.2219 | 0.4103 | 0.1427 | 0.6356 |
| cell_6 | 457 | 0.0533 | -0.0335 | 0.6276 | 0.7112 | 0.6743 | 0.3464 | 0.1217 | 0.3039 | 0.0432 | 0.6367 |
| cell_7 | 456 | 0.0644 | 0.0738 | 0.6562 | 0.7665 | 0.6227 | 0.3811 | 0.1568 | 0.3728 | 0.1310 | 0.6607 |
| cell_8 | 457 | 0.0763 | 0.0713 | 0.6597 | 0.7899 | 0.6431 | 0.3615 | 0.0981 | 0.3745 | 0.1013 | 0.6181 |
| cell_9 | 456 | 0.0845 | 0.0918 | 0.6103 | 0.7731 | 0.6428 | 0.3766 | 0.1431 | 0.4393 | 0.1193 | 0.6094 |
| cell_10 | 456 | 0.0043 | 0.0173 | 0.6873 | 0.8019 | 0.6078 | 0.2382 | 0.0613 | 0.2951 | 0.0566 | 0.6654 |
| cell_3_R2 | 458 | 0.2904 | 0.2070 | 0.6721 | 0.7418 | 0.6829 | 0.5201 | 0.2504 | 0.4882 | 0.1670 | 0.6318 |
| cell_3_R3 | 457 | 0.2694 | 0.2978 | 0.7459 | 0.7759 | 0.6633 | 0.4446 | 0.3181 | 0.4809 | 0.3446 | 0.7381 |
| cell_3_R4 | 457 | 0.2511 | 0.2457 | 0.7149 | 0.7554 | 0.7219 | 0.4249 | 0.2012 | 0.4464 | 0.1879 | 0.6854 |
| cell_3_R5 | 455 | 0.1632 | 0.1760 | 0.6512 | 0.8054 | 0.6540 | 0.3724 | 0.1741 | 0.4574 | 0.1878 | 0.6533 |
| Study 2 | 53 | -0.1393 | -0.4568 | 0.3437 | 0.5898 | 0.6159 | 0.4164 | 0.0195 | 0.1782 | -0.2981 | 0.5077 |

## What the shared errors show

I observe positive Gemma and Nemo error correlations from 0.7032 to 0.8054 across the fourteen synthetic paths, and Granite and Llama correlations from 0.5599 to 0.7361. Other pairs are much weaker or negative. On cell 4 all five scheduled member accuracies are below 0.50, yet Gemma's error correlations with Granite and Llama are negative. Similar average accuracy therefore does not imply identical mistakes. In Study 2, Granite and Llama each score 30/53 and exceed the two-answer oracle's 27/53. This does not violate the bound, which permits only Gemma or majority, not an arbitrary member.

I can describe shared errors and the remaining hindsight opportunity within those two answers. I cannot infer why the models share errors, whether they follow trends, whether cheap signals can predict their mistakes, or whether a controller can realise the oracle gain. Shared difficult dates can contribute to the observed correlations. I make no causal claim, new model-selection recommendation, abstention frontier or cost claim. These already-read results do not restore blinding or change a historical gate.
