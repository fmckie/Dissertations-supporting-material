# Querying target on the maths replies, results, 30 November 2026

*Filed 30 November 2026 under row E-26 in the [project tracker](../PROJECT-TRACKER.md), as the companion to the [E-25 results on real returns](results_correction-target-real-returns_2026-11-30.md). Post hoc and exploratory. I take every maths result below from the printed outputs of the [executed notebook](notebook_correction-target-maths_2026-11-30.ipynb) and none from the dry run on invented replies that came before it. Sums, differences and shares worked out from printed values are my own arithmetic, and I say "by my arithmetic" where I use them. The file hashes and filing checks in the receipts section are my own. The predictions I set beside the readings are quoted from the [notebook source](colab_querying_target.ipynb), which I wrote before I fitted anything to the two targets, and every value for real returns comes from the filed E-25 note. I write "ensemble" for the five models, which the pre-registration and the stored file names call the council. I read every reply here on 23 November 2026, in the E-21 analysis, and I chose to run this notebook and changed its design after the E-25 result was filed. Nothing here tests a hypothesis afresh, changes a registered result or authorises an experiment. Gate C FAIL, the tier 0 and tier 1 nulls, Gate E not assessable and the E-21 primary all stand as filed. I claim no significance and assume neither further approval nor notification.*

## What I found

The fourth question of 26 November concerns adaptive querying. Should I predict whether consulting another model will improve the chance of a correct answer rather than whether it will change the answer?

On maths the improve target did no better than the change target, and by the second rule it ranked rescues worse. I took the decision E-25 fitted, keeping Gemma's answer or consulting Granite, on Gemma's 482 maths replies with usable inputs. I fitted the same model to it twice, once on whether Granite's answer differs (`change`, 163 rows) and once on whether it turns a wrong answer right (`improve`, 61 rows). The three reading rules are E-25's, fixed in the notebook before the Colab run, with "ensemble forecast" changed to "question" and "vote" to "answer". None of the three came out for the improve target, and the second came out for the change target.

| Rule, fixed before the run | Real returns, as filed under E-25 | What I predicted for maths before any fit | What the maths run printed | Reading on maths |
|---|---|---|---|---|
| 1. Does a decision trained on improvement find the rescues? | 0.555, interval 0.477 to 0.621. No | A point "between 0.58 and 0.645", a lower end "within 0.03 of 0.50" and the reading "no by that small margin" | 0.557, interval 0.450 to 0.658 | No. The interval includes 0.50 |
| 2. Does the target matter for ranking? | +0.072, interval -0.022 to +0.178. No | "A difference within 0.04 of zero" and the reading "the interval includes zero" | -0.067, interval -0.121 to -0.016 | The change target ranks rescues better. The interval sits wholly below zero |
| 3. Does the target matter for the policy? | +0.015 in accuracy, interval -0.026 to +0.064. No | "A difference within 0.02 of zero and the reading no" | -0.010 in accuracy, interval -0.029 to +0.006 | No. The interval includes zero |

The improve target is behind as a point on all three quantities on maths, where it was ahead on all three on real returns. Its score ranks rescues at 0.557 against 0.624 for the change-trained score, and its policy answers 356 of the 482 correctly against 361. The two tasks agree on the first and third rules and differ on the second. On neither task can I say that training on improvement gave the better decision.

My predictions missed on the first two rules and held on the third. On the first rule the reading held and the numbers did not. The point of 0.557 is 0.023 below the bottom of the range I gave, and the lower end of 0.450 is 0.050 below 0.50, where I expected it within 0.03. On the second rule both parts missed. The difference of -0.067 is outside the 0.04 I allowed, and its interval excludes zero on the side that goes against the improve target, where I expected it to include zero. On the third rule the difference and the reading are both as I wrote them. The next section sets every prediction beside its printed value.

