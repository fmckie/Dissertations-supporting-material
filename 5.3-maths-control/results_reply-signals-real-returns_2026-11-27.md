# Failure-predictor input breakdown on real returns, results, 27 November 2026

*Filed 27 November 2026 under row E-24 in the [project tracker](../PROJECT-TRACKER.md). Post hoc and exploratory. I take every number below from the printed outputs of the [executed notebook](notebook_reply-signals-real-returns_2026-11-27.ipynb) and none from the dry run on invented replies that came before it. Sums, gaps between two printed values, counts of readings and row counts worked out from printed shares are my own arithmetic on those printed values, and I say "by my arithmetic" or "by my count" where I use them. The maths values I set beside them come from the filed [E-23 results note](results_reply-signals-maths_2026-11-27.md), and the Study 1 AUROCs of 0.499 and 0.542, the up-day share of 0.566 from E-22 and the calibration gaps from E-20 come from their filed records, not from this run. I had read every outcome here before, first in the Study 1 test read of 9 September 2026, so nothing here tests a hypothesis afresh, changes a registered result or authorises an experiment. Gate C FAIL, the tier 0 and tier 1 nulls, Gate E not assessable and the E-21 primary all stand as filed. I score Study 1 only, and Study 2 is counted and not scored. I claim no significance and assume neither further approval nor notification.*

## What I found

The run did not give the clean null I expected. I copied E-23's four reading rules into the notebook word for word before the Colab run, and the fourth reads "I say they do for a member only where the interval for the all-five AUROC sits above 0.50." The run printed 3 of 5. The table gives each member's held-out AUROC for the five-input model, with the same model's value on pairs of replies that voted the same way beside it. That last column is the sensitivity check. It has no interval and no rule, and it cannot change the count.

| Member | Five-input AUROC | 95% interval | Ranks its wrong votes, by the fourth rule | Same model, pairs that voted the same way |
|---|---|---|---|---|
| Gemma | 0.586 | 0.524 to 0.634 | Yes | 0.575 |
| Granite | 0.518 | 0.457 to 0.579 | No | 0.499 |
| Llama | 0.586 | 0.532 to 0.641 | Yes | 0.559 |
| Phi | 0.450 | 0.392 to 0.512 | No | 0.461 |
| Nemo | 0.563 | 0.518 to 0.610 | Yes | 0.529 |

No input is informative alone for any member. Under the first rule the run printed 0 of 5 for each of the five inputs. By my count 23 of the 25 readings are `includes 0.50` and two are `against direction`. Those two are Gemma's first-token entropy at 0.404 (0.360 to 0.457) and Nemo's stated confidence at 0.415 (0.371 to 0.461). The 25 AUROCs run from 0.404 to 0.530.

The first and fourth rules give different pictures because they ask different things. Part A scores each input in the doubt direction I fixed before the run. A logistic regression in Part B can give an input either sign. So a model can rank wrong votes here while no input shows doubt in the direction I fixed, and for Gemma and Nemo the one input that stands out alone runs the other way. I set this out under the Part B tables.

The two contrasts are mixed. The run printed 1 of 5 for "confidence adds", Nemo at 0.068 (0.010 to 0.137). It printed 2 of 5 for "computed add", Gemma at 0.094 (0.032 to 0.144) and Llama at 0.065 (0.018 to 0.115). The five-member means are 0.018 (-0.001 to 0.037) and 0.016 (-0.005 to 0.036), and both intervals include zero.

Set beside the maths run, the market readings are weaker. The five-input AUROC is lower here for every member, 0.450 to 0.586 against 0.633 to 0.736 on maths, and the fourth rule counts 3 of 5 members against 5 of 5. Alone, 16 of the 25 maths readings were informative and none of the 25 is here. That is consistent with the stored signals saying less about a member's own wrong answer on real returns than on the maths questions. It does not show that they say nothing.

Stated confidence behaves differently under the market prompt. Its mean is 0.594 to 0.653 here against 0.986 to 1.000 on maths. Granite, Phi and Nemo now spread it, sitting at their most common value on 0.825, 0.780 and 0.459 of their kept rows against 0.994, 0.990 and 0.996 on maths. Gemma still hardly varies it, at 0.972. The wider spread did not make it informative in the doubt direction for any member.

I trust the inputs behind this. All nine input files matched their pinned hashes, and my join of replies to dates and labels reproduced all 15 member counts that the E-22 analysis had filed. All five members cleared the floor of 20 wrong and 20 right rows on Study 1. On Study 2 only 2 of 5 clear it, so I count those 53 dates and do not score them.

I extended E-23 to real returns on 27 November to compare prediction with error recognition and measure the contribution of each input.

## What this does and does not answer

I ask which inputs to the failure predictor are most useful and how much the model's reported confidence adds. On real returns no input is useful alone in the doubt direction for any member. Reported confidence "adds" for one member, Nemo, and Nemo is also the member whose stated confidence alone runs against the direction. Its doubt score of one minus the confidence reads 0.415, so Nemo's wrong votes more often carried the higher stated confidence. What it adds to Nemo's model is therefore not doubt in the sense I fixed.

