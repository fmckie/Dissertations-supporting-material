# Failure-predictor input breakdown, results, 27 November 2026

*Filed 27 November 2026 under row E-23 in the [project tracker](../PROJECT-TRACKER.md). Post hoc and exploratory. I take every number below from the printed outputs of the [executed notebook](notebook_reply-signals-maths_2026-11-27.ipynb) and none from the dry run on invented replies that came before it. Sums across members, gaps between two printed values and row counts worked out from printed shares are my own arithmetic on those printed values, and I say "by my arithmetic" where I use them. The Study 1 and E-21 values I quote for comparison come from their filed records, not from this run. I had read every reply in it before, in the E-21 analysis of 23 November 2026, so nothing here tests a hypothesis afresh, changes a registered result or authorises an experiment. The E-21 primary stays not assessable and the Study 1 nulls stand as filed. I claim no significance and assume neither further approval nor notification.*

## What I found

Each member's stored signals rank its own wrong answers better than chance on the maths questions. I fixed the rule in the notebook before the Colab run. I say a member's signals rank its wrong answers only where the interval for the held-out AUROC of the five-input model sits above 0.50. The run printed 5 of 5. The AUROC runs from 0.633 for Phi to 0.736 for Granite, and the lowest interval starts at 0.534.

The information sits in the computed signals, not in what the model says about itself. Alone, the mean log-probability is informative for 5 of 5 members, with AUROCs of 0.610 to 0.694. The token count is informative for 5 of 5, at 0.638 to 0.683, and the minimum log-probability for 4 of 5. First-token entropy is informative for 0 of 5. Stated confidence is informative for 2 of 5, Gemma at 0.519 and Llama at 0.577.

Stated confidence adds almost nothing once the computed signals are in the model. The rule reads "confidence adds" for a member only where the interval for the five-input AUROC minus the four-signal AUROC sits above zero, and the run printed 1 of 5. That member is Gemma, at 0.014 with an interval from 0.001 to 0.033. The five-member mean is 0.001, from -0.005 to 0.007. In the other direction the computed signals add to stated confidence for 5 of 5 members, by 0.110 to 0.222, with a mean of 0.157 from 0.106 to 0.208.

Four of the five members state almost the same confidence every time. Gemma, Granite, Phi and Nemo give their most common value on 0.988 to 0.996 of their kept rows, and Llama on 0.769. Mean stated confidence is 0.986 to 1.000, while accuracy on the same rows is 0.553 to 0.793. A score that hardly moves ties on nearly every pair, so its AUROC stays near 0.50 whatever the answers are.

I trust the inputs behind this. Both input files matched their pinned hashes, and my join of replies to the answer key reproduced all 20 member counts that the E-21 analysis had filed. All five members cleared the floor of 20 wrong and 20 right rows, so I report none as not assessable.

I address the third question of 26 November, about the inputs, and the first, about a task the models answer well.

## What this does and does not answer

I ask which inputs to the failure predictor are most useful and how much the model's reported confidence adds. On the maths replies the mean log-probability and the token count are the most useful alone, the minimum log-probability is close behind, and first-token entropy carries nothing I can measure. Reported confidence carries a little alone for two members and almost nothing on top of the computed signals for any.

The first suggestion was a setting where the models forecast well, to separate difficulty in predicting from difficulty in recognising wrong predictions. Here each member is right on 0.553 to 0.793 of its kept rows, and its signals rank its wrong answers with an AUROC of 0.633 to 0.736. On real returns the two failure predictors scored 0.499 and 0.542. That contrast is consistent with the market task, and not the signals, being what left the Study 1 predictors at chance. I cannot claim more than "consistent with". The target here is each member's own wrong answer, and the Study 1 target was the council's wrong majority on a market day, so an AUROC here and the tier 1 AUROC of 0.542 are not like for like. The task, the prompt and the members' skill all change between the two as well.

It does not make the E-21 primary assessable. That primary scores the vote split against the council's wrong majority, which happened 19 times against a floor of 20. Nothing here touches it, and the Study 1 nulls stand as filed.