No policy on a fitted score answered more than consulting Granite every time. Fixed-1 answered 358 of the 482 at one query, Fixed-2 answered 368 at two and Fixed-5 answered 377 at five. The three consulting policies answered 356, 361 and 367 at about one and a half queries. The interval for the benefit against Fixed-1 includes zero for Fixed-2, for Fixed-5 and for all three consulting policies, so I report the signs and recommend no policy.

## Every prediction beside what the run printed

Each quoted phrase is from the notebook source. Thirteen of the nineteen lines held and six missed in whole or in part.

| What I wrote before the fit | What the run printed | Held |
|---|---|---|
| `improve`, `change` and `wrong` on "61, 163 to 165, 124 of 482" | 61, 163 and 124 | Yes |
| Changes that are neither a rescue nor a harm, "51 to 53" | 51 | Yes |
| Granite differs on "0.90 to 0.92" of Gemma's wrong answers and on "0.14" of its right ones | 112 of 124 and 51 of 358, which are 0.903 and 0.142 by my arithmetic | Yes |
| Granite is right "on 0.858 of the rows where Gemma is right and on 0.492 of those where it is wrong" | 0.858 of the 358 and 0.492 of the 124 | Yes |
| Consulting Granite every time, "10 answers gained" on Fixed-1 | 368 against 358 | Yes |
| Fixed-1, Fixed-2 and Fixed-5 "right on 358, 368 and 377 of the 482" | 358, 368 and 377 | Yes |
| Rule 1, the improve-trained point "between 0.58 and 0.645" | 0.557 | No, 0.023 below the range |
| Rule 1, "an interval about 0.10 either side" | 0.450 to 0.658, which is 0.107 below the point and 0.101 above it | Yes |
| Rule 1, the lower end "within 0.03 of 0.50" | 0.450 | No, 0.050 below |
| Rule 1, an expected reading of "no" | no | Yes |
| Rule 2, "a difference within 0.04 of zero" | -0.067 | No |
| Rule 2, the reading "the interval includes zero" | -0.121 to -0.016, read as "the change target ranks rescues better" | No |
| The change-trained score "above 0.50 for `improve` as a point" | 0.624 | Yes |
| The change-trained score "between 0.60 and 0.70 for its own label" | 0.689 | Yes |
| "A Spearman correlation of the two scores above 0.6" | 0.889 | Yes |
| Rule 3, "a difference within 0.02 of zero and the reading no" | -0.010, interval -0.029 to +0.006, no | Yes |
| The two policies decide "about a quarter of the rows differently or fewer" | 58 of 482, which is 0.120 | Yes |
| "Each policy on a score between 358 and 372" | 356, 361 and 367 | No for the improve-trained policy, 2 answers below. Yes for the other two |
| A score "with the filed skill at wrong answers and no knowledge of Granite" ranks rescues at "about 0.645" | The wrong-trained score ranks them at 0.603, interval 0.493 to 0.701 | No, 0.042 below |

The counts all held, so my arithmetic on the 27 November count was sound. The six misses all come from the fits and all run one way. Rescues were harder to rank than I expected, most of all for the model trained on them.

I also wrote that if the second and third rules included zero on both tasks, the reasons would differ, because "on maths the two targets nearly coincide". The third rule did include zero on both. The second did not on maths, so that sentence described a result that did not happen. Its premise held, at a Spearman correlation of 0.889 between the two fitted scores. The small part where the scores differ was still enough to move the ranking by -0.067.

## What this does and does not answer

The run confirms why the two targets can come apart on maths. A maths answer is an open number, so a changed answer can stay wrong. The run printed 163 changes on the 482 rows, made of 61 rescues, 51 harms and 51 that are neither, where E-25 printed 0 of the last kind. "Improves" is therefore "changes" together with "Gemma is wrong" and "Granite is right", which gives a decision trained on improvement three things to learn.