The first suggestion was to separate difficulty in predicting from difficulty in recognising wrong predictions. E-23 gave the maths side, and this run gives the market side under the same target, inputs, models, floor and rules. The five-input AUROC is lower for every member, by 0.084 to 0.218 by my arithmetic, and three members clear the fourth rule against five. That is consistent with the same signals recognising a member's own wrong answer less well on the market task than on the maths task. I cannot claim more than "consistent with". The task, the prompt, the members' skill and the resampling unit still differ, and I list them in the section that sets the two runs side by side.

It is not the null I said I expected. The notebook says that a value above 0.50 would matter as much as a null and that I would report either under the same rules. By the fourth rule the signals of Gemma, Llama and Nemo rank their wrong votes on real returns, and I report that as the rule gives it. The three intervals start at 0.524, 0.532 and 0.518.

Four things from the same outputs belong beside those three readings. The ranking is weak. By my arithmetic an AUROC of 0.563 to 0.586 leaves 0.414 to 0.437 of wrong and right pairs in the wrong order, and I did not compute what abstaining on these scores would do to accuracy or coverage. It does not show as doubt in the direction I fixed, because none of the 25 single-input readings is informative. Part of it reflects which way the member voted. On pairs that voted the same way the three values are 0.575, 0.559 and 0.529, lower by 0.011, 0.027 and 0.034 by my arithmetic, and each stays above 0.50 as a point. For Nemo that takes more than half of the 0.063 by which its full-sample value sits above 0.50. And it is not a ranking I could have used on the day, because four of the five fold models fit partly on later dates than they score.

On a task with two outcomes, recognising a wrong vote and predicting the outcome are the same thing once the vote is known. If a member voted up and I know the vote is wrong, I know the market fell. A wrong maths answer leaves the right number unknown. So the market version of the target cannot separate the two difficulties as cleanly as the maths version does. It also means a within-direction AUROC above 0.50 says that the score orders up days against down days among replies that voted alike. I did not test that on dates outside these 458, and Study 2 is too small to do it.

One model's interval sits wholly below 0.50, and no rule names that case. Phi's four-signal model reads 0.442 (0.381 to 0.496). A model with nothing to learn should sit near 0.50. An interval wholly below it means either that a relation in the training dates ran the other way in the held-out dates, or that the interval is too narrow. The notebook says before the run that these intervals hold the held-out scores fixed and leave out the refitting. I read Phi's value as a measure of how far a cross-fitted AUROC can sit from 0.50 on these 458 dates under these intervals, and the same caution applies to the readings above 0.50. I did not test it further.

It does not touch Gate C, the tier 0 and tier 1 nulls, Gate E or the E-21 primary. The target here is each member's own wrong vote and not the council's wrong majority, so 0.563 to 0.586 is no more like for like with the tier 1 AUROC of 0.542 than the maths values were. A count of 3 of 5 here does not reopen that null.

It does not show that stated confidence is useless in general. Under this prompt the members state a lower and more varied confidence than on maths, and it still does not rank their wrong votes in the doubt direction. I tested one prompt on one instrument.

The token count cannot carry here what it carried on maths. Llama and Phi write the same number of tokens on every kept reply, and the other three use two values each. On maths it was informative for 5 of 5 members.

It is not a fresh test. I chose this analysis after the E-23 result, with every Study 1 outcome already read, and I expected a null.

## Receipts and run checks

| Original file unless marked as a reader copy | SHA-256 | Bytes |
|---|---|---|
| [`executed/colab_input_breakdown_market_20261127T185649Z.ipynb`](notebook_reply-signals-real-returns_2026-11-27.ipynb) | `abe2ba7f84a8b37c973907bb7293594576dd4295fdbff3240630c861648ce301` | 150,147 |
| Reader copy of the notebook | `0b7a3078f7efb26acf539fd947167f5d356eef6527ec7e4a84ac714bcea436b2` | 149,890 |
| [`executed/input_breakdown_market_single_inputs.png`](executed/input_breakdown_market_single_inputs.png) | `ab6176c576d61996d622f58c84a554d18bed6708557e716246470fbd011e654e` | 115,710 |

Both original files matched the downloads byte for byte. The filename stamp records when I filed the notebook, not when it ran, because Colab saved no run times in it. All 27 cells of the original executed copy have the same source text as the [source notebook](colab_input_breakdown_market.ipynb), which stays output-free. I compared cell sources and not file bytes, because Colab rewrites the JSON around them. The source is uncommitted, so I record its SHA-256 at the comparison, `ff8e221de3055f0eca02064af909af2a4e6361f3b6b0cc2c9aa7e92b7223fa69`, in place of a commit. It was the same after filing. The 12 code cells ran in order, with execution counts 1 to 12, one output on every cell and no error or stderr output. The runtime printed NumPy 2.4.6 and pandas 2.2.3. The figure is 1448 by 990 pixels.

The run printed `inputs matching their pinned hashes = 9` and `filed member counts reproduced = 15`. The four hand-check cells printed the values I had worked out beforehand. They printed `label and filter cases passed = 6`, the five single-input values of 1.000, 1.000, 0.750, 0.500 and 0.875, an interval of 0.875 to 0.875 on 29 identical dates, and a within-fold AUROC of 1.000 beside a pooled AUROC of 0.438 on the same invented scores. The `undefined` column printed 0 on every row, so every interval below rests on all 2,000 resamples.

Before filing I searched every output for reply text and found none. The outputs are 11 printed blocks of check lines and per-member tables and one figure. The printed text holds no brace, no double quote and no word outside the check lines, table headings and member names, and the saved file holds no widget state. The notebook drops the reply text straight after loading, so no table could print it.

