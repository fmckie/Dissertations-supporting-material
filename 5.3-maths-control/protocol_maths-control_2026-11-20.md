# Maths positive control, draft pre-registration

*Draft, 12 November 2026. UNSEALED. I approved the [one-page plan](Draft%20-%20Plan%2C%20Maths%20Positive%20Control%2C%2012%20November%202026.md) on 12 November 2026, which covers drafting this protocol and its notebook only. The tracker carries the study as E-21, NOT STARTED. I confirmed on 12 November that the study had been discussed on the call that day. No seal, pilot or model run is recorded.*

[Planning map](MAP.md) | [One-page plan](Draft%20-%20Plan%2C%20Maths%20Positive%20Control%2C%2012%20November%202026.md) | [Notebook source](notebook_maths-control-before-run_2026-11-20.ipynb)

## Question and boundary

I ask whether the council's own signals rank its errors on a task where every question has one right answer. Study 1 gave failure-prediction AUROCs of 0.499 and 0.542 on real returns. Study 1S gave 0 of 9 registered passes on synthetic paths. My reading is that next-day direction is close to a coin flip, so little about the council's errors can be known in advance. A maths question has no outcome noise, so the same signals should rank the council's errors there if that reading is right.

This study is a positive control for that reading. It changes no result or verdict of Studies 1, 1S or 2, and the market studies stay the core of the thesis. I reject switching testbed outright, because my [project definition](../Draft%20-%20Project%20Definition%20Roadmap%20Revision.md) already calls cost-aware cascades and routing crowded and claims no novelty there.

I took four points from my notes of 22 October (1, 2, 4 and 5): look for one small positive finding, use data away from the S&P 500, simplify the approach and build on research with an existing finding. The preference was for synthetic data. This benchmark uses templates rather than a process I designed. The discussion on 12 November covered the study. The person I consulted had not seen this protocol.

## What I knew before writing

I knew every filed result of Studies 1, 1S and 2. I knew the exploratory vote-split results of 29 October, where disagreement did not rank real-data failure (AUROC 0.517, interval 0.472 to 0.560). I had prepared a post hoc ceiling calculation for the synthetic cells, checked locally and not yet run in Colab. I expect a pass here, because published work reports that agreement between model answers tracks correctness on reasoning benchmarks. I have read that literature mostly as abstracts and have not checked novelty.

On 12 November I downloaded the two pinned benchmark files and inspected their structure only, meaning row counts, identifiers, answer format and lengths. No model has answered a benchmark question, and I have seen no model output on this task.

## Data and sample

| Item | Fixed value |
|---|---|
| Dataset | `apple/GSM-Symbolic`, revision `93b5b3758d9d9841ffe81d6cd2ae2b030685b078` |
| Main file | `main/test.jsonl`, SHA-256 `945055837b232bd9b56827b1e3a5aa019075f29e8ba4669d9a9df8b4439a291f` |
| Fallback file | `p1/test.jsonl`, SHA-256 `5478fe81b9cdc5d9447514ca68b0dfbb6cb01b7227fefadf143469b103b592ac` |
| Structure of each file | 5,000 rows, 100 templates numbered 0 to 99, 50 instances numbered 0 to 49 |
| Main sample | instances 0 to 4 of every template, 500 questions |
| Pilot sample | instance 49 of templates 0 to 59 in the main file, 60 questions |
| Truth | the number after `####` on the last line of the `answer` field |

Apple published the data on 8 December 2024, after my roster's latest documented cutoff of August 2024. I reject GSM8K and MATH, both from 2021, because every member could have seen their answers. Each template derives from a GSM8K test question, so the date is a timing safeguard, not an audit. I take five instances per template, not more, because instances of one template share their structure and add little independent information. I leave the `p2` file unused.

The licence is CC BY-NC-ND 4.0 and each row carries a canary string against training-data leakage. I file question identifiers, parsed answers, signals and hashes. The raw replies can quote a question, so they stay in my private evidence folder.

## Council, prompt and generation

The roster, pinned revisions, query order (Gemma, Granite, Llama, Phi, Nemo), greedy decoding and bfloat16 weights are those of the Study 1S council run, as are the model library versions (transformers 5.3.0, accelerate 1.14.0 and huggingface_hub 1.24.0). The generation function is copied from that notebook unchanged, so each reply stores the same signals, namely token count, mean and minimum log-probability, first-token entropy and latency.