It does not show that stated confidence is useless in general. It shows that these five members, under this prompt, state a value so close to constant that there is little to rank on. Gemma and Nemo each use 2 distinct values, Granite and Phi 3 and Llama 9. A prompt that drew a wider spread could behave differently, and I did not test one.

The one "confidence adds" reading deserves little weight. Gemma's interval clears zero by 0.001, and by my arithmetic on the printed share only 6 of its 482 kept rows sit off its most common confidence value. Llama is the one member whose stated confidence varies and is informative alone at 0.577, and for Llama the difference is -0.005, from -0.017 to 0.003. Where stated confidence holds the most information, the computed signals already cover what a linear model could use of it.

The token count needs care before it goes into the paper. It ranks wrong answers about as well as the log-probabilities do, but a long reply may mark a question with more steps and not a model in doubt. I did not test which. The first-attempt check rules out the retry cap as the whole reason, because the token count still scores 0.605 to 0.665 on replies that needed no retry.

The ranking is modest. By my arithmetic an AUROC of 0.633 to 0.736 still leaves 0.264 to 0.367 of wrong and right pairs in the wrong order. I did not compute what abstaining on these scores would do to accuracy or coverage, so this says nothing yet about the trade-off between accuracy, coverage and cost that I built the project around.

It is not a fresh test. I chose this analysis after the suggestions of 26 November, with the E-21 results in view, and I had read every reply before.

## Receipts and run checks

| Original file unless marked as a reader copy | SHA-256 | Bytes |
|---|---|---|
| [`executed/colab_input_breakdown_20261127T164326Z.ipynb`](notebook_reply-signals-maths_2026-11-27.ipynb) | `38e98944a6c45e679146e3bbccdeef645ac4a3b3828c8c65d2f60db06201147d` | 140,928 |
| Reader copy of the notebook | `e6cf6322cb96282c4d6249032ca2365b89f4772979e8f4887896893c2ec5eb90` | 140,792 |
| [`executed/input_breakdown_single_inputs.png`](../figures/figure_d5-maths-reply-signals_2026-11-27.png) | `6f803f098792a7ec9b66320aa9b546d430aaba7853ae055a79cf178059a5d5b1` | 107,151 |

Both original files matched the downloads byte for byte. The filename stamp records when I filed the notebook, not when it ran, because Colab saved no run times in it. All 25 cells of the original executed copy have the same source text as the [source notebook](colab_input_breakdown.ipynb), which stays output-free. I compared cell sources and not file bytes, because Colab rewrites the JSON around them. The source is uncommitted, so I record its SHA-256 at the comparison, `a4b1d72c9377a78bcec1633b3236a1fee65ca260dfd50d99af18f9fd3c7d6f7f`, in place of a commit. The 11 code cells ran in order, with execution counts 1 to 11, an output on every cell and no error or stderr output. The runtime printed NumPy 2.4.6 and pandas 2.2.3. The figure is 1415 by 990 pixels.

The run printed `inputs matching their pinned hashes = 2` and `filed member counts reproduced = 20`. The four hand-check cells printed the values I had worked out beforehand, including an interval of 0.875 to 0.875 on six identical templates and a within-fold AUROC of 1.000 beside a pooled AUROC of 0.438 on the same invented scores. The `undefined` column printed 0 on every row, so every interval below rests on all 2,000 resamples.

Before filing I searched every output for reply or question text, along with the widget state that Colab saved for the download progress bar, and found none. The outputs hold check lines, per-member tables, the progress bar and the figure. The benchmark's licence (CC BY-NC-ND 4.0) does not let me pass the questions on, and a reply can quote its question.

Part B scores each model within folds, which departs from the original scoring rule. I had specified one AUROC pooled over all of a member's held-out scores. The dry run on invented replies showed that the pooled value falls below 0.50 for an input with no signal, and I chose the within-fold score on 26 November 2026, before the Colab run. The notebook prints the pooled value as a point, with no interval and no rule.

## Which rows I scored

The notebook prints its members as `gemma3-4b`, `granite33-8b`, `llama32-3b`, `phi35-mini` and `mistral-nemo-12b`. I call them Gemma, Granite, Llama, Phi and Nemo. A member's kept rows are its replies with a readable answer, a stated confidence and finite values for the other four inputs. A kept row is wrong when its answer differs from the benchmark's at six decimals.