I know of no departure from the design for real returns. The notebook's eight departures from E-23 are the eight specified in advance, and I list them in the section that sets the two runs side by side. The four rule paragraphs in this notebook are character for character those of the E-23 source.

## Which rows I scored

The notebook prints its members as `gemma3-4b`, `granite33-8b`, `llama32-3b`, `phi35-mini` and `mistral-nemo-12b`. I call them Gemma, Granite, Llama, Phi and Nemo. A member's kept rows are its replies with a readable vote, a stated confidence and finite values for the other four inputs. A kept row is wrong when its parsed vote differs from the label for its date.

| Member | Replies | Kept | Wrong | Right | Unreadable | No stated confidence | Signal missing | Dropped with a wrong vote |
|---|---|---|---|---|---|---|---|---|
| Gemma | 458 | 458 | 216 | 242 | 0 | 0 | 0 | 0 |
| Granite | 458 | 458 | 240 | 218 | 0 | 0 | 0 | 0 |
| Llama | 458 | 458 | 241 | 217 | 0 | 0 | 0 | 0 |
| Phi | 458 | 455 | 229 | 226 | 3 | 0 | 0 | 0 |
| Nemo | 458 | 458 | 212 | 246 | 0 | 0 | 0 | 0 |

The run printed `members assessed = 5 of 5`. The filter removes three replies, all Phi's and all unreadable. No readable vote is dropped, so the filter cannot have removed harder rows as it did on maths. The smallest class is Nemo's 212 wrong rows. Granite, Llama and Phi are wrong more often than right, so a wrong vote is not the rarer class for them as a wrong answer was for every member on maths.

The second table splits the kept rows by the registered blocks of Study 1. No model here uses those blocks.

| Member | Training, right | Training, wrong | Calibration, right | Calibration, wrong | Test, right | Test, wrong |
|---|---|---|---|---|---|---|
| Gemma | 146 | 128 | 42 | 49 | 54 | 39 |
| Granite | 127 | 147 | 44 | 47 | 47 | 46 |
| Llama | 131 | 143 | 42 | 49 | 44 | 49 |
| Phi | 134 | 138 | 40 | 50 | 52 | 41 |
| Nemo | 148 | 126 | 45 | 46 | 53 | 40 |

The printed table is easy to misread. The name of its column level, `wrong`, sits at the left of the second header line, and the six count columns beside it run right then wrong inside each block. I checked that reading by my arithmetic. Each member's three right counts sum to its right total in the first table, and the test-block right counts of 54, 47, 44, 52 and 53 are among the 15 filed counts the load reproduced.

Study 2 has the same roster, prompt and stored signals on 53 later dates. I count it and do not score it.

| Member | Replies | Kept | Wrong | Right | Clears the floor of 20 |
|---|---|---|---|---|---|
| Gemma | 53 | 53 | 34 | 19 | No |
| Granite | 53 | 53 | 23 | 30 | Yes |
| Llama | 53 | 53 | 23 | 30 | Yes |
| Phi | 53 | 53 | 34 | 19 | No |
| Nemo | 53 | 53 | 34 | 19 | No |

The run printed `members clearing the floor on Study 2 = 2 of 5`. Gemma, Phi and Nemo each have 19 right votes, one below the floor. The notebook computes no AUROC on Study 2 and I report none. I rejected pooling those dates with Study 1 before the run, because I already knew how those three members had scored there.

## What stated confidence and the token count look like

| Member | Distinct values | Share at the most common value | Mean stated confidence | Accuracy | Spearman with mean log-probability |
|---|---|---|---|---|---|
| Gemma | 3 | 0.972 | 0.653 | 0.528 | -0.184 |
| Granite | 6 | 0.825 | 0.594 | 0.476 | 0.327 |
| Llama | 7 | 0.891 | 0.606 | 0.474 | -0.075 |
| Phi | 6 | 0.780 | 0.625 | 0.497 | 0.073 |
| Nemo | 7 | 0.459 | 0.617 | 0.537 | -0.218 |

The market prompt draws a lower and more varied stated confidence than the maths prompt did. The next table sets the two side by side, with the maths columns from the E-23 note.

| Member | Distinct values, maths | Distinct values, market | Share at the most common value, maths | Share at the most common value, market | Mean stated confidence, maths | Mean stated confidence, market |
|---|---|---|---|---|---|---|
| Gemma | 2 | 3 | 0.988 | 0.972 | 0.999 | 0.653 |
| Granite | 3 | 6 | 0.994 | 0.825 | 0.998 | 0.594 |
| Llama | 9 | 7 | 0.769 | 0.891 | 0.986 | 0.606 |
| Phi | 3 | 6 | 0.990 | 0.780 | 1.000 | 0.625 |
| Nemo | 2 | 7 | 0.996 | 0.459 | 1.000 | 0.617 |

On maths four members stated one value on 0.988 to 0.996 of their kept rows. Here only Gemma is close to that. Each printed share is a whole count over the kept rows, so three decimals fix the count. By my arithmetic the rows that sit off the most common value number 13 of 458 for Gemma, 80 of 458 for Granite, 50 of 458 for Llama, 100 of 455 for Phi and 248 of 458 for Nemo. The E-23 note gives the maths counts as 6 of 482, 3 of 486, 115 of 497, 5 of 488 and 2 of 494. Llama moves the other way from the rest, with less spread here than on maths.

