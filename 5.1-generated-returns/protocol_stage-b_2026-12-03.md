# Stage B, stronger lag-one paths, pre-registration

*Sealed before any Stage B forecast. The seal time is in the [seal file](seal_stage-b_2026-12-03.json) and I state it nowhere else. The go or no-go gate for this run failed, with 0.706 printed against a threshold of 0.722, and I run Stage B by my own decision against that result. The tracker carries no row for this run. I assume neither further approval nor notification.*

[Planning map](MAP.md) | [Go or no-go rule](protocol_stage-b-go-or-no-go-rule_2026-11-30.md) | [Notebook source](notebook_stage-b-before-run_2026-12-03.ipynb) | [Seal file](seal_stage-b_2026-12-03.json)

## The decision to run and what it overrides

I run Stage B against three records I filed myself, and I do not claim that any of them was met. The first is the [go or no-go rule](protocol_stage-b-go-or-no-go-rule_2026-11-30.md) of 30 November 2026. It let Stage B go ahead only if the optimal direction accuracy at phi = +0.60 printed at or above 0.722. The Colab run of the same day printed 0.706, so the rule gave a no-go, and the note says "I do not move the threshold". The gate failed and it stays failed. The second is the deadline in the same note, under which Stage B does not run unless its protocol is sealed by the end of 2 December 2026. The seal file holds the time read from the clock at sealing and says whether that time falls before or after the deadline. I state no seal time in this protocol, so the two cannot disagree. The third is the experiment freeze of 23 October 2026 in row E-11 of the [project tracker](../PROJECT-TRACKER.md). Stage B is a new model experiment after that freeze.

The decision to run is mine. It departs from the verdict section of the 30 November note, which says Stage B does not run and becomes Future Work. I made that decision while preparing this protocol. The note asked for that decision to be dated. I attach no date to it here, because the seal time is the only clock reading in this record and it dates the seal, not the decision. I do not argue that the rule was wrong, that 0.706 is close enough to 0.722 or that the threshold should move. A reader should weigh every Stage B result knowing that the +0.60 path is less answerable than the bar I set for it.

Nothing in the design changes. The two settings, the predictions and the reading rule are those of the 30 November note, copied below as they stand. That note left the interval method and seed to this protocol, and I fix them here. I have not given notice of this run. The tracker carries no row for Stage B, because a row needs my explicit permission and I have not yet given it. Stage B changes no registered verdict. Study 1S keeps zero primary passes out of nine.

## What I knew before sealing

I knew every filed result of Studies 1, 1S and 2, of the maths control and of the post hoc analyses in tracker rows E-22 to E-27. From the [failure ceiling results](results_generator-ceiling-and-power_2026-11-30.md) I knew the optimal direction accuracies at phi = +0.60 and -0.60 (0.706 and 0.705), the copy-ensemble ceilings there (0.679 and 0.684) and the toy ensemble's sizes in the second table below. From the [stored-output checks](results_stored-output-checks_2026-10-22.md) I knew that the majority's copy effect ran from 0.579 to 0.656 on the nine P0 and P1 paths, with 0.610 at phi = -0.30.

No ensemble member has forecast a path at either Stage B setting. The two paths come from children 14 and 15 of root 42. Study 1S spawned children 0 to 13 of that root, and I found no filed notebook that draws a later child. The notebook's hand-worked checks and its mock runs draw from root 999, so no Stage B path existed when I sealed this protocol.

## The two paths

| Item | Fixed value |
|---|---|
| Process | P1 of Study 1S, `x(t+1) = mu + phi * (x(t) - mu) + sd * sqrt(1 - phi**2) * epsilon(t+1)` |
| Settings | phi = +0.60 and phi = -0.60, one path each |
| Generator code | `generate_p1`, `make_panel` and the `registered` parameters, copied as whole cells from the sealed [generator notebook](../colab_study1s_generators.ipynb), SHA-256 `1809355ad5519d1b555f869e31118aa25e1151fe393e873a0bffba09fcc95c9a` |
| Fixed parameters | mean 0.0623 and standard deviation 1.1488, in percent per day, with a burn-in of 500 transitions |
| Calendar | [`study1s/xnys_sessions_20240903_20260731.csv`](../study1s/xnys_sessions_20240903_20260731.csv), 479 sessions, SHA-256 `4e3d9cfbb9315580f3856cfbbb31fd27f26ea6ad75aed3524b3bfbd744a6c6a9` |
| First close | 5528.93 |
| Forecast sessions | rows 21 to 478 of each path, 458 per path, after the 21-session warm-up of Study 1 |
| Seeds | `np.random.SeedSequence(42).spawn(16)`, child 14 for phi = +0.60 and child 15 for phi = -0.60 |