| Member | Replies | Kept | Wrong | Right | Unreadable | No stated confidence | Signal missing | Dropped with a wrong answer |
|---|---|---|---|---|---|---|---|---|
| Gemma | 500 | 482 | 124 | 358 | 13 | 5 | 0 | 2 |
| Granite | 500 | 486 | 116 | 370 | 4 | 10 | 0 | 6 |
| Llama | 500 | 497 | 222 | 275 | 3 | 0 | 0 | 0 |
| Phi | 500 | 488 | 101 | 387 | 0 | 12 | 0 | 10 |
| Nemo | 500 | 494 | 108 | 386 | 0 | 6 | 0 | 6 |

The run printed `members assessed = 5 of 5`. The smallest class is Phi's 101 wrong rows, so no member comes near the floor of 20.

The filter removes few rows, but the rows it removes are not typical. No signal is missing for any member and an unreadable reply has no label, so every dropped wrong answer belongs to a reply that gave an answer and no confidence. By my arithmetic the five members have 33 such replies, and 24 of them carry a wrong answer. For Phi it is 10 of 12 and for Nemo 6 of 6, against 101 wrong in 488 and 108 wrong in 494 on their kept rows. On these counts an answer with no stated confidence is itself a sign of a wrong answer, and the breakdown never scores it. I fixed the filter before the run and rejected filling in a missing confidence, so I report the counts and add no second analysis. I also cannot tell from these outputs whether those answers are wrong because the model was wrong or because a reply that broke the format left my parser reading the wrong number.

By my arithmetic another 20 replies were unreadable, 13 of them Gemma's. They have no label and take no part.

## What stated confidence looks like

| Member | Distinct values | Share at the most common value | Mean stated confidence | Accuracy | Spearman with mean log-probability |
|---|---|---|---|---|---|
| Gemma | 2 | 0.988 | 0.999 | 0.743 | 0.067 |
| Granite | 3 | 0.994 | 0.998 | 0.761 | 0.122 |
| Llama | 9 | 0.769 | 0.986 | 0.553 | 0.237 |
| Phi | 3 | 0.990 | 1.000 | 0.793 | 0.124 |
| Nemo | 2 | 0.996 | 1.000 | 0.781 | 0.087 |

Every member states far more confidence than its accuracy supports. Mean stated confidence is 0.986 or higher for all five, and accuracy on the same rows runs from 0.553 for Llama to 0.793 for Phi.

Four members hardly vary it. Each printed share is a whole count over the kept rows, so three decimals fix the count. By my arithmetic the rows that sit off the most common value number 6 of 482 for Gemma, 3 of 486 for Granite, 5 of 488 for Phi and 2 of 494 for Nemo. Llama is the exception, with 9 distinct values and 115 of 497 rows off its most common one.

The Spearman correlation between stated confidence and mean log-probability is 0.067 to 0.237. The two do not put the replies in the same order, though for four members that mostly reflects how little the stated value moves.

## Is each input informative alone?

The AUROC of an input is the chance that a wrong answer carries a larger doubt score than a right one, with ties as half. I turned each input before the run so that larger means more doubt (one minus the confidence, the negated log-probabilities, and the entropy and the token count as stored). Each interval is a 95% percentile interval from 2,000 resamples of whole templates with seed 20261116. The last column is the reading the notebook printed under the first rule. `informative` means the interval sits above 0.50.