Every member still states more confidence than its accuracy supports, though by far less than on maths. By my arithmetic the mean stated confidence exceeds the accuracy by 0.080 to 0.132 here. The [post hoc calibration](../appendix-only/results_stated-confidence-calibration_2026-11-03.md) (E-20) filed those gaps as 0.0802 to 0.1320 on the same rows. Its distinct-value counts, mean confidences and accuracies agree with this run's at the three decimals printed, which is a second check on the load. It also means the first table is not a first look.

The Spearman correlation between stated confidence and mean log-probability is -0.218 to 0.327, and it is negative for Gemma, Llama and Nemo. On maths it was positive for all five, at 0.067 to 0.237. For three members a higher stated confidence goes with a lower mean log-probability on these replies. I did not expect that and did not test why.

| Member | Distinct token counts | Share at the most common value | Fewest | Most |
|---|---|---|---|---|
| Gemma | 2 | 0.629 | 21 | 24 |
| Granite | 2 | 0.969 | 15 | 16 |
| Llama | 1 | 1.000 | 15 | 15 |
| Phi | 1 | 1.000 | 24 | 24 |
| Nemo | 2 | 0.895 | 16 | 17 |

The token count hardly varies, which the seventh departure was there to show. Llama writes 15 tokens on every kept reply and Phi writes 24, so their token counts tie on every pair. Gemma, Granite and Nemo use two values each. By my arithmetic 170, 14 and 48 of their 458 rows sit off the most common one. A reply here is one short JSON object, and its length leaves little to rank on.

## Is each input informative alone?

The AUROC of an input is the chance that a wrong vote carries a larger doubt score than a right one, with ties as half. I turned each input before the run so that larger means more doubt (one minus the confidence, the negated log-probabilities, and the entropy and the token count as stored). Each interval is a 95% percentile interval from 2,000 moving-block resamples of the 458 scheduled dates, in blocks of 10 sessions with seed 42. The last column is the reading the notebook printed under the first rule, which says "I call an input informative for a member only where that interval sits above 0.50. An interval wholly below 0.50 means the signal runs against the direction I fixed. I report it and do not count it."

| Member | Input | AUROC | 95% interval | Reading |
|---|---|---|---|---|
| Gemma | Stated confidence | 0.501 | 0.489 to 0.513 | includes 0.50 |
| Gemma | Mean log-probability | 0.477 | 0.426 to 0.532 | includes 0.50 |
| Gemma | Minimum log-probability | 0.478 | 0.433 to 0.522 | includes 0.50 |
| Gemma | First-token entropy | 0.404 | 0.360 to 0.457 | against direction |
| Gemma | Token count | 0.512 | 0.469 to 0.556 | includes 0.50 |
| Granite | Stated confidence | 0.464 | 0.432 to 0.500 | includes 0.50 |
| Granite | Mean log-probability | 0.469 | 0.419 to 0.532 | includes 0.50 |
| Granite | Minimum log-probability | 0.460 | 0.413 to 0.517 | includes 0.50 |
| Granite | First-token entropy | 0.530 | 0.479 to 0.592 | includes 0.50 |
| Granite | Token count | 0.499 | 0.485 to 0.515 | includes 0.50 |
| Llama | Stated confidence | 0.519 | 0.494 to 0.546 | includes 0.50 |
| Llama | Mean log-probability | 0.465 | 0.417 to 0.513 | includes 0.50 |
| Llama | Minimum log-probability | 0.516 | 0.464 to 0.561 | includes 0.50 |
| Llama | First-token entropy | 0.509 | 0.459 to 0.552 | includes 0.50 |
| Llama | Token count | 0.500 | 0.500 to 0.500 | includes 0.50 |
| Phi | Stated confidence | 0.503 | 0.469 to 0.534 | includes 0.50 |
| Phi | Mean log-probability | 0.510 | 0.460 to 0.573 | includes 0.50 |
| Phi | Minimum log-probability | 0.498 | 0.446 to 0.560 | includes 0.50 |
| Phi | First-token entropy | 0.494 | 0.439 to 0.537 | includes 0.50 |
| Phi | Token count | 0.500 | 0.500 to 0.500 | includes 0.50 |
| Nemo | Stated confidence | 0.415 | 0.371 to 0.461 | against direction |
| Nemo | Mean log-probability | 0.526 | 0.475 to 0.570 | includes 0.50 |
| Nemo | Minimum log-probability | 0.492 | 0.449 to 0.545 | includes 0.50 |
| Nemo | First-token entropy | 0.505 | 0.462 to 0.561 | includes 0.50 |
| Nemo | Token count | 0.479 | 0.454 to 0.506 | includes 0.50 |

The notebook printed the count under the rule for each input. It is 0 of 5 for stated confidence, for the mean log-probability, for the minimum log-probability, for first-token entropy and for the token count. By my count 23 of the 25 readings are `includes 0.50`, two are `against direction` and none is `informative`. Of the 25 points, 13 print below 0.50, 10 above it and two at 0.500.

Two inputs run against the direction I fixed. Gemma's first-token entropy reads 0.404 (0.360 to 0.457), so a wrong vote of Gemma's more often followed the lower entropy, a first token the model was more sure of. Nemo's stated confidence reads 0.415 (0.371 to 0.461), so a wrong vote of Nemo's more often came with the higher stated confidence. The rule reports both and counts neither. On maths Gemma's first-token entropy leaned the same way, at 0.431 with an interval from 0.336 to 0.531 that included 0.50.