The first two nearly coincide on maths. By my arithmetic 112 of the 163 changes fall on Gemma's wrong answers, and Granite differs on 0.903 of those wrong answers against 0.142 of the right ones. A model trained on `change` is therefore mostly trained on "Gemma is wrong", with 163 events to learn from where the improve label has 61. The change-trained score ranks its own label at 0.689, close to the 0.670 at which the wrong-trained score ranks Gemma's wrong answers. On real returns the same score ranked its own label at 0.434. Gemma's signals do say something about when Granite will differ on maths, and the reason is that Granite differs mostly where Gemma is wrong.

The third thing, whether Granite is right, is what separates the two targets, and no score found it. Set against the 63 rows that stay wrong, the improve-trained, change-trained and wrong-trained scores rank the 61 rescues at 0.448, 0.518 and 0.444. These are points with no interval. I read them as no sign that Gemma's five signals know which of its wrong answers Granite will put right. The section on rescues against each kind of row gives the full table.

I can offer two reasons for the improve target's deficit and cannot separate them. Its label is thin, with 61 rescues against 163 changes and as few as 45 rescues in a training set. Its label also counts the 63 rows that stay wrong as failures, although Gemma's signals cannot tell them from rescues, while the change label counts 51 of those 63 as events. I fitted nothing that would tell the two reasons apart, such as the change label cut down to 61 events.

My answer on maths has two parts, as it had on real returns. The count supports the reason behind the proposed change. A change is mostly not an improvement here either, since 61 of the 163 changes are rescues, which is 0.374 by my arithmetic. The Study 2 controller's stage 1 change target, carried to these questions, fires on 152 of the 500, and those are 50 rescues, 29 harms and 73 that stay wrong. The improve target is also worth more in principle. By my arithmetic a decision that knew `change` perfectly would be right on Fixed-2's 368 of the 482, a gain of 10 on Fixed-1, and one that knew `improve` perfectly would be right on 419, a gain of 61.

The fit supplies the second part. With Gemma's five signals and a linear model, training on improvement captured none of that gain. It ranked rescues worse than training on change, and its policy answered 5 fewer questions, a gap whose interval includes zero. What the improve target needs beyond the change target is knowledge of when Granite is right, and nothing Gemma reports before the second query shows it.

The two tasks reach one conclusion by different routes. The table sets the values with no rule side by side.

| Value with no rule | Real returns, as filed under E-25 | Maths, this run |
|---|---|---|
| Rows fitted, with `improve`, `change` and `wrong` | 455, with 96, 217 and 214 | 482, with 61, 163 and 124 |
| Changes that are neither a rescue nor a harm | 0 | 51 |
| Change-trained score, AUROC for `improve` | 0.483, interval 0.407 to 0.554 | 0.624, interval 0.513 to 0.721 |
| Change-trained score, AUROC for its own label | 0.434 | 0.689 |
| Wrong-trained score, AUROC for its own label | 0.585 | 0.670 |
| Wrong-trained score, AUROC for `improve` | 0.533, interval 0.457 to 0.598 | 0.603, interval 0.493 to 0.701 |
| Spearman correlation of the two fitted scores | 0.239 | 0.889 |
| Rows the two policies decide differently | 210 of 455 | 58 of 482 |
| Fewest rescues in any training set | 70 | 45 |
| Fixed-1, Fixed-2 and Fixed-5, right answers | 241, 216 and 225 | 358, 368 and 377 |
| Policies on the improve-trained, change-trained and wrong-trained scores, right answers | 238, 231 and 235 | 356, 361 and 367 |
| Expected gain from consulting on a random half | -12.5 answers | +5.0 answers |

On real returns neither target could be learnt. Gemma's signals barely recognised a wrong vote and showed no sign of recognising a coming disagreement, and the two targets gave different rankings that were both near chance. On maths a wrong answer can be recognised, a change mostly marks one, and the two targets give nearly the same ranking. The improve target then adds one requirement that the signals do not meet and takes away most of the events. Maths is the setting proposed in the first question, one where the models answer well. Even there the target that is better in principle was not the better one in practice, with these inputs and this model.