I reject a new root seed, because it would be a second number chosen at sealing. Children 14 and 15 are the next two after the fourteen Study 1S paths, and I give +0.60 the first of them to follow the sign order of cells 3 and 4. I do not clip, rescale or replace a path after seeing it. The read prints a SHA-256 digest of each path's returns, so a later rebuild from the seeds can be checked against the path the members saw.

## Ensemble, prompt and collection

The five members, their pinned revisions, the query order (Gemma, Granite, Llama, Phi, Nemo), greedy decoding and bfloat16 weights are those of the Study 1S collection. I copy `CFG` unchanged from its [collection notebook](../colab_study1s_council.ipynb), SHA-256 `e98427b27b0ebbd593b93b8b5eecfbc2ce64b02ec8595eae1d02e52fb6c2d243`. The system line, the user prompt with its S&P 500 wording, the ten sessions of context, the cap of 24 new tokens and the one retry at 48 therefore stay as they were. The prompt builder, the parser and the generation function are copied as whole cells from the same notebook. The library pins are transformers 5.3.0, accelerate 1.14.0 and huggingface_hub 1.24.0, which last ran on 23 November 2026 for the maths control.

I load one model at a time. I collect the whole phi = -0.60 path first, because that path decides the reading, and then the phi = +0.60 path. The prompt for a session holds the ten dated returns up to the prior close and the date of the session, and nothing later. I drop the ten-session rerun of Study 1S, because nothing in this read rests on regenerating an answer. I load Nemo's tokenizer as every earlier study did, with the limitation that the [16 October note](Note%20-%20Mistral%20Nemo%20Tokenizer%20Limitation%2C%2016%20October%202026.md) records.

## The seal check before any forecast

The run folder on Drive holds the seal file, this protocol, the calendar and a reference copy of the notebook source. The first code cell hashes the protocol, the calendar and that copy and compares each digest with the seal. It also hashes a canonical JSON of the live design and compares it with the seal's design digest. The design is `CFG` with its members, revisions and prompts, the three pins, the seeds, the two phi values and the bootstrap settings. A missing seal or any mismatch stops the run before a model is downloaded.

I do not edit the source after the seal. I reject a `STAGE` constant and a pasted hash in the source, because either one changes the file after it is hashed. The stage comes from the environment variable `KWIW_STAGE`. Colab does not set it, so Run all there is the real run. My local runs set it to `checks` for the hand-worked tests or to `mock` for an invented model.

A notebook cannot hash itself inside Colab. The seal check therefore proves the inputs and the design values, not every line of running code. After the run I compare each code cell of the executed copy with the sealed source.

## Records and the completeness rule

Each record is one member's reply for one session of one path, written as one JSON line and flushed as soon as it exists. A reply that does not parse after the retry is still written, with its parse status and a null `answer`. When I run all cells again after a dropped session, the notebook skips every saved key. A torn last line, from a session that died while writing, is dropped and asked again.

The read builds the expected key set before it computes anything. Five members, two paths and 458 sessions give 4,580 keys. It needs exactly one record per key, with no duplicates and no extras. A missing key means a forecast that was never collected, and it stops the read with the list of gaps. A recorded parse failure is different. It counts as collected, and that session is left out of the read as an incomplete ensemble. I report the count of unparsed replies for each member and path. I reject counting an incomplete ensemble as wrong, because the copy effect has no value for a missing majority and I want both deciding statistics on the same sessions.

## The read

The majority is the direction at least three of the five members give, on sessions where all five replies parsed. Yesterday counts as up when the newest return in the prompt is above zero. The copy effect is the share of up majorities after an up yesterday minus the share after a down yesterday, as in the stored-output checks. Majority accuracy is the share of complete ensembles whose majority matches the session's direction. The vote split is the size of the minority, so 0 is unanimous and 2 is three against two.

Every interval is a 95% percentile interval from the moving-block bootstrap that the earlier studies used, with blocks of 10 sessions and 2,000 resamples. For each path I draw the resamples from `np.random.default_rng(42)` over all 458 scheduled sessions, so the blocks stay whole in calendar order. Each statistic is computed on the complete ensembles inside a resample, and every statistic of a path sees the same 2,000 resamples. A resample in which a statistic has no value is dropped for that statistic, and I report how many were kept.