The rule reads a constant input and a measured absence of signal the same way. Llama's and Phi's token counts print 0.500 with an interval from 0.500 to 0.500, because every pair ties in every resample. Gemma's stated confidence prints 0.501 (0.489 to 0.513), which is narrow because 0.972 of its rows share one value. Granite's token count prints 0.499 (0.485 to 0.515) for the same reason. None of these four is a precise measurement of no signal. The descriptive tables above show which case applies.

Granite's stated confidence sits one third decimal from a third `against direction` reading. Its AUROC is 0.464 and its interval prints as 0.432 to 0.500. I keep the notebook's reading of it as including 0.50.

## What do the inputs add together?

For each member I fitted three logistic regressions, on stated confidence only, on the four computed signals and on all five. A model that never saw a reply's date scores that reply. The folds are five runs of 92, 92, 92, 91 and 91 consecutive dates, and the 10 dates either side of a held-out fold leave its training set, so no training row shares a displayed return or an outcome with a row it scores. The AUROC compares two replies only when the same fold's model scored both. The pooled column is the single AUROC over all of a member's held-out scores, printed as a point with no interval and no rule. The run printed `fewest rows of the rarer class in any training set = 159`, which by my arithmetic is about 32 for each input of the five-input model.

| Member | Model | Within-fold AUROC | 95% interval | Pooled point |
|---|---|---|---|---|
| Gemma | Confidence only | 0.491 | 0.476 to 0.501 | 0.458 |
| Gemma | Four computed | 0.590 | 0.529 to 0.639 | 0.578 |
| Gemma | All five | 0.586 | 0.524 to 0.634 | 0.573 |
| Granite | Confidence only | 0.536 | 0.498 to 0.571 | 0.522 |
| Granite | Four computed | 0.510 | 0.442 to 0.590 | 0.504 |
| Granite | All five | 0.518 | 0.457 to 0.579 | 0.515 |
| Llama | Confidence only | 0.522 | 0.493 to 0.550 | 0.482 |
| Llama | Four computed | 0.574 | 0.517 to 0.631 | 0.550 |
| Llama | All five | 0.586 | 0.532 to 0.641 | 0.565 |
| Phi | Confidence only | 0.487 | 0.454 to 0.526 | 0.456 |
| Phi | Four computed | 0.442 | 0.381 to 0.496 | 0.416 |
| Phi | All five | 0.450 | 0.392 to 0.512 | 0.425 |
| Nemo | Confidence only | 0.586 | 0.535 to 0.634 | 0.567 |
| Nemo | Four computed | 0.495 | 0.443 to 0.542 | 0.491 |
| Nemo | All five | 0.563 | 0.518 to 0.610 | 0.555 |

The run printed `members with the all-five interval above 0.50 = 3 of 5`. By the fourth rule the signals of Gemma, Llama and Nemo rank their wrong votes, and those of Granite and Phi do not. The five-input AUROC is 0.586 for Gemma, 0.518 for Granite, 0.586 for Llama, 0.450 for Phi and 0.563 for Nemo.

The three counted members get there by different routes. For Gemma and Llama the computed signals carry the model. Their four-signal models read 0.590 (0.529 to 0.639) and 0.574 (0.517 to 0.631), and their confidence-only models read 0.491 and 0.522 with intervals that include 0.50. For Nemo it is stated confidence. Its confidence-only model reads 0.586 (0.535 to 0.634), its four-signal model reads 0.495, and its five-input model at 0.563 sits below the confidence-only one.

For Gemma and Nemo the model's value matches the single input that runs against the direction. Gemma's first-token entropy reads 0.404 alone and Nemo's stated confidence reads 0.415. By my arithmetic one minus those values is 0.596 and 0.585, beside 0.590 for Gemma's four-signal model and 0.586 for Nemo's confidence-only model. That is consistent with each model having learnt the opposite sign to the one I fixed. I printed no coefficients, so I cannot confirm the sign from the outputs. For Llama no single input excludes 0.50. The point furthest from 0.50 is its mean log-probability at 0.465 (0.417 to 0.513).

Phi's models sit below 0.50. Its four-signal model reads 0.442 with an interval from 0.381 to 0.496, wholly below 0.50, and its five-input model reads 0.450 with an interval from 0.392 to 0.512. The fourth rule counts only an interval above 0.50, so it reads Phi as not ranked and says nothing more. By my count six of the 15 model intervals sit above 0.50, one sits below and eight include it.

The pooled point is below the within-fold value on all 15 rows. The largest gap by my arithmetic is 0.040, on Llama's confidence-only model, and three of the five confidence-only models have a pooled value below 0.50. That is the effect E-23 found and the reason both notebooks read the within-fold value. For the three counted five-input models the pooled points are 0.573, 0.565 and 0.555.

The two named contrasts follow. "Confidence adds" is the five-input AUROC minus the four-signal AUROC, and "computed add" is the five-input AUROC minus the confidence-only AUROC. The second rule is the line below, and the third says "I take the same difference for all five inputs against stated confidence alone, and read it the same way."

> I read "confidence adds" for a member only where the interval for that difference sits above zero.

I took each difference on the same rows and resampled it as a pair. The mean row resamples dates jointly for all five members and has no rule attached.