| Member | Input | AUROC | 95% interval | Reading |
|---|---|---|---|---|
| Gemma | Stated confidence | 0.519 | 0.501 to 0.542 | informative |
| Gemma | Mean log-probability | 0.634 | 0.550 to 0.716 | informative |
| Gemma | Minimum log-probability | 0.608 | 0.539 to 0.677 | informative |
| Gemma | First-token entropy | 0.431 | 0.336 to 0.531 | includes 0.50 |
| Gemma | Token count | 0.661 | 0.581 to 0.742 | informative |
| Granite | Stated confidence | 0.513 | 0.500 to 0.535 | includes 0.50 |
| Granite | Mean log-probability | 0.694 | 0.615 to 0.767 | informative |
| Granite | Minimum log-probability | 0.690 | 0.628 to 0.753 | informative |
| Granite | First-token entropy | 0.519 | 0.432 to 0.604 | includes 0.50 |
| Granite | Token count | 0.683 | 0.598 to 0.765 | informative |
| Llama | Stated confidence | 0.577 | 0.519 to 0.636 | informative |
| Llama | Mean log-probability | 0.640 | 0.567 to 0.713 | informative |
| Llama | Minimum log-probability | 0.657 | 0.593 to 0.719 | informative |
| Llama | First-token entropy | 0.515 | 0.432 to 0.602 | includes 0.50 |
| Llama | Token count | 0.665 | 0.583 to 0.738 | informative |
| Phi | Stated confidence | 0.519 | 0.499 to 0.549 | includes 0.50 |
| Phi | Mean log-probability | 0.610 | 0.516 to 0.698 | informative |
| Phi | Minimum log-probability | 0.593 | 0.515 to 0.667 | informative |
| Phi | First-token entropy | 0.485 | 0.384 to 0.580 | includes 0.50 |
| Phi | Token count | 0.638 | 0.515 to 0.758 | informative |
| Nemo | Stated confidence | 0.497 | 0.493 to 0.500 | includes 0.50 |
| Nemo | Mean log-probability | 0.674 | 0.604 to 0.737 | informative |
| Nemo | Minimum log-probability | 0.563 | 0.486 to 0.636 | includes 0.50 |
| Nemo | First-token entropy | 0.473 | 0.382 to 0.572 | includes 0.50 |
| Nemo | Token count | 0.645 | 0.548 to 0.739 | informative |

The notebook printed the count under the rule for each input. The mean log-probability and the token count are informative for 5 of 5 members, the minimum log-probability for 4 of 5, stated confidence for 2 of 5 and first-token entropy for 0 of 5. Sixteen of the 25 readings are `informative` and nine are `includes 0.50`. No input runs against the direction I fixed for any member.

I rank none of the three useful inputs above another. The mean log-probability runs from 0.610 for Phi to 0.694 for Granite, the token count from 0.638 for Phi to 0.683 for Granite, and the minimum log-probability from 0.563 for Nemo to 0.690 for Granite. Within every member the three intervals overlap, and I fixed no rule for comparing one input with another. The one input of the three that the rule does not count is Nemo's minimum log-probability, whose interval starts at 0.486.

First-token entropy sits at 0.431 to 0.519, and all five intervals include 0.50. Gemma's value of 0.431 leans against the direction I fixed, with an interval from 0.336 to 0.531. I did not test why the first token carries so little here.

On stated confidence the rule draws its line between members that look alike. Gemma's interval is 0.501 to 0.542 and counts. Granite's is 0.500 to 0.535 and Phi's is 0.499 to 0.549, and neither counts. The three AUROCs are 0.519, 0.513 and 0.519. Granite's lower end prints as 0.500, and I keep the notebook's reading of it as including 0.50. Nemo's AUROC is 0.497 with an interval from 0.493 to 0.500, the narrowest in the table. These intervals are narrow because almost every pair ties, so the AUROC cannot move far from 0.50 in any resample. They are not precise measurements of a signal. I report 2 of 5 as the rule gives it. Of the two, only Llama's reading, 0.577 from 0.519 to 0.636, rests on more than a handful of rows.

## What do the inputs add together?

For each member I fitted three logistic regressions, on stated confidence only, on the four computed signals and on all five. A model that never saw a reply's template scores that reply, using five folds of 20 templates. The AUROC compares two replies only when the same fold's model scored both. The pooled column is the single AUROC over all of a member's held-out scores, printed as a point with no interval and no rule. The fewest wrong answers in any training set was 76, which by my arithmetic is about 15 for each input of the five-input model.

