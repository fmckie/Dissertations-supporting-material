# Study 1S main-read results

*Drafted 18 October 2026 from the saved result and sealed Study 1S preregistration. I have not rerun the notebook, refitted a model or repeated a bootstrap.*

**I find no registered primary pass among cells 2 to 10.** Each fails all three corrected Gate D conditions. I keep the secondary evidence separate, including the favourable cell 3 repetitions and the conditional tier 1 result for cell 8.

## Sources and scope

I use only the [saved analysis result](../mvp/executed/study1s_all_paths_20261018T210259Z/analysis_results.json) and the [sealed Study 1S preregistration](protocol_generated-returns_2026-10-07.md) for the scientific tables and their interpretation. I copy the saved numerical values verbatim, including their precision, rather than recompute them. The result records completion at `2026-10-18T21:07:03.798917+00:00` and was filed in commit `9172e67818524a1e42498cccdbb28ba43d6efc18`.

| Source | SHA-256 |
|---|---|
| `analysis_results.json` | `1100f001ba19afb97fe2d0c722202179a267be9030ecf66a569d1e6b77b87e75` |
| Study 1S preregistration at the read | `2a152a1d8d5fc28a2fe02862e5fd6b7647d22eee2dff580b17a0594fd80b60a9` |
| Reader copy of the preregistration | `597b505408c81ebe8351fafb4abea6ca8175d7de2f8ce757cb849b9bca862d4f` |

I retain the registered train, calibration and test split of 274, 91 and 93 scheduled dates. The referee predicts council failure, not the next-day direction itself. I distinguish its test AUROC from majority direction accuracy over all 458 scheduled forecasts. I use `3R1` for base cell 3 and `3R2` to `3R5` for its four extra paths.

## Reused cell 1 control

I reuse the saved control tier 0 result identified by SHA-256 `d07b559f288820cfa4db47683e8cef087fce09344b0ea109dc2a1531c6bf27d5`. I do not refit it. Its AUROC is 0.5662878787878788 with ordinary 95% interval [0.44373516848599903, 0.6600485661424608] on 92 complete test dates. Its paired difference against B4 is 0.1269342359767891 with ordinary 95% interval [-0.005960685556273827, 0.2737211429381731] on 91 dates.

All three ordinary Gate D conditions fail for cell 1. The saved control decision is `NO_REGISTERED_TRIGGER`, not a positive result. Cell 1 is outside the nine-cell primary family, and the saved result contains no corrected interval for it. I do not invent one. This P0 random-walk control has the registered direction benchmark 0.522, not a strict fair-coin ceiling.

## Primary tier 0 result