| Member | Confidence adds (95% interval) | Computed add (95% interval) |
|---|---|---|
| Gemma | -0.005 (-0.013 to 0.002) | 0.094 (0.032 to 0.144) |
| Granite | 0.007 (-0.035 to 0.035) | -0.019 (-0.077 to 0.039) |
| Llama | 0.012 (-0.016 to 0.046) | 0.065 (0.018 to 0.115) |
| Phi | 0.008 (-0.010 to 0.041) | -0.037 (-0.098 to 0.017) |
| Nemo | 0.068 (0.010 to 0.137) | -0.023 (-0.053 to 0.012) |
| Mean of members | 0.018 (-0.001 to 0.037) | 0.016 (-0.005 to 0.036) |

The run printed 1 of 5 for "confidence adds" and 2 of 5 for "computed add". The one member is Nemo, and the two are Gemma and Llama. Both five-member means have intervals that include zero, and the lower end for "confidence adds" prints as -0.001.

The "confidence adds" reading for Nemo and the `against direction` reading for Nemo's stated confidence describe the same thing under two rules. The second rule asks whether the model improves when stated confidence joins it, whatever sign the model gives it. The first asks whether stated confidence points the way I fixed. For Nemo the answers are yes and no. I report both as the rules give them.

The "computed add" point is negative for Granite, Phi and Nemo. For those three the five-input model scores below the confidence-only one, by 0.019, 0.037 and 0.023, and each interval includes zero.

## Replies that voted the same way

The [simple baselines note](../5.1-generated-returns/results_simple-baselines_2026-11-26.md) (E-22) gives 0.566 as the share of the 458 dates on which the S&P 500 rose, so a down vote is wrong more often than an up vote whatever the member knows. A signal that only moved with the direction voted could then rank wrong votes without measuring doubt. I named this route before the run. The first table shows how wide it is.

| Member | Up votes | Down votes | Up share | Wrong share of up votes | Wrong share of down votes |
|---|---|---|---|---|---|
| Gemma | 363 | 95 | 0.793 | 0.441 | 0.589 |
| Granite | 151 | 307 | 0.330 | 0.437 | 0.567 |
| Llama | 126 | 332 | 0.275 | 0.429 | 0.563 |
| Phi | 281 | 174 | 0.618 | 0.448 | 0.592 |
| Nemo | 353 | 105 | 0.771 | 0.433 | 0.562 |

A down vote is wrong more often than an up vote for every member, by 0.129 to 0.148 by my arithmetic. Gemma, Phi and Nemo vote up on most dates, and Granite and Llama vote down on most.

The check repeats the point estimates on pairs of replies that voted the same way, reusing the held-out scores without refitting. Inside one direction the vote cannot order a pair. The check has no intervals and no rule, and it cannot change the counts above.

| Score | Pairs compared | Gemma | Granite | Llama | Phi | Nemo |
|---|---|---|---|---|---|---|
| Stated confidence | All kept rows | 0.501 | 0.464 | 0.519 | 0.503 | 0.415 |
| Stated confidence | Same vote | 0.497 | 0.488 | 0.511 | 0.487 | 0.447 |
| Mean log-probability | All kept rows | 0.477 | 0.469 | 0.465 | 0.510 | 0.526 |
| Mean log-probability | Same vote | 0.468 | 0.512 | 0.498 | 0.537 | 0.493 |
| Minimum log-probability | All kept rows | 0.478 | 0.460 | 0.516 | 0.498 | 0.492 |
| Minimum log-probability | Same vote | 0.477 | 0.486 | 0.521 | 0.519 | 0.516 |
| First-token entropy | All kept rows | 0.404 | 0.530 | 0.509 | 0.494 | 0.505 |
| First-token entropy | Same vote | 0.426 | 0.548 | 0.489 | 0.478 | 0.536 |
| Token count | All kept rows | 0.512 | 0.499 | 0.500 | 0.500 | 0.479 |
| Token count | Same vote | 0.503 | 0.503 | 0.500 | 0.500 | 0.495 |
| Confidence only | All kept rows | 0.491 | 0.536 | 0.522 | 0.487 | 0.586 |
| Confidence only | Same vote | 0.488 | 0.510 | 0.514 | 0.497 | 0.559 |
| Four computed | All kept rows | 0.590 | 0.510 | 0.574 | 0.442 | 0.495 |
| Four computed | Same vote | 0.580 | 0.488 | 0.551 | 0.446 | 0.464 |
| All five | All kept rows | 0.586 | 0.518 | 0.586 | 0.450 | 0.563 |
| All five | Same vote | 0.575 | 0.499 | 0.559 | 0.461 | 0.529 |

The three counted readings each move towards 0.50 and stay above it. The five-input value goes from 0.586 to 0.575 for Gemma, from 0.586 to 0.559 for Llama and from 0.563 to 0.529 for Nemo. By the sentence I wrote before the run, a fall towards 0.50 means the full-sample value partly reflected which way the member voted. The fall is smallest for Gemma, at 0.011 of the 0.086 above 0.50, and largest for Nemo, at 0.034 of 0.063. The check has no intervals, so I cannot say whether any of the three would still clear the fourth rule on same-vote pairs.

The two inputs that run against the direction also move towards 0.50. Gemma's first-token entropy goes from 0.404 to 0.426 and Nemo's stated confidence from 0.415 to 0.447. Granite's five-input value goes from 0.518 to 0.499, and Phi's from 0.450 to 0.461.