The run leaves four things unanswered. It does not refit or rescore the sealed maths replay or the frozen Study 2 controller, and the move I fitted is not one that a registered maths policy makes. It does not test a richer model or an interaction between inputs. It cannot say how much of the improve target's deficit is the thin label. It cannot pass or fail Gate E, because the benefit printed here is the A2 formula applied to maths questions and to policies A2 did not register, and no table scores a wrong majority, so the E-21 primary stays not assessable.

## Receipts and run checks

| Original file unless marked as a reader copy | SHA-256 | Bytes |
|---|---|---|
| [`executed/colab_querying_target_20261130T180710Z.ipynb`](notebook_correction-target-maths_2026-11-30.ipynb) | `20afc90192216aae73e0973eaa400169212b079da2fe7bd245aef3f85e9507a3` | 252,374 |
| Reader copy of the notebook | `c169c7483268bace9f5839e7614d8a3e3e2f13f702130de1902fc7b0c8a7b2f3` | 252,017 |
| [`executed/querying_target_maths_accuracy_against_share.png`](executed/querying_target_maths_accuracy_against_share.png) | `ce12965ea3cb7cb07d226cf98359014dfbdc74c6243ebedffca801181640835c` | 219,336 |

Both original files matched the downloads byte for byte. The filename stamp records when I filed the notebook, not when it ran, because Colab saved no run times in it. All 30 cells of the original executed copy have the same type, the same id and the same source text as the [source notebook](colab_querying_target.ipynb), which stays output-free. I compared cell sources and not file bytes, because Colab rewrites the JSON around them. The source is uncommitted, so I record its SHA-256 at the comparison, `84bb064e3aa1eb822850ca2cbd3930a59effa2306edf91d34cf209fa1bec598b`, in place of a commit. The 14 code cells ran in order, with execution counts 1 to 14, an output on every cell and no error or stderr output. The runtime printed NumPy 2.4.6 and pandas 2.2.3. The figure is 1400 by 1053 pixels and shows the same lines as the smaller copy embedded in the executed notebook.

The run printed the five specified checks. They are `inputs matching their pinned hashes = 2`, `filed member counts reproduced = 25`, `filed policy counts reproduced = 10`, `27 November counts reproduced = 52` and `E-23 values reproduced = 2`. The last line means the notebook refitted E-23's Gemma model on its 482 rows and matched the filed 0.670 and 0.642 before it fitted either target. I had flagged that the last two checks are exact and could stop the run, and neither did. The hand-check cells printed the values I had worked out beforehand. Those include 6 of the 16 pairings as changes that are neither a rescue nor a harm, 1.000 and 0.667 on the planted case, and a benefit of 0.125 at 1.500 mean queries on the eight invented questions. The `undefined` column printed 0 on every row and the difference printed `undefined draws = 0`, so every AUROC interval below rests on all 2,000 resamples.

Before filing I searched every output for reply or question text, along with the widget state that Colab saved for the download progress bar, and found none. The stored replies and the benchmark file are not in the project folder, so I could not search for their text directly as I did for E-25. I checked the words instead. Every one of the 177 distinct words the cells printed is a word in the source notebook's own code cells, apart from "Mounted", which Colab prints when it mounts Drive. The printed text holds no `raw_text`, no `####` answer marker and no opening brace followed by a quote. The only other outputs are the progress bar for `test.jsonl` and the figure, whose text is its title, axis labels and legend. The notebook drops the reply text straight after loading and deletes the benchmark table once it has the answer key, so no table could print either. The benchmark's licence does not let me pass the questions on, and a reply can quote its question.

I know of no departure from the maths design that changes a rule. The notebook's opening section lists eight places where it departs from the E-25 notebook, each with its reason.

## Part A, what a change is made of