I use the nine-cell family fixed in the [registered endpoints and decisions](protocol_generated-returns_2026-10-07.md#endpoints-intervals-and-decisions). A primary pass requires all three conditions together. The test AUROC point must be at least 0.60, its Bonferroni 99.44% lower bound must be above 0.50, and the paired AUROC difference against B4 must have a 99.44% lower bound above zero. I use the saved `corrected_ci` and `corrected_claim` fields, not the ordinary 95% intervals.

The paired difference uses dates on which both the referee and B4 are available. Its support can therefore differ from the full test AUROC support. I retain both counts rather than subtract AUROCs evaluated on different sets of dates.

| Cell | Complete test dates | Paired dates | Tier 0 test AUROC | 99.44% AUROC interval | Paired AUROC difference against B4 | 99.44% difference interval |
|---|---|---|---|---|---|---|
| 2 | 92 | 91 | 0.49216896060749876 | [0.3916734576339839, 0.5895375082875085] | 0.059350775193798444 | [-0.04227898194912089, 0.23833236667118307] |
| 3 | 93 | 93 | 0.5837209302325581 | [0.43600948022490577, 0.768053402239449] | 0.0711627906976744 | [-0.024485045639115514, 0.21577364742193184] |
| 4 | 93 | 93 | 0.48936170212765956 | [0.3275216603481711, 0.6921764805212879] | -0.015957446808510578 | [-0.25433162163307726, 0.28637767410915593] |
| 5 | 93 | 93 | 0.5755159474671669 | [0.43533950617283956, 0.6937767661254939] | 0.11116322701688552 | [-0.031121853908923143, 0.23050558321686496] |
| 6 | 93 | 93 | 0.49624765478424016 | [0.3503179723754487, 0.6545938472788427] | -0.07973733583489684 | [-0.25614999935159255, 0.17065255312989053] |
| 7 | 93 | 93 | 0.5358851674641149 | [0.4491807580319486, 0.6804296954057883] | 0.0031100478468899517 | [-0.1372428985763943, 0.21515610861675685] |
| 8 | 92 | 91 | 0.506155303030303 | [0.3020197358331416, 0.6392139479905439] | -0.05983527131782951 | [-0.35389988205294337, 0.20653908659061343] |
| 9 | 93 | 93 | 0.5306122448979591 | [0.3448180045219519, 0.7277989133313207] | 0.005102040816326481 | [-0.15222184880749698, 0.1879781772960938] |
| 10 | 92 | 91 | 0.5647619047619048 | [0.3849655469422911, 0.7731606274217336] | 0.030369290573372232 | [-0.16933638038548754, 0.27050691540554894] |

| Cell | AUROC point at least 0.60 | Corrected AUROC lower bound above 0.50 | Corrected paired lower bound above zero | Registered Gate D |
|---|---|---|---|---|
| 2 | FAIL | FAIL | FAIL | FAIL |
| 3 | FAIL | FAIL | FAIL | FAIL |
| 4 | FAIL | FAIL | FAIL | FAIL |
| 5 | FAIL | FAIL | FAIL | FAIL |
| 6 | FAIL | FAIL | FAIL | FAIL |
| 7 | FAIL | FAIL | FAIL | FAIL |
| 8 | FAIL | FAIL | FAIL | FAIL |
| 9 | FAIL | FAIL | FAIL | FAIL |
| 10 | FAIL | FAIL | FAIL | FAIL |

I therefore report zero primary passes. Every primary point estimate is below 0.60, so the absence of a pass is not caused by the multiplicity correction alone. Each reported primary AUROC and paired-difference bootstrap has 2000 valid draws from 2000 attempts, with 0 invalid draws.

## Secondary and descriptive results

**None of the results in this section can create or rescue a registered primary pass.** I retain their ordinary 95% intervals and their different denominators. I do not promote a favourable repetition, pool, control contrast or tier 1 result into the fixed nine-cell family.

### Majority accuracy against the registered Bayes references

I use all 458 scheduled forecasts per path, with incomplete councils counted as wrong. I also retain the complete-council count and accuracy on complete councils. These are direction-forecasting measures, not test-set failure-prediction AUROCs.

I take the Bayes references from the preregistration. P1 uses known parameters and the full-precision latest return, unlike the rounded values shown to the council. The P2 reference remains about 0.52 pending the deferred Monte Carlo check. P3 values are oracle upper bounds with the latent regime known, not attainable benchmarks promised to the council. The saved difference column subtracts the numerical reference used in the JSON. A finite-sample accuracy above a reference is not by itself a contradiction of a population ceiling.

| Path | Scheduled majority accuracy | Ordinary 95% accuracy interval | Complete councils | Complete-vote accuracy | Registered Bayes reference | Saved accuracy minus reference |
|---|---|---|---|---|---|---|
| 1 | 0.48034934497816595 | [0.4279475982532751, 0.5283842794759825] | 455 | 0.4835164835164835 | 0.522 | -0.04165065502183407 |
| 2 | 0.4912663755458515 | [0.4519650655021834, 0.5349344978165939] | 455 | 0.4945054945054945 | 0.534 | -0.04273362445414852 |
| 3R1 | 0.574235807860262 | [0.5262008733624454, 0.6222707423580786] | 457 | 0.5754923413566739 | 0.598 | -0.023764192139738016 |
| 4 | 0.4497816593886463 | [0.39956331877729256, 0.5043668122270742] | 456 | 0.4517543859649123 | 0.598 | -0.1482183406113537 |
| 5 | 0.5305676855895196 | [0.4868995633187773, 0.574235807860262] | 455 | 0.5340659340659341 | about 0.52 | 0.010567685589519593 |
| 6 | 0.5 | [0.45633187772925765, 0.5480349344978166] | 457 | 0.5010940919037199 | about 0.52 | -0.020000000000000018 |
| 7 | 0.5152838427947598 | [0.4672489082969432, 0.5720524017467249] | 456 | 0.5175438596491229 | at most 0.544 | -0.028716157205240234 |
| 8 | 0.49563318777292575 | [0.4497816593886463, 0.5436681222707423] | 457 | 0.49671772428884026 | at most 0.597 | -0.10136681222707422 |
| 9 | 0.5 | [0.4497816593886463, 0.5393013100436681] | 456 | 0.5021929824561403 | 0.551 | -0.051000000000000045 |
| 10 | 0.5240174672489083 | [0.47161572052401746, 0.5720524017467249] | 456 | 0.5263157894736842 | at most 0.570 | -0.045982532751091654 |
| 3R2 | 0.574235807860262 | [0.5262008733624454, 0.6266375545851528] | 458 | 0.574235807860262 | 0.598 | -0.023764192139738016 |
| 3R3 | 0.631004366812227 | [0.5917030567685589, 0.6746724890829694] | 457 | 0.6323851203501094 | 0.598 | 0.03300436681222707 |
| 3R4 | 0.5917030567685589 | [0.537117903930131, 0.6397379912663755] | 457 | 0.5929978118161926 | 0.598 | -0.006296943231441032 |
| 3R5 | 0.6179039301310044 | [0.574235807860262, 0.6506550218340611] | 455 | 0.621978021978022 | 0.598 | 0.019903930131004444 |

I note that 3R1 and 3R2 have the same scheduled accuracy because both equal 263/458 in the saved JSON, while their complete-council counts, complete-vote accuracies and intervals differ.

### Thirteen comparisons with the control

I copy the saved scheduled-accuracy difference for each non-control path against cell 1. The preregistered bootstrap samples the two paths independently rather than pairing equal date labels. These ordinary 95% intervals are descriptive and unadjusted. They share the same observed control path, so I do not treat them as thirteen independent replications of control evidence.

| Path | Majority accuracy minus cell 1 | Ordinary 95% interval |
|---|---|---|
| 2 | 0.01091703056768556 | [-0.05240174672489084, 0.07423580786026202] |
| 3R1 | 0.09388646288209601 | [0.028384279475982543, 0.1637554585152839] |
| 4 | -0.030567685589519666 | [-0.09606986899563319, 0.04148471615720528] |
| 5 | 0.05021834061135366 | [-0.010917030567685563, 0.11790393013100436] |
| 6 | 0.01965065502183405 | [-0.04585152838427947, 0.09170305676855889] |
| 7 | 0.03493449781659386 | [-0.028384279475982543, 0.111353711790393] |
| 8 | 0.015283842794759805 | [-0.05021834061135366, 0.08296943231441045] |
| 9 | 0.01965065502183405 | [-0.052401746724890785, 0.08084061135371157] |
| 10 | 0.04366812227074235 | [-0.019650655021834107, 0.11790393013100436] |
| 3R2 | 0.09388646288209601 | [0.026200873362445476, 0.16593886462882101] |
| 3R3 | 0.1506550218340611 | [0.09170305676855894, 0.21834061135371174] |
| 3R4 | 0.111353711790393 | [0.0393013100436681, 0.1725436681222705] |
| 3R5 | 0.13755458515283847 | [0.07636462882096072, 0.19432314410480345] |

All five cell 3 intervals lie above zero. The other eight include zero. I read this as descriptive evidence for the council responding to strong positive momentum, not as a multiplicity-adjusted superiority claim or proof of test-only forecasting skill.

### Five-path cell 3 pool

I retain every individual cell 3 path rather than selecting the strongest repetition. Each path has its own calibration-selected C and held-out test scores. All intervals in this subsection are ordinary 95% intervals.

| Path | C | Complete test dates | Paired dates | Tier 0 AUROC | AUROC interval | Paired difference against B4 | Difference interval |
|---|---|---|---|---|---|---|---|
| 3R1 | 0.1 | 93 | 93 | 0.5837209302325581 | [0.48085187358939874, 0.7240586369551074] | 0.0711627906976744 | [-5.78703703703715e-06, 0.17698519595176562] |
| 3R2 | 10.0 | 93 | 93 | 0.5580188679245284 | [0.4689800427746856, 0.643390819604678] | 0.00613207547169814 | [-0.17830850928585737, 0.14730107638666726] |
| 3R3 | 0.01 | 93 | 93 | 0.5660098522167488 | [0.4385230138713745, 0.7141676821387688] | 0.024137931034482807 | [-0.11603369218500795, 0.20228204665704638] |
| 3R4 | 0.01 | 92 | 91 | 0.5115562403697997 | [0.39766492707078815, 0.6428683353683353] | -0.015625 | [-0.17092115371185135, 0.20515796703296676] |
| 3R5 | 0.01 | 93 | 93 | 0.6941798941798942 | [0.5758583430250352, 0.8240356839534307] | 0.19417989417989423 | [0.05174806076276653, 0.3786230240046837] |

The saved mean individual AUROC is 0.5826971569847059. The pooled result uses 464 complete test councils and 463 paired dates. Each pooled statistic has 2000 valid draws from 2000 attempts, with 0 invalid draws. It is not a referee fitted to the combined test data. The registered pooled bootstrap resamples within each fixed path and then concatenates the sampled pairs. It ranks scores from five separately fitted referees with potentially different probability scales, so I do not read it as one model evaluated over a longer series or as coverage across unseen paths.

| Pooled statistic | Point | Ordinary 95% interval |
|---|---|---|
| Tier 0 AUROC | 0.568416531636179 | [0.5263074863451592, 0.6259658637748707] |
| Paired AUROC difference against B4 | 0.035983510011778574 | [-0.026045517531449028, 0.10734232870330744] |

I find a pooled AUROC interval above 0.50, but its point remains below 0.60 and its paired difference interval includes zero. Path 3R5 satisfies all three saved ordinary Gate D checks. It is an extra descriptive path outside the fixed primary family, so it cannot turn base cell 3 into a pass, add another primary claim or rescue the main result. The pool also cannot create a pass.

### Conditional tier 1

All ten base cells have finite tier 0 AUROC below 0.60 and therefore meet the saved escalation trigger. The result evaluates tier 1 for these ten cells, not for the four extra cell 3 paths. I retain the saved Gemma 3 4B first-member features alongside tier 0 features and the saved calibration choices. I do not add features or rerun fitting.

These are secondary evaluations after the tier 0 test read, with their own ordinary 95% intervals. Cell 1's tier 0 result is reused from 8 October, but its tier 1 result is new on 18 October. Every saved `rescues_tier0` field is false.

| Cell | Complete test dates | C | Tier 1 test AUROC | Ordinary 95% interval |
|---|---|---|---|---|
| 1 | 92 | 0.1 | 0.5033143939393939 | [0.41812761662679426, 0.5877192893606675] |
| 2 | 92 | 0.01 | 0.5339345040341718 | [0.46322676797991924, 0.6311214505196074] |
| 3 | 93 | 0.1 | 0.5958139534883722 | [0.48242368177613326, 0.7463206227574043] |
| 4 | 93 | 0.01 | 0.5212765957446809 | [0.42160797524795807, 0.6419324656824655] |
| 5 | 93 | 10.0 | 0.5361163227016885 | [0.4058395613820142, 0.6254629629629629] |
| 6 | 93 | 0.01 | 0.46575984990619135 | [0.3541483070500928, 0.5978939614392574] |
| 7 | 93 | 0.01 | 0.5617224880382775 | [0.4904299574694312, 0.6551806632568884] |
| 8 | 92 | 0.01 | 0.6515151515151515 | [0.537678933874586, 0.7344123606889563] |
| 9 | 93 | 10.0 | 0.5403525046382189 | [0.4077713288705313, 0.6867970601140851] |
| 10 | 92 | 0.01 | 0.5809523809523809 | [0.4836423319327732, 0.6806903459058041] |

I preserve the UTC timing fields below rather than present these as evaluations made before seeing tier 0.

| Cell | Tier 0 read completed | Tier 1 started | Tier 1 completed |
|---|---|---|---|
| 1 | `2026-10-08T20:17:50.920475+00:00` | `2026-10-18T21:05:55.896494+00:00` | `2026-10-18T21:06:00.719940+00:00` |
| 2 | `2026-10-18T21:03:13.006445+00:00` | `2026-10-18T21:06:00.720070+00:00` | `2026-10-18T21:06:04.621081+00:00` |
| 3 | `2026-10-18T21:03:26.433466+00:00` | `2026-10-18T21:06:04.621226+00:00` | `2026-10-18T21:06:08.582588+00:00` |
| 4 | `2026-10-18T21:03:40.034622+00:00` | `2026-10-18T21:06:08.582716+00:00` | `2026-10-18T21:06:14.084268+00:00` |
| 5 | `2026-10-18T21:03:53.752812+00:00` | `2026-10-18T21:06:14.084396+00:00` | `2026-10-18T21:06:18.119562+00:00` |
| 6 | `2026-10-18T21:04:07.244786+00:00` | `2026-10-18T21:06:18.119677+00:00` | `2026-10-18T21:06:22.055138+00:00` |
| 7 | `2026-10-18T21:04:22.201285+00:00` | `2026-10-18T21:06:22.055262+00:00` | `2026-10-18T21:06:27.044869+00:00` |
| 8 | `2026-10-18T21:04:35.706254+00:00` | `2026-10-18T21:06:27.045039+00:00` | `2026-10-18T21:06:31.437132+00:00` |
| 9 | `2026-10-18T21:04:49.151104+00:00` | `2026-10-18T21:06:31.437256+00:00` | `2026-10-18T21:06:35.405245+00:00` |
| 10 | `2026-10-18T21:05:02.667541+00:00` | `2026-10-18T21:06:35.405366+00:00` | `2026-10-18T21:06:39.796602+00:00` |

Only cell 8 has a tier 1 ordinary interval wholly above 0.50. I report that favourable secondary result without treating it as a corrected primary finding. It cannot change cell 8's tier 0 failure or create a registered pass.

### Ordinary base-cell intervals for comparison

I retain these saved ordinary 95% intervals for comparison with the original analysis. They do not replace the corrected primary intervals. Cell 5's ordinary paired lower bound is above zero, but its corrected bound is not, and its AUROC point is below 0.60. No base cell passes all three ordinary tests either.

| Cell | Ordinary 95% tier 0 AUROC interval | Ordinary 95% paired-difference interval |
|---|---|---|
| 1 | [0.44373516848599903, 0.6600485661424608] | [-0.005960685556273827, 0.2737211429381731] |
| 2 | [0.4226857991093518, 0.5658645140428676] | [-0.005793681424297908, 0.19201542033274888] |
| 3 | [0.48085187358939874, 0.7240586369551074] | [-5.78703703703715e-06, 0.17698519595176562] |
| 4 | [0.3670440398381575, 0.6393580840455839] | [-0.1725544086859145, 0.1965831787260358] |
| 5 | [0.4767325581395349, 0.662820188471206] | [0.006996650011355979, 0.18968539562289538] |
| 6 | [0.3993205868205868, 0.6148573330194146] | [-0.2148895348837208, 0.11407351836117242] |
| 7 | [0.478886543673129, 0.6391750841750842] | [-0.08676291423001951, 0.17446487479382217] |
| 8 | [0.34767413934214797, 0.588343030860392] | [-0.30759473426853173, 0.09757350032959786] |
| 9 | [0.4027828101062666, 0.6793141727008836] | [-0.10890113415053272, 0.15081918299470554] |
| 10 | [0.4394015831758034, 0.7138034831049538] | [-0.09946138029679955, 0.19388546709975277] |

### Mechanical context, not extra success criteria

I retain the saved aggregate up-vote share and disagreement alongside the statistical results. All fourteen paths have saved `member_mechanics_pass` and `a2_floor_pass` values of true. The original disagreement band does not pass on every path. These diagnostics do not create a Gate D pass or change Study 1's historical Gate C FAIL.

| Path | Up-vote share | Disagreement | Original disagreement band |
|---|---|---|---|
| 1 | 0.5032794053344993 | 0.6263736263736264 | FAIL |
| 2 | 0.5413205072146917 | 0.6087912087912087 | FAIL |
| 3R1 | 0.4643949322848405 | 0.5470459518599562 | PASS |
| 4 | 0.5699300699300699 | 0.6798245614035088 | FAIL |
| 5 | 0.48316571928290336 | 0.5538461538461539 | PASS |
| 6 | 0.5539536915683705 | 0.6345733041575492 | FAIL |
| 7 | 0.5804195804195804 | 0.5942982456140351 | PASS |
| 8 | 0.6024464831804281 | 0.6039387308533917 | FAIL |
| 9 | 0.541958041958042 | 0.5942982456140351 | PASS |
| 10 | 0.611451048951049 | 0.6359649122807017 | FAIL |
| 3R2 | 0.506113537117904 | 0.5218340611353712 | PASS |
| 3R3 | 0.5574486675404107 | 0.47045951859956237 | PASS |
| 3R4 | 0.4744429882044561 | 0.5120350109409191 | PASS |
| 3R5 | 0.5163970266724968 | 0.5406593406593406 | PASS |

## What I take from the pattern

I map the findings to the [preregistered pattern reading and secondary interpretation](protocol_generated-returns_2026-10-07.md#endpoints-intervals-and-decisions) and the [limit on synthetic claims](protocol_generated-returns_2026-10-07.md#resource-limit-and-reporting). The primary evidence does not support the reading that the framework works, because no non-control base cell passes. I also do not describe the whole study as all null, because majority accuracy on each of the five strong-positive-momentum paths has a descriptive advantage over the control.

My closest reading is that the council sees some injected directional signal but the tier 0 referee fails the registered bar. I limit that statement to the positive-momentum pattern rather than claiming that the council learns every process. It concerns all-scheduled majority accuracy, not a new confirmatory test-only comparison. In a descriptive post-read reading, I note that cell 4 (P1, phi = -0.30) has the table's lowest majority accuracy, 0.4497816593886463, below the control and about 0.148 below its reference. The five strong positive-momentum paths range from about 0.574 to 0.631, which together with cell 4 is consistent with a council that extrapolates recent direction rather than detecting the injected pattern in general. Cell 9 (phi = +0.15, accuracy 0.5) does not fit that reading cleanly, and this is not a registered test. I cannot distinguish missing referee features from little predictable variation in failure risk with these results.

I retain the registered dial order of cells 4, 2, 9 and 3 for P1, cells 5 and 6 for P2, and cells 7, 10 and 8 for P3. I do not fit a trend, interpolate a threshold or pick a new cutoff from these points. The saved P2 corrected-contradiction list is empty. The favourable descriptive 3R5, pooled and tier 1 signals remain visible, but I do not use them to rescue a primary claim or explain away the failed gates. Failure to pass is not proof that every underlying AUROC equals 0.50.

## Link to Study 1

I keep the [Study 1 null](../5.2-real-returns/notebook_warning-after-gemma-reply_2026-09-16.ipynb) as the real-market result, separate from this synthetic replication. Study 1S gives me a descriptive example of the council responding to synthetic positive momentum, but no registered tier 0 pass. I do not infer a finance-forecasting gain or reopen Study 1 from these secondary signals.

## Limitations

- I retain the deferred P2 Monte Carlo precision and P3 latent diagnostics. The saved method names both as deferred and leaves analysis children 27 and 28 unconsumed. I have no new Monte Carlo estimate of the P2 sign ceiling or latent-regime diagnosis, so I keep the approximate and oracle labels rather than claim those checks are complete.
- I retain the declared tokenizer limitation. Neither the saved result nor the preregistration provides a tokenizer audit or quantifies its effect. I cannot use it as an explanation for the null primary result or claim that a tokenizer correction would improve it.
- I retain the false S&P 500 prompt framing required by the unchanged-prompt design. The data are synthetic even though the prompt describes S&P 500 returns. That framing could affect model behaviour, and these results do not establish transfer to real S&P 500 forecasts or show what a correctly labelled synthetic prompt would produce.
- I retain the coarse Bonferroni tails. The saved primary intervals use 2000 valid draws and record only 5.555555555555555 expected draws per corrected tail. I report the percentile limits without increasing resamples or softening the rule after the read. The ten-day blocks and fixed paths also do not measure every source of long-run or between-path uncertainty, particularly for persistent P3 regimes.

## Tracker proposals for approval

I have not changed [E-18](../PROJECT-TRACKER.md#3-experiments). I have not adopted these proposals or authorised another read here.

| E-18 cell | Proposed change, not applied |
|---|---|
| Status | I would retain `IN PROGRESS`. The main read is complete, but P2 and P3 diagnostics remain deferred. I would not mark the whole study complete without a separate decision on those outstanding checks. |
| Blocked by | I would replace the statement that the main read has not run with its completed and filed 18 October read and zero registered primary passes. I would retain the historical control decision, tokenizer limitation, thirteen-receipt condition and reuse of control tier 0 without refitting. I would identify deferred P2 and P3 diagnostics as unresolved, without authorising them or a retry. |
| Evidence | I would add the filed result in commit `9172e67818524a1e42498cccdbb28ba43d6efc18` and this report, keeping the signed authority and existing evidence. I would distinguish the failed primary family from descriptive cell 3, pooled and tier 1 findings. |
| Next action | I would replace the instruction to make the one main-read attempt with review of this report and a separate decision on whether and how to close the deferred diagnostics. Further reads, collection, refitting or scientific changes would need a new decision. |
| Change history on approval | If I approve the change, the entry will identify the E-18 changes, this report, the filing commit and my decision. No notice is on file. |

I make no proposal to change another tracker row, the sealed protocol, a saved value or the completed evidence. I used no Drive or network access and executed no study code while drafting this note.