## Beside the maths breakdown

This section sets the run beside E-23, input by input and model by model. Every maths value is quoted from the filed E-23 note.

Four things are now like for like. The target is each member's own wrong answer, with unreadable replies left out and counted. The inputs are the same five stored signals with the same doubt directions. The models are the same three logistic regressions through the same scaler, penalty and solver, scored within folds. The floor of 20 and the four reading rules are the same, and the rule paragraphs match character for character.

The rest still differs. The task is a next-day direction with two outcomes against a maths question with a numeric answer. The prompt asks for one JSON object under a 24-token cap against worked text of up to 256 tokens, or 512 on a retry. The members are right on 0.474 to 0.537 of their kept rows here against 0.553 to 0.793 on maths, so the classes are near balance here and were not there. The resampling unit is a date in time order against a template with no order. The eight departures the notebook names before the run are in the table.

| | E-23 | Here | Forced or chosen |
|---|---|---|---|
| 1 | Five folds of shuffled templates | Five folds of 92, 92, 92, 91 and 91 consecutive dates | Forced by time order |
| 2 | No gap between folds | The 10 dates either side of a held-out fold leave its training set | Forced by the ten-return window |
| 3 | Template bootstrap, seed 20261116 | Moving-block bootstrap over the 458 dates, blocks of 10, 2,000 draws, seed 42 | Forced by time order |
| 4 | Wrong when the answer differs at six decimals | Wrong when the parsed vote differs from the label | Forced by the data |
| 5 | A benchmark download, 2 pinned files and 20 filed counts | 9 pinned repository files, no download and 15 filed counts | Forced by the data source |
| 6 | First-attempt sensitivity | Within-direction sensitivity, points only | Chosen before the run |
| 7 | A descriptive table for stated confidence | The same, with one for the token count | Chosen before the run |
| 8 | One panel | Study 1 scored, Study 2 counted and not scored | Chosen before the run |

Input by input, the single-input AUROCs are below. The last column is the count under the first rule.

| Input | Run | Gemma | Granite | Llama | Phi | Nemo | Informative |
|---|---|---|---|---|---|---|---|
| Stated confidence | Maths | 0.519 | 0.513 | 0.577 | 0.519 | 0.497 | 2 of 5 |
| Stated confidence | Market | 0.501 | 0.464 | 0.519 | 0.503 | 0.415 | 0 of 5 |
| Mean log-probability | Maths | 0.634 | 0.694 | 0.640 | 0.610 | 0.674 | 5 of 5 |
| Mean log-probability | Market | 0.477 | 0.469 | 0.465 | 0.510 | 0.526 | 0 of 5 |
| Minimum log-probability | Maths | 0.608 | 0.690 | 0.657 | 0.593 | 0.563 | 4 of 5 |
| Minimum log-probability | Market | 0.478 | 0.460 | 0.516 | 0.498 | 0.492 | 0 of 5 |
| First-token entropy | Maths | 0.431 | 0.519 | 0.515 | 0.485 | 0.473 | 0 of 5 |
| First-token entropy | Market | 0.404 | 0.530 | 0.509 | 0.494 | 0.505 | 0 of 5 |
| Token count | Maths | 0.661 | 0.683 | 0.665 | 0.638 | 0.645 | 5 of 5 |
| Token count | Market | 0.512 | 0.499 | 0.500 | 0.500 | 0.479 | 0 of 5 |

The three inputs that carried the maths result carry nothing I can measure here. The mean log-probability reads 0.465 to 0.526 against 0.610 to 0.694, the minimum log-probability 0.460 to 0.516 against 0.563 to 0.690, and the token count 0.479 to 0.512 against 0.638 to 0.683. Stated confidence reads 0.415 to 0.519 against 0.497 to 0.577. First-token entropy was informative for 0 of 5 on both, at 0.404 to 0.530 here and 0.431 to 0.519 on maths. On maths 16 of the 25 readings were informative and none ran against the direction. Here none is informative and two run against it.

Model by model, the within-fold AUROCs are below. Only the five-input model has a rule, the fourth.

| Model | Run | Gemma | Granite | Llama | Phi | Nemo | Fourth rule |
|---|---|---|---|---|---|---|---|
| Confidence only | Maths | 0.519 | 0.514 | 0.572 | 0.519 | 0.503 | No rule |
| Confidence only | Market | 0.491 | 0.536 | 0.522 | 0.487 | 0.586 | No rule |
| Four computed | Maths | 0.656 | 0.736 | 0.687 | 0.640 | 0.684 | No rule |
| Four computed | Market | 0.590 | 0.510 | 0.574 | 0.442 | 0.495 | No rule |
| All five | Maths | 0.670 | 0.736 | 0.682 | 0.633 | 0.691 | 5 of 5 |
| All five | Market | 0.586 | 0.518 | 0.586 | 0.450 | 0.563 | 3 of 5 |

The five-input model is lower here for every member. By my arithmetic the gap is 0.084 for Gemma, 0.218 for Granite, 0.096 for Llama, 0.183 for Phi and 0.128 for Nemo. The highest market value, 0.586, is below the lowest maths value, 0.633. The four-signal model is lower for every member too. The confidence-only model is the exception. It is higher here for Granite, 0.536 against 0.514, and for Nemo, 0.586 against 0.503, and I have said above which way Nemo's stated confidence points.