Three things change. The system line is `You are a careful maths problem solver.` The user prompt is the text below, with the question in place of `{question}`. The cap is 256 new tokens, with one retry at 512 when a reply has no readable answer, against 24 and 48 in Study 1S.

```
Solve the problem below. Show your working in at most six short lines.
Then finish with exactly one JSON object on its own line:
{"answer": a number, "confidence": a number between 0.0 and 1.0}
The confidence is the probability that your answer is correct.

Problem: {question}
```

I allow brief working because a small model asked for a bare number has no room to compute it. I reject the paper's eight-shot prompt, because I need the same reply format and stored signals as the market studies more than accuracy comparable with published tables. I drop the ten-session rerun of Study 1S, because nothing in this study rests on regenerating an answer.

## Parsing and votes

I scan brace blocks with no braces inside them, from last to first. I take the first block that decodes as JSON and has a readable `answer` field. I use finite JSON numbers as they are and reject nulls and booleans. For other values I remove commas from their text and take the first decimal number, including a leading minus if present. This accepts `"$1,200 for 3 items"` as 1200, not 3. I keep that rule rather than requiring a bare numeric value.

If no JSON candidate works, I take the last loose match. The parser looks for `answer` anywhere in the text, ignoring case, followed by `is`, `:` or `=` and a decimal number. It allows a quote after `answer`, a quote before the number and a dollar sign. The exact patterns are in `parse_reply` and `to_number`. I reject the dataset card's rule of taking the last number in the reply, because my replies end with a confidence.

A member with no readable answer after both attempts casts no vote. I report each member's share of readable, retried and loosely parsed answers.

Two answers match when they are equal after rounding to six decimals. I use this rule for voting, correctness against truth and adaptive agreement. An unreadable answer never matches. The council answer is the number that at least three members give. A question with no such number has no majority, and I say the council declined. The vote split is five minus the size of the largest group of matching answers, so it is 0, 1 or 2 when a majority exists. Council failure means a majority exists and differs from the truth.

## Endpoints, intervals and decisions

**Primary endpoint.** AUROC of the vote split for council failure, on main-sample questions with a majority. A larger split predicts failure. Ties count as half. The score needs no fitting, so every question tests it. I reject refitting the tier 1 referee of Study 1, which would spend most templates on training.

**Prediction and outcomes.** I predict a pass. A pass needs an AUROC of at least 0.60 and a 95% interval whose lower limit is above 0.50. This is the Gate D bar of the [Study 1 pre-registration](../5.2-real-returns/protocol_real-returns_registered-2026-08-05_amended-2026-09-18.md) without its persistence comparison, which needs a time order. I call the result partial only if the AUROC reaches 0.60 and the interval includes 0.50, counting either endpoint. I call it a fail otherwise, unless the result is not assessable. I call it not assessable with fewer than 20 council failures or if the AUROC or either interval limit is undefined. The 20-event floor is the one A2 set for rescues.

**Interval.** I use a percentile interval from 2,000 resamples of whole templates, drawn with `np.random.default_rng(20261116)`. Every interval in the study starts from that seed. I drop and count any resample in which the AUROC is undefined. If no templates remain after filtering, or no draw gives a defined AUROC, I report the interval as undefined and all 2,000 draws as undefined. I reject resampling single questions, because five instances of one template are not independent.

**Sensitivity.** I repeat the primary on all main-sample questions with declined questions counted as failures. It cannot change the primary outcome.

**Secondary endpoints, descriptive.** The first is the AUROC of Gemma's doubt, the negative of its mean token log-probability, for council failure. I use the majority questions with finite doubt and report how many majority questions I leave out. I do not fill in missing or non-finite doubt because an invented score could change the ranking. The second replays four policies on all main-sample questions. Fixed-1 takes Gemma's answer. Fixed-2 buys Gemma and Granite and returns Granite's answer, retaining D-05's Granite priority. Study 2 excluded incomplete councils, so D-05 did not settle unreadable answers. For this control I count an unreadable Granite answer as wrong and unanswered, still charging two queries, rather than falling back to Gemma. On 16 November 2026 I chose this rule while the protocol was still unsealed. Fixed-5 takes the majority and declines without one.