Part A fits nothing. The run printed `27 November counts reproduced = 52`, so the table of seven moves in the notebook source stands as written. The moves below are the ones I use in this note. Each cell gives rescues, harms, stays right, stays wrong and changed answers, in that order, and the floor is 20 rescues and 20 harms.

| Move | All 500 questions | Gemma's 482 rows with usable inputs | Floor |
|---|---|---|---|
| Fixed-1 to Fixed-2, Granite's answer | 65, 52, 309, 74, 177 | 61, 51, 307, 63, 163 | Met |
| Fixed-2 to Fixed-5 | 36, 28, 346, 90, 139 | 34, 25, 343, 80, 126 | Met |
| Fixed-1 to Fixed-5 | 50, 29, 332, 89, 141 | 48, 29, 329, 76, 137 | Met |
| Sealed replay, stage 1, keep Gemma or continue | 49, 20, 341, 90, 131 | 47, 20, 338, 77, 127 | Met, with harms at the floor |
| Sealed replay, stage 2, where Gemma and Granite agree (321 and 319 questions) | 1, 9, 300, 11, 10 | 1, 9, 298, 11, 10 | Below |

Consulting helped more often than it harmed on maths, the reverse of Study 1 on real returns. Granite's answer rescued 65 of Gemma's answers and harmed 52, where on returns it rescued 96 and harmed 121. The majority of five rescued 50 and harmed 29.

A change is still mostly not an improvement. Granite's answer differs from Gemma's on 177 of the 500 questions, and those are 65 rescues, 52 harms and 60 that stay wrong. On the 482 fitted rows the run printed `changes that are neither a rescue nor a harm = 51`.

The harms from a larger ensemble are nearly all declines, where no three members agree. That covers 27 of the 29 harms from Fixed-1 to Fixed-5, 26 of the 28 from Fixed-2 to Fixed-5 and 19 of the 20 at stage 1 of the replay. One of the 52 harms from consulting Granite is an unreadable reply.

The second stage of the sealed replay cannot carry a fit. Where Gemma and Granite agree, the full ensemble rescued 1 question and harmed 9 of 321.

The gain open to a perfect decision is large. A member among the first one to five is right on 361, 426, 439, 458 and 467 of the 500. A perfect choice between Gemma and Granite would answer 426, which is Gemma's 361 plus the 65 rescues. The notebook also counts a running plurality under two tie rules. Its 32 numbers are among the 52 reproduced, and I do not use them here.

## Part B, the two targets as rankings

The 482 rows hold 61 rescues, 163 changes and 124 wrong answers by Gemma. The fewest rescues in any training set is 45. Each AUROC below is for `improve` unless the column says otherwise. It is taken over pairs in the same fold of 20 templates, with every score coming from a model fitted outside that fold.

| Score | AUROC for `improve` | 95% interval | Pooled point for `improve` | AUROC for its own label |
|---|---|---|---|---|
| Improve-trained | 0.557 | 0.450 to 0.658 | 0.523 | 0.557 |
| Change-trained | 0.624 | 0.513 to 0.721 | 0.619 | 0.689 |
| Wrong-trained, a yardstick with no rule | 0.603 | 0.493 to 0.701 | 0.595 | 0.670 |

By the first rule the improve-trained score does not find the rescues. Its interval runs from 0.450 to 0.658 and includes 0.50. The point of 0.557 sits beside the 0.555 that E-25 printed on real returns. I read nothing into the match, because the two come from different tasks, rows and folds.

By the second rule the change target ranks rescues better. The improve-trained AUROC minus the change-trained AUROC is -0.067, with an interval of -0.121 to -0.016 from resampling the two scores as a pair. The interval sits wholly below zero, and the rule fixed in advance that I report such an interval as the change target ranking them better. The Spearman correlation of the two fitted scores is 0.889 as a mean over the five folds, against 0.239 on real returns. The two scores rank the rows nearly alike, and the change-trained one puts the rescues higher.