I fixed no rule for comparing the two runs, and the intervals come from different resampling schemes. For Gemma, Llama and Nemo the market and maths intervals for the five-input model overlap (0.524 to 0.634 beside 0.591 to 0.741, 0.532 to 0.641 beside 0.592 to 0.759, and 0.518 to 0.610 beside 0.594 to 0.773). For Granite and Phi they do not. I read no test from either fact.

The two contrasts are below, with the five-member mean and the count under the second and third rules.

| Contrast | Run | Gemma | Granite | Llama | Phi | Nemo | Mean of members (95% interval) | Rule count |
|---|---|---|---|---|---|---|---|---|
| Confidence adds | Maths | 0.014 | -0.000 | -0.005 | -0.007 | 0.006 | 0.001 (-0.005 to 0.007) | 1 of 5 |
| Confidence adds | Market | -0.005 | 0.007 | 0.012 | 0.008 | 0.068 | 0.018 (-0.001 to 0.037) | 1 of 5 |
| Computed add | Maths | 0.151 | 0.222 | 0.110 | 0.114 | 0.188 | 0.157 (0.106 to 0.208) | 5 of 5 |
| Computed add | Market | 0.094 | -0.019 | 0.065 | -0.037 | -0.023 | 0.016 (-0.005 to 0.036) | 2 of 5 |

"Confidence adds" counts one member in each run, Gemma on maths and Nemo here. "Computed add" counts five members on maths and two here, and its five-member mean falls from 0.157 to 0.016 with an interval that now includes zero.

Set side by side, the two runs are consistent with the same stored signals saying more about a member's own wrong answer on the maths questions than on real returns. On maths the signals pointed the way I fixed and a model built on them ranked every member's wrong answers at 0.633 or above. On the market no signal points that way, and where a fitted model ranks wrong votes it does so at 0.586 or below. The E-23 note said its contrast with the Study 1 predictors was consistent with the market task, and not the signals, being what left those predictors at chance. This run puts both sides on the same target and does not overturn that reading. It does soften it, because on the same target the market side is not at chance for three members by the fourth rule. I say "consistent with" and no more. The two runs differ in task, prompt, skill, class balance and resampling unit at once, and neither was a fresh test.

## Figure

![AUROC of each input alone for a member's own wrong votes, with 95% block-bootstrap intervals, Study 1 real returns](executed/input_breakdown_market_single_inputs.png)

The figure plots the single-input AUROCs with their intervals, one group per input and one marker per member, with a dashed line at 0.50. Two bars sit wholly below the line, Nemo's in the stated-confidence group and Gemma's in the first-token entropy group. Granite's stated-confidence bar ends on the line. Llama's and Phi's token counts show as bare markers on the line, because their intervals have no width. Every other bar crosses the line, and no bar sits wholly above it.

## Limits

I had read every outcome here before, and I chose this analysis after the E-23 result, expecting a null. I fixed the four reading rules before the Colab run, but the outcomes were not fresh, so the results describe what the stored signals did on these 458 dates and cannot confirm a hypothesis. The stated-confidence rows are not a first look either, because E-20 had already set each member's stated confidence against its correctness.

The target is each member's own wrong vote. It is not the council's wrong majority, so it cannot change Gate C FAIL or the tier 0 and tier 1 nulls, and an AUROC here is not like for like with the tier 1 AUROC of 0.542.

The comparison with E-23 is closer than before but not exact. The folds, the gap and the bootstrap differ because dates have an order and templates do not. A market reply is one JSON object of 15 to 24 tokens, and a maths reply is worked text, so the mean log-probability and the token count summarise different kinds of text. The task, the prompt and the members' skill all change as well.

The vote is not an input, but it reaches the result through the inputs. The within-direction table measures that route with points only, and every counted reading falls towards 0.50 on it. It cannot change the counts under the four rules, and it cannot say whether a counted reading would survive with an interval.

Four of the five fold models fit partly on later dates than they score. The inputs are the member's own signals and the gap removes every shared return, so I see no route by which a later date passes an earlier outcome into a score. Part B still describes how well the signals rank, and it is not a forecast I could have made at the time.

The intervals are somewhat too narrow. They resample dates with the held-out scores fixed and leave out the variation from refitting the models. One set of folds and one fixed penalty stand behind Part B, and a different cut would move its numbers a little. Each Part B AUROC compares replies inside a fold only, so it rests on about a fifth of the pairs behind a Part A value.

The notebook printed 52 intervals, 25 for the single inputs, 15 for the models and 12 for the contrasts. By my count 12 exclude their reference value, nine above it and three below. They are not independent, and the five members voted on the same 458 dates, so 3 of 5 is not three independent results. I count members and claim significance for none.

The reading rules handle three cases awkwardly here. A constant input gets an interval of no width at 0.500 and reads the same as a measured absence of signal. A fitted model can rank wrong votes with the opposite sign to the doubt direction, so the fourth rule can count a member for whom the first rule counts nothing. And no rule names a model whose interval sits wholly below 0.50, as Phi's four-signal model does.

I score Study 1 only. Three members fall below the floor on Study 2's 53 dates, so nothing here was checked on a second panel. The models are plain. A logistic regression adds its inputs up and cannot use an interaction between them, so "adds nothing" means nothing a linear model could use. I tested one roster, one instrument and one prompt.