I use the [A2 form](../5.4-stopping/protocol_stopping-frozen-specification_2026-10-09.md). The adaptive policy keeps Gemma's answer only if it is readable and Gemma's doubt is finite and at or below the threshold. It does not treat missing or non-finite doubt as certainty. Whenever it does not keep Gemma's answer, it buys Granite and accepts an answer only if both answers are readable and match. If they do not, it buys the rest of the council and takes the majority, or declines if there is none. An unreadable Gemma answer therefore costs five queries even when its doubt is at or below the threshold. On 20 November 2026 I chose to keep this rule while the protocol was still unsealed. The adaptive policy reacts to the replies, but the fixed policies do not change who they ask or which rule they use to answer. That is why Fixed-1 counts an unreadable Gemma answer as wrong and unanswered at one query, and Fixed-2 does the same for an unreadable Granite answer at two queries.

I set the threshold at the median of the finite Gemma doubt scores across the main sample and report the number left out. This uses no answer key. I reject fitting the threshold on outcomes, which would need a held-out split. If no score is finite, I report that there is no median and replay adaptive without ever keeping Gemma's answer on its own. I still replay every question.

I charge each policy one query per member it asks. I do not count the retry at 512 tokens as a second query. I report each member's share of questions that needed a retry so the reader can see how often this count leaves out a call.

For each policy I report accuracy with declined or unreadable answers counted as wrong, coverage and mean queries per question. I report the accuracy gap between the adaptive policy and Fixed-5 with its interval. I keep the full-sample threshold fixed in each resample rather than recomputing it, because the interval compares the policy I chose with Fixed-5. For the figure I use 21 quantiles of the finite doubt scores at levels from 0% to 100% in steps of 5%. I also plot a separate reference that never keeps Gemma's answer on its own. If there is no finite score, I show just that adaptive reference alongside the fixed policies.

**What each outcome means.** A pass supports my reading of the market nulls without proving it, because maths and markets differ in more than outcome noise. It is a known kind of result, so I present it only as a control. A partial result reaches the point estimate I predicted but does not rule out chance. A fail means the models' own signals are weak even without outcome noise, and my reading loses its support. For a not assessable result I report whether the failure count fell below 20 or the AUROC or interval was undefined. I report every outcome at the same prominence, with every secondary result.

## Pilot and its two rules

The pilot asks the five members the 60 pilot questions, which are never part of the main sample. It answers two questions and no others.

**Parse rule.** Every member must give a readable answer on at least 95% of the pilot questions. If one does not, I revise the prompt once, judging by parse counts and raw replies, and repeat the pilot. A second failure ends the study under the stop rule.

**Difficulty rule.** If the council fails or declines on fewer than 10% of the pilot questions, the main run uses the `p1` file with the same sample rule. I fix this now so the choice of file cannot follow the main result. I run no second pilot on `p1`.

The pilot also times the queries. I confirm that the Colab balance covers the projected main run before it starts.

## Resource limit, stop rule and reporting

The main run needs 2,500 queries on a Colab Pro A100, and the pilot 300. The [Study 1S authority](../study1s/authorisations/2026-10-15-remaining-paths.md) put 2,290 short queries at about 41 minutes, at 5.3 units per hour. Longer replies make my guess 3 to 5 hours, or 16 to 27 units, until the pilot measures it.

The original dates slipped because of the pre-seal audit. On 20 November 2026 I moved them before any model had answered a benchmark question. I now aim to seal by Saturday 21 November, run the pilot on Sunday 22 November, finish the main run by Tuesday 24 November and write up by Friday 27 November. If the main run is not complete and checked by Friday 27 November, I drop the study, run nothing further and cite published results. The final paper is due on 15 December.

The CPU analysis mounts Drive and also downloads and hash-checks the pinned benchmark file selected by the pilot. It needs NumPy, pandas, scikit-learn, matplotlib and `huggingface_hub` with `hf_hub_download` supporting `repo_type` and `revision`. On 20 November 2026 I ran a scratch cell in a fresh Colab runtime on an L4 because no A100 was available. I used stock `huggingface_hub` 1.33.0 to download the pinned benchmark file with `repo_type` and `revision`. Its SHA-256 matched the pinned digest. I checked the download call and the hash, not the full analysis stage. If its Hub package is absent or incompatible, I install `huggingface_hub==1.24.0` before analysis. No model package or GPU is needed for analysis.

I read the main answers once. The analysis stage checks the hash of the saved answers and writes a claim file before loading them. I file the executed pilot, main and analysis copies and one results note. If I depart from this protocol, I report the departure, its reason and its timing beside the result.

## Sealing

I must decide separately whether to seal the protocol. At sealing I commit this protocol and the notebook source together and record both SHA-256 digests, the UTC time and the commit in the tracker's change history for E-21. I then paste the protocol digest into the settings of the run copy. A run copy differs from the sealed source only in its settings cell. Neither digest is recorded in this draft.