The model trained on the rescues ranked them lowest of the three as a point. It sits 0.046 below the wrong-trained yardstick and 0.067 below the change-trained score, by my arithmetic. No rule covers the gap to the yardstick. The first rule reads the improve-trained score only. The change-trained score's own interval for `improve`, 0.513 to 0.721, sits above 0.50. I fixed no rule that reads that interval, so I report it and draw no reading from it.

The yardstick fell short of my arithmetic. The wrong-trained score ranks Gemma's wrong answers at 0.670, as E-23 filed, and ranks rescues at 0.603, where I predicted "about 0.645". The table of rescues against each kind of row shows where the 0.042 went.

## The two targets as policies

Each consulting policy asks Granite on the questions scored above the median of their own fold, which comes to 0.496 of them, the printed mean queries less one. Rescues, harms and benefit are against Fixed-1, and the benefit is rescues minus harms over the 482.

| Policy | Right | Accuracy | Mean queries | Rescues | Harms | Benefit | 95% interval |
|---|---|---|---|---|---|---|---|
| Fixed-1 | 358 | 0.743 | 1.000 | 0 | 0 | 0.000 | 0.000 to 0.000 |
| Fixed-2 | 368 | 0.763 | 2.000 | 61 | 51 | 0.021 | -0.034 to 0.082 |
| Fixed-5 | 377 | 0.782 | 5.000 | 48 | 29 | 0.039 | -0.002 to 0.084 |
| Policy on the improve-trained score | 356 | 0.739 | 1.496 | 34 | 36 | -0.004 | -0.051 to 0.047 |
| Policy on the change-trained score | 361 | 0.749 | 1.496 | 37 | 34 | 0.006 | -0.042 to 0.056 |
| Policy on the wrong-trained score | 367 | 0.761 | 1.496 | 39 | 30 | 0.019 | -0.027 to 0.067 |

By the third rule the improve target does not give the better policy. Its accuracy minus the change-trained policy's is -0.010, with an interval of -0.029 to +0.006. That is 5 answers of the 482. The two policies decide 58 of the 482 differently, against 210 of 455 on real returns, so part of the reason the gap is small is that they consult on mostly the same questions.

The benefit is negative as a point for the improve-trained policy and positive for the other four rows below Fixed-1's own, and all five intervals include zero. I said before the run that I would report the sign and recommend no policy, and I recommend none. Against Fixed-1 the three consulting policies lost 2 answers, gained 3 and gained 9, by my arithmetic. The run printed +5.0 as the expected gain from consulting on a random half, so the first two gained less than a random half would and the third gained more. No interval is attached to that comparison, and I do not claim that any score picks better or worse than chance. The wrong-trained policy's 367 is one answer short of Fixed-2's 368 at about half a query less. No rule compares those two rows, and I draw no reading from them.

All three scores sent on more than half of the harms as well as more than half of the rescues. Consulting on every row gives 61 rescues and 51 harms, so a random half would catch about 30.5 and 25.5 in expectation, by my arithmetic. The three policies caught 34, 37 and 39 rescues and 36, 34 and 30 harms. On maths a harm is a changed answer too, so a score that finds the questions where the two models differ sends on harms with the rescues. These are counts with no interval.

## Rescues against each kind of row

This table has no partner in E-25. It takes the place of E-25's same-vote check, which has no meaning without an up or down vote. The run printed that Granite is right on 0.858 of the 358 rows where Gemma is right and on 0.492 of the 124 where it is wrong. Of the 124, 61 are rescues and 63 stay wrong, and Granite changes the answer on 51 of the 63. The table gives each score's AUROC for the 61 rescues against three sets of other rows.

| Score | Against every other row | Against rows where Gemma is right | Against rows that stay wrong |
|---|---|---|---|
| Improve-trained | 0.557 | 0.574 | 0.448 |
| Change-trained | 0.624 | 0.641 | 0.518 |
| Wrong-trained | 0.603 | 0.629 | 0.444 |