| Member | Model | Within-fold AUROC | 95% interval | Pooled point |
|---|---|---|---|---|
| Gemma | Confidence only | 0.519 | 0.501 to 0.547 | 0.452 |
| Gemma | Four computed | 0.656 | 0.576 to 0.730 | 0.633 |
| Gemma | All five | 0.670 | 0.591 to 0.741 | 0.642 |
| Granite | Confidence only | 0.514 | 0.500 to 0.538 | 0.431 |
| Granite | Four computed | 0.736 | 0.645 to 0.809 | 0.735 |
| Granite | All five | 0.736 | 0.644 to 0.809 | 0.734 |
| Llama | Confidence only | 0.572 | 0.505 to 0.631 | 0.462 |
| Llama | Four computed | 0.687 | 0.597 to 0.762 | 0.682 |
| Llama | All five | 0.682 | 0.592 to 0.759 | 0.676 |
| Phi | Confidence only | 0.519 | 0.499 to 0.553 | 0.440 |
| Phi | Four computed | 0.640 | 0.539 to 0.741 | 0.636 |
| Phi | All five | 0.633 | 0.534 to 0.737 | 0.629 |
| Nemo | Confidence only | 0.503 | 0.500 to 0.509 | 0.449 |
| Nemo | Four computed | 0.684 | 0.587 to 0.768 | 0.692 |
| Nemo | All five | 0.691 | 0.594 to 0.773 | 0.697 |

The run printed `members with the all-five interval above 0.50 = 5 of 5`. By the fourth rule each member's signals rank its wrong answers. The five-input AUROC is 0.670 for Gemma, 0.736 for Granite, 0.682 for Llama, 0.633 for Phi and 0.691 for Nemo.

The pooled point shows why I read the within-fold value. For the confidence-only model the pooled AUROC is 0.431 to 0.462, below 0.50 for every member, while the within-fold value is 0.503 to 0.572. That is the effect the dry run found on invented replies, and it appears on the real ones. For the two larger models the pooled and within-fold values differ by at most 0.028 by my arithmetic, on Gemma's five-input model, and for Nemo the pooled value is the higher of the two.

The two named contrasts follow. "Confidence adds" is the five-input AUROC minus the four-signal AUROC, and "computed add" is the five-input AUROC minus the confidence-only AUROC. I took each difference on the same rows and resampled it as a pair. The mean row resamples templates jointly for all five members and has no rule attached.

| Member | Confidence adds (95% interval) | Computed add (95% interval) |
|---|---|---|
| Gemma | 0.014 (0.001 to 0.033) | 0.151 (0.072 to 0.225) |
| Granite | -0.000 (-0.003 to 0.002) | 0.222 (0.133 to 0.296) |
| Llama | -0.005 (-0.017 to 0.003) | 0.110 (0.027 to 0.189) |
| Phi | -0.007 (-0.031 to 0.004) | 0.114 (0.016 to 0.215) |
| Nemo | 0.006 (-0.000 to 0.017) | 0.188 (0.091 to 0.270) |
| Mean of members | 0.001 (-0.005 to 0.007) | 0.157 (0.106 to 0.208) |

The run printed 1 of 5 for "confidence adds" and 5 of 5 for "computed add". The one member is Gemma, whose interval starts at 0.001. Nemo's lower end prints as -0.000, and the notebook did not count it. The point estimate is negative as printed for Granite, Llama and Phi. The five-member mean is 0.001, and its interval from -0.005 to 0.007 includes zero.

The "computed add" count says little beyond the fourth rule for four of the members. The confidence-only model of Gemma, Granite, Phi and Nemo sits at 0.503 to 0.519, so their difference is close to the five-input AUROC minus 0.50. Llama is the member for whom it compares two models that both carry something, 0.682 against 0.572, and the difference there is 0.110 with an interval from 0.027 to 0.189.

Combining the inputs gains little over the best one alone. By my arithmetic the five-input AUROC is above the member's best single-input AUROC by 0.042 for Granite, 0.017 for Llama and for Nemo and 0.009 for Gemma, and below it by 0.005 for Phi. The two are not on the same pairs, because Part B compares replies inside a fold only, so I read no difference from these gaps.

## First-attempt replies only

A retried reply ran under a 512-token cap where the first attempt had 256, so its token count can give the retry away. The check repeats the point estimates on replies that needed no retry, reusing the held-out scores without refitting. It has no intervals and no rule, and it cannot change the counts above.