I read the -0.60 path on its copy effect and its majority accuracy, with 95% intervals. I read a fixed habit if the copy effect interval sits above zero and the accuracy interval sits below 0.50. I read the pattern if the copy effect interval sits below zero and the accuracy interval sits above 0.50. Any other outcome I report as not separated. An interval sits above a value when its lower limit is greater than that value, and below it when its upper limit is less. A limit equal to the value does not count, and an interval with no value gives not separated.

The +0.60 path has no verdict, because both columns of the table below predict the same result there. If its copy effect interval does not sit above zero, or its accuracy interval does not sit above 0.50, both columns have missed on that path. I report that beside the -0.60 verdict and do not change the verdict.

Beside the two deciding statistics I report four things that do not decide. They are the vote-split AUROC for a wrong majority with its interval, the share of wrong majorities at each vote split with its counts, each path's own copy effect as a reference, and each member's counts of parsed and retried replies with its share of up votes.

## Predictions, copied from the 30 November note

| Quantity | Path | If the ensemble reads the pattern | If the ensemble follows a fixed habit |
|---|---|---|---|
| Copy effect of the majority | phi = +0.60 | Above zero | Above zero, near the filed 0.579 to 0.656 |
| Copy effect of the majority | phi = -0.60 | Below zero | Above zero, near the filed 0.579 to 0.656 |
| Majority accuracy | phi = +0.60 | Above 0.50 | Above 0.50 |
| Majority accuracy | phi = -0.60 | Above 0.50 | Below 0.50 |
| Vote split against a wrong majority, as an AUROC | phi = +0.60 | Above 0.50 | Above 0.50 |
| Vote split against a wrong majority, as an AUROC | phi = -0.60 | Above 0.50 | Below 0.50 |

The toy ensemble in the filed copy of the ceiling notebook gives sizes for the fixed-habit column. Its five members each vote yesterday's sign plus independent noise, set so that its copy effect prints as 0.612. I copy the two rows below from the [failure ceiling results](results_generator-ceiling-and-power_2026-11-30.md).

| phi | Majority accuracy | Vote-split AUROC | Wrong when unanimous | Forecasts needed for 80% power on the vote split |
|---|---|---|---|---|
| -0.60 | 0.338 | 0.384 | 0.802 | 215 |
| +0.60 | 0.664 | 0.616 | 0.197 | 216 |

These are the predictions of a hand-set model, not evidence. The vote-split rows rest on that toy, whose members err independently, so I report them beside the reading and do not use them to decide.

## No rescue

I make one run and one read. I add no second setting, no replacement path and no further endpoint after the seal. If the verdict is not separated, I report it as that. I do not rerun a member, reword a prompt or widen the parser to change a result. A dropped Colab session that resumes from the saved records is the same run.

## Resources and the stop rule

The run needs 4,580 short forecasts on a Colab Pro A100. The [Study 1S authority](../study1s/authorisations/2026-10-15-remaining-paths.md) put 2,290 of them at about 41 minutes, so I expect about 1.5 hours and 8 to 10 units at the October rate of 5.3 units an hour. The setup cell stops before any forecast if no A100 is available or the pins fail on the current Colab image. I do not substitute a smaller GPU, quantised weights or other library versions. If the run cannot finish under these rules, I report Stage B as not run. The paper rewrite, the reflective essay and the video are still due on 15 December 2026, and Stage B takes time from them.

## Limits

A not separated verdict is a real risk. The toy says 215 forecasts give 80% power on the vote split at phi = -0.60 and a path holds 458, but the real members share errors and the toy's do not. Each setting has one path, so a verdict describes one realisation of 458 sessions and not the setting in the long run. The prompt still names the S&P 500 while the returns are synthetic, as in Study 1S. The copy effect looks only at yesterday and not at the other nine returns in a prompt.

The gate that failed asked whether a perfect reader of the pattern could match Gemma's maths accuracy at phi = +0.60. It could not, at 0.706 against 0.722. Stage B was planned as a test at a setting about as answerable as the maths control, and it does not have that standing. The seal check in the notebook covers the inputs and the design values, and the comparison of cells after the run covers the rest. Stage B runs with no tracker row until I give permission for one.

## Sealing and filing

At sealing I write the seal file with the UTC time read from the clock at that moment, the comparison of that time with the 2 December deadline, the failed gate, and SHA-256 digests of this protocol, the notebook source, the calendar and the design. I commit the protocol, the notebook and the seal together before any forecast, so the commit time precedes the run. After the run I file the executed notebook and the outputs under `stageb/executed/` and write one results note in `Analysis/` that states the failed gate beside the verdict. If I depart from this protocol, I report the departure, its reason and its timing beside the result.