The middle column asks whether a score knows that Gemma is wrong. All three are above 0.50 as points, and the improve-trained score is the lowest at 0.574. The last column asks whether a score knows, among Gemma's wrong answers, which ones Granite will put right. The three values are 0.448, 0.518 and 0.444, and none shows that knowledge. I fixed before the run that this table prints points only and that no rule reads it.

The table accounts for my miss on the yardstick. By my arithmetic the "about 0.645" assumed that the wrong-trained score would rank rescues against Gemma's right answers at its filed 0.670, and against rows that stay wrong at 0.50. The run printed 0.629 and 0.444. Both are lower, and both point the same way. As points, the rescues are the wrong answers that the score doubts less. I had written that "the part that maths adds runs against doubt" and did not carry that into the number.

The model trained to pick out rescues ranks them below the rows that stay wrong more often than not, at 0.448. With 61 rescues, 63 rows that stay wrong and no interval, I cannot say that value is below 0.50. I can say it shows no sign of being above.

## Figure

![Accuracy against the share of questions on which the policy consults Granite, for the improve-trained, change-trained and wrong-trained scores, maths control](executed/querying_target_maths_accuracy_against_share.png)

Each line sweeps one score from consulting on none of the questions to consulting on all of them, and the stars mark the operating point at one half that the table reports. The dashed line joins Fixed-1 and Fixed-2 and is what consulting on a random set would give in expectation. The figure prints no values, so I read it by eye. The wrong-trained line sits above the dashed line at each of the nine shares between the ends. The improve-trained line sits below it at each of the nine. The change-trained line starts above it and is below it from one half on. One answer is about 0.002 on the vertical axis, by my arithmetic, so the whole axis from 0.735 to 0.770 spans about 17 answers. I fixed the operating point before the run and the figure has no intervals, so a share picked from it would be a choice made after seeing the outcome. I draw no reading from the shape of any line.

## Limits

I had read every reply here before. I chose to run this notebook, and changed its design, after the E-25 result was filed, and I chose the fitted decision to mirror E-25 with the 27 November count in view. The note describes what two targets did on these 482 rows and tests nothing afresh.

The second reading is the least secure of the three. The intervals resample templates with the held-out scores and the fold medians fixed, and so leave out the variation from refitting the models. That makes them somewhat too narrow. The interval for the second rule ends 0.016 below zero. A wider interval would leave the first and third readings as they are and could turn the second into "the interval includes zero". I report it as the rule reads, from one fold split and one seed, and make no significance claim.

The improve label is thin. It has 61 rescues for five inputs, and as few as 45 in a training set, against 163 changes. Part of its deficit may come from that count and not from the target. A correctness target is rarer than a change target by construction, so the thin label is part of the answer to the querying question on these rows, but the run cannot say how large a part.

The fitted decision is not one that a registered maths policy made. The sealed replay goes on to the full ensemble when Gemma and Granite differ, and I fitted the choice between Gemma's answer and Granite's so that it matches E-25. A reading on this move says nothing direct about the sealed replay or the frozen Study 2 controller.

The null is a null for these inputs and this model. One member's five signals, one decision, one roster and a logistic regression stand behind Part B. A logistic regression adds its inputs up and cannot use an interaction between them. Granite's own signals are not inputs, because they exist only after the query that the decision is about. The 18 questions where Gemma has no usable inputs are outside the policy table, and they hold 4 rescues and 1 harm by my arithmetic on the two Part A panels.

The table of rescues against each kind of row has no intervals. It rests on 61 rescues and 63 rows that stay wrong, and I use it to describe where the scores fall short and not to test anything.

Maths and markets differ in more than outcome noise. The task, the prompt, the models' skill and the number of possible answers all change, and so do the folds and the resampling, which follow templates here and dates in E-25. The joint table sets the same three rules side by side and does not make the two runs one experiment.