| Row | Gemma | Granite | Llama | Phi | Nemo |
|---|---|---|---|---|---|
| First-attempt rows | 465 | 433 | 494 | 470 | 465 |
| Wrong among them | 118 | 89 | 219 | 90 | 96 |
| Stated confidence | 0.520 | 0.511 | 0.575 | 0.521 | 0.497 |
| Mean log-probability | 0.636 | 0.685 | 0.638 | 0.625 | 0.690 |
| Minimum log-probability | 0.611 | 0.669 | 0.652 | 0.586 | 0.570 |
| First-token entropy | 0.430 | 0.499 | 0.513 | 0.485 | 0.497 |
| Token count | 0.665 | 0.641 | 0.660 | 0.605 | 0.630 |
| Confidence only | 0.520 | 0.512 | 0.568 | 0.521 | 0.503 |
| Four computed | 0.656 | 0.704 | 0.683 | 0.611 | 0.682 |
| All five | 0.670 | 0.702 | 0.678 | 0.603 | 0.689 |

The token count holds up. Against its value on all kept rows it moves from 0.661 to 0.665 for Gemma, 0.683 to 0.641 for Granite, 0.665 to 0.660 for Llama, 0.638 to 0.605 for Phi and 0.645 to 0.630 for Nemo. By my arithmetic Granite loses 0.042 and Phi 0.033, so part of their full-sample value came from retried replies. Every member stays at 0.605 or above.

Granite has the most retried replies among its kept rows, 53 of 486 by my arithmetic. Its five-input AUROC moves from 0.736 to 0.702 and Phi's from 0.633 to 0.603. The other three move by 0.004 or less by my arithmetic. No first-attempt value for the five-input model falls below 0.603.

## Figure

![AUROC of each input alone for a member's own wrong answers, with 95% template intervals, maths control](../figures/figure_d5-maths-reply-signals_2026-11-27.png)

The figure plots the single-input AUROCs with their intervals, one group per input and one marker per member, with a dashed line at 0.50. The stated-confidence group shows four short bars sitting on the line and Llama's longer bar above it. The first-token entropy bars all cross the line. The other three groups sit above it, apart from Nemo's minimum log-probability bar, which starts at 0.486.

## Limits

I had read every reply here before, so these results are post hoc and exploratory. I fixed the four reading rules before the Colab run, but the replies were not fresh, so the results describe what the stored signals did on these 500 questions and cannot confirm a hypothesis.

The target is each member's own wrong answer on a maths question. It is not the council's wrong majority, so it cannot make the E-21 primary assessable. It is not the Study 1 target either, so an AUROC here is not like for like with the tier 1 AUROC of 0.542. Maths and markets differ in more than outcome noise.

I score only replies I could read that stated a confidence. By my arithmetic that drops 53 replies across the five members, 20 unreadable and 33 with no stated confidence, and 24 of the 33 carry a wrong answer. The dropped rows are harder than the kept ones, a risk identified before the run.

The reading rules treat a narrow interval on a near-constant score like a wide interval on a real signal. For Gemma, Granite, Phi and Nemo the stated confidence differs from its common value on 2 to 6 rows, and whether such a member counts as informative turns on the third decimal of the interval's lower end. I report the counts as the rules give them, and I would not build an argument on the gap between Gemma and Granite.

The intervals are somewhat too narrow. They resample templates with the held-out scores fixed and leave out the variation from refitting the models. One fold split and one fixed penalty stand behind Part B, and a different split would move its numbers a little. A retried reply carries the signals of its second attempt only, and the first-attempt check has no intervals.

The notebook printed 52 intervals by my count, 25 for the single inputs, 15 for the models and 12 for the contrasts. A few would exclude their reference value by chance, and Gemma's margin of 0.001 on "confidence adds" could be one of them. The five members answered the same 500 questions, so 5 of 5 is not five independent results. I count members and claim significance for none.

The models are plain. A logistic regression adds its inputs up and cannot use an interaction between them, so "adds nothing" means nothing a linear model could use. I tested one roster, one benchmark set and one prompt.
