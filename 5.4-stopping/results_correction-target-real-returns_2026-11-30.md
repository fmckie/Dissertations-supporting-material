# Querying target on real returns, results, 30 November 2026

*Filed 30 November 2026 under row E-25 in the [project tracker](../PROJECT-TRACKER.md). Post hoc and exploratory. I take every result below from the printed outputs of the [executed notebook](notebook_correction-target-real-returns_2026-11-30.ipynb) and none from the dry run on invented replies that came before it. Sums, differences and shares worked out from printed values are my own arithmetic, and I say "by my arithmetic" where I use them. The file hashes and filing checks in the receipts section are my own. The predictions I set beside the readings are quoted from the [notebook source](colab_querying_target_market.ipynb), which I wrote before any fit, and the E-24 values come from its filed [results note](../5.3-maths-control/results_reply-signals-real-returns_2026-11-27.md). I write "ensemble" for the five models, which the pre-registration and the stored file names call the council, and "ensemble forecast" for their five votes on one date. I had read every outcome here before, first in the Study 1 test read of 9 September 2026 and the Study 2 read of 17 October 2026, so nothing here tests a hypothesis afresh, changes a registered result or authorises an experiment. Gate C FAIL, the tier 0 and tier 1 nulls, Gate E not assessable and the E-21 primary all stand as filed. I fit Study 1 only, and Study 2 is counted and not fitted. I claim no significance and assume neither further approval nor notification.*

## What I found

The fourth question of 26 November concerns adaptive querying. Should I predict whether consulting another model will improve the chance of a correct answer rather than whether it will change the answer?

On real returns the change of target made no difference that I can measure. I took one decision, keeping Gemma's vote or consulting Granite, on the 455 complete Study 1 ensemble forecasts. I fitted the same model to it twice, once on whether Granite's vote differs (`change`, 217 rows) and once on whether it turns a wrong vote right (`improve`, 96 rows). I fixed three reading rules in the notebook before the Colab run, and none of the three came out for the improve target.

| Rule, fixed before the run | What I predicted before any fit | What the run printed | Reading |
|---|---|---|---|
| 1. Does a decision trained on improvement find the rescues? | The improve-trained AUROC "near 0.55 or below" | 0.555, interval 0.477 to 0.621 | No. The interval includes 0.50 |
| 2. Does the target matter for ranking? | A difference of "at most about +0.06, with an interval that includes zero" | +0.072, interval -0.022 to +0.178 | No. The interval includes zero |
| 3. Does the target matter for the policy? | No value for the difference. A score with no information "should lose about 12 answers against Fixed-1" | +0.015 in accuracy, interval -0.026 to +0.064 | No. The interval includes zero |

The improve target is ahead as a point on all three quantities. Its score ranks rescues at 0.555 against 0.483 for the change-trained score, and its policy answers 238 of the 455 correctly against 231. Each gap has an interval that includes zero, so I cannot say the improve target is better. I do not say the two are equal. The interval for the ranking difference reaches +0.178, and 455 ensemble forecasts with 96 rescues cannot rule out a gain of that size.

My predictions held with one miss. The improve-trained score landed where I expected, and the change-trained score read 0.483 where I expected it "near 0.50". The difference of +0.072 is 0.012 above the most I said I expected, by my arithmetic, though its interval includes zero as I predicted.

No policy in the run beat keeping Gemma's vote. Fixed-1 answered 241 of the 455 correctly at one query. The three consulting policies answered 238, 231 and 235 at about one and a half queries, and Fixed-2 and Fixed-5 answered 216 and 225.

## What this does and does not answer

The run confirms why the two targets sit so close on this task. A vote and a label are each up or down, so a changed answer is a rescue or a harm and never stays wrong. The run printed 217 changes on Study 1, made of 96 rescues and 121 harms, and `changes that are neither a rescue nor a harm = 0`. "Improves" is therefore "changes" together with "Gemma is wrong", and a decision trained on improvement has two things to learn.

The first is Gemma's wrong vote. E-24 measured that at 0.586 (0.524 to 0.634) on 458 rows, and the same model refitted here on the 455 rows ranks wrong votes at 0.585. The second is Granite's disagreement, which is the one new measurement in this run. The change-trained score ranks its own label at 0.434 on all pairs in a fold and at 0.500 on pairs where Gemma voted the same way. Both are points with no interval. I read them as no sign that Gemma's five signals know when Granite will differ.

My answer has two parts. The count supports the reason behind the proposed change. The Study 2 controller's stage 1 target is 1 on 76 of the 455 Study 1 ensemble forecasts, and those 76 are 30 rescues and 46 harms. A controller that predicted that target perfectly would buy the full ensemble on exactly the dates where Fixed-5 changes Gemma's answer. It would be right on Fixed-5's 225 against Gemma's 241, a loss of 16 answers by my arithmetic. On these dates change is the wrong thing to predict even when it is predicted perfectly.

The fit supplies the second part. The better target cannot be learnt from what Gemma reports before the second query, because those signals barely recognise a wrong vote and show no sign of recognising a coming disagreement. On real returns the limit is the one the paper already reports, recognising a wrong prediction, and the choice of target does not move it.

The run leaves three things unanswered. It does not refit or rescore the frozen Study 2 controller, whose decision was between Gemma's vote and the full ensemble. That move has 30 rescues on Study 1, too few for the proposed fit, so I fitted the Fixed-1 to Fixed-2 move after the count showed it had the most events. It does not test a richer model or another member's signals. It cannot pass or fail Gate E, because the benefit printed here is the A2 formula applied to policies A2 did not register.

## Receipts and run checks

| Original file unless marked as a reader copy | SHA-256 | Bytes |
|---|---|---|
| [`executed/colab_querying_target_market_20261130T165951Z.ipynb`](notebook_correction-target-real-returns_2026-11-30.ipynb) | `7f72553a1183671601ff65588961cd4d86273dec90efc64dfe809053895d369c` | 234,693 |
| Reader copy of the notebook | `3a358ad809c4a8315fb27183544d396623c24f8780c24c82e4ee8f6594bf828b` | 234,252 |
| [`executed/querying_target_market_accuracy_against_share.png`](executed/querying_target_market_accuracy_against_share.png) | `94ee2280b2f07417f09a6d8e09a08702be0168fcf2ea4b5b2ac2c5208adcda85` | 221,933 |

Both original files matched the downloads byte for byte. The filename stamp records when I filed the notebook, not when it ran, because Colab saved no run times in it. All 28 cells of the original executed copy have the same type, the same id and the same source text as the [source notebook](colab_querying_target_market.ipynb), which stays output-free. I compared cell sources and not file bytes, because Colab rewrites the JSON around them. The source is uncommitted, so I record its SHA-256 at the comparison, `9f9f71c01355c764836b25f5ce04a22fb3f71a1221ea5d6ec2bb4c3490b45f87`, in place of a commit. The 13 code cells ran in order, with execution counts 1 to 13, an output on every cell and no error or stderr output. The runtime printed NumPy 2.4.6 and pandas 2.2.3. The figure is 1363 by 1053 pixels.

The run printed the six specified checks. They are `inputs matching their pinned hashes = 10`, `stored fixed-policy actions matching my replay = 159`, `filed counts reproduced = 40`, `30 November counts reproduced = 72`, `changes that are neither a rescue nor a harm = 0` and `E-24 values reproduced = 2`. The last line means the notebook refitted E-24's Gemma model on its 458 rows and matched the filed 0.586 and 0.573 before it fitted anything new. The hand-check cells printed the values I had worked out beforehand, including 1.000 and 0.667 on the planted case and a benefit of 0.125 on the eight invented ensemble forecasts. The `undefined` column printed 0 on every row, so every interval below rests on all 2,000 resamples.

Before filing I searched every output for reply text and found none. I looked for each of the 61 distinct stored reply texts and each of 38 distinct reply lines of 12 or more characters, taken from the five Study 1 shards and the Study 2 input file. The printed text also holds none of the quoted field names of a stored reply and no opening brace followed by a quote. The notebook drops the reply text straight after loading, so no table could print it.

I know of five departures from the proposed comparison on real returns, and none changes a rule. The notebook has 13 code cells rather than the expected twelve or so. The wrong-trained reference is a refit of E-24's model on the 455 rows, so that all three scores share their rows, and not E-24's own held-out scores on its 458. The figure adds a dashed line for consulting on a random set. The notebook says E-24 learned from 216 wrong votes on its 458 rows, where the design note gave the 214 on the 455. Before the run I moved the notebook's prose, printed labels and figure text to the term "ensemble", as I decided on 30 November, which changed no computation.

## Part A, what a change is made of

Part A fits nothing. The run printed `30 November counts reproduced = 72`, so the six-panel table in the notebook source stands as written. The three panels below are the ones I use in this note. Each cell gives rescues, harms, stays right and stays wrong, in that order, and the floor is 20 rescues and 20 harms.

| Panel | Complete ensemble forecasts | Fixed-1 to Fixed-2 | Fixed-2 to Fixed-5 | Fixed-1 to Fixed-5 | Floor |
|---|---|---|---|---|---|
| Study 1, all blocks | 455 | 96, 121, 120, 118 | 75, 66, 150, 164 | 30, 46, 195, 184 | Met on all three |
| Study 2 | 53 | 21, 10, 9, 13 | 3, 13, 17, 20 | 8, 7, 12, 26 | Below on all three |
| Pooled | 508 | 117, 131, 129, 131 | 78, 79, 167, 184 | 38, 53, 207, 210 | Met on all three |

Three incomplete Study 1 ensemble forecasts are left out, and none on Study 2.

Consulting more members hurt more often than it helped on Study 1. Granite's vote rescued 96 of Gemma's answers and harmed 121, and the majority of five rescued 30 and harmed 46. Study 2 runs the other way for Granite, with 21 rescues against 10 harms, on 53 ensemble forecasts that sit below the floor.

The second stage of the adaptive ladder did nothing on any panel. Where Gemma and Granite agreed, the majority of five took their shared vote every time, with 0 rescues and 0 harms on 238 Study 1 ensemble forecasts and on 260 pooled. Every change the full ensemble makes to Gemma's answer falls among the 217 Study 1 ensemble forecasts where the first two members differ.

The gain open to a perfect decision is large, which is why the null is worth reporting. A member among the first one to five is right on 241, 337, 360, 362 and 368 of the 455. A perfect choice between Gemma and Granite would answer 337, which is Gemma's 241 plus the 96 rescues.

On Study 2 the frozen adaptive policy, as stored, stopped after Gemma on 38 dates, never after two members, and bought all five on 15. On those 15 it made 5 rescues and 6 harms. On the 38 dates where it stopped, the full ensemble would have made 3 rescues and 1 harm. I count these and fit nothing to them.

## Part B, the two targets as rankings

The 455 rows hold 96 rescues, 217 changes and 214 wrong votes by Gemma. The fewest rescues in any training set is 70, so the improve label is the thinner of the two. Each AUROC below is for `improve` unless the column says otherwise. It is taken over pairs in the same fold, with every score coming from a model fitted outside that fold.

| Score | AUROC for `improve` | 95% interval | Pooled point | AUROC for its own label |
|---|---|---|---|---|
| Improve-trained | 0.555 | 0.477 to 0.621 | 0.548 | 0.555 |
| Change-trained | 0.483 | 0.407 to 0.554 | 0.487 | 0.434 |
| Wrong-trained, a reference with no rule | 0.533 | 0.457 to 0.598 | 0.534 | 0.585 |

By the first rule the improve-trained score does not find the rescues. Its interval runs from 0.477 to 0.621 and includes 0.50. The point of 0.555 is where I predicted it, "near 0.55 or below".

By the second rule I cannot say the target matters for ranking. The improve-trained AUROC minus the change-trained AUROC is +0.072, with an interval of -0.022 to +0.178 from resampling the two scores as a pair. The interval is not wholly below zero either, so I do not report the change target as the better one. The Spearman correlation of the two fitted scores is 0.239 as a mean over the five folds. The two targets do produce different rankings, and neither ranks rescues measurably better than chance.

The reference score behaves as the identity says it should, a little below my arithmetic. I predicted that a score with E-24's skill at wrong votes and no knowledge of Granite "would rank rescues at about 0.558". The wrong-trained score has that skill, at 0.585 for its own label, and it ranks rescues at 0.533 (0.457 to 0.598). The improve-trained score is 0.022 above it as a point, by my arithmetic. No rule covers that gap and I draw no reading from it.

## The two targets as policies

Each consulting policy asks Granite on the ensemble forecasts scored above the median of their own fold, which comes to 0.497 of them, the printed mean queries less one. Rescues, harms and benefit are against Fixed-1, and the benefit is rescues minus harms over the 455.

| Policy | Right | Accuracy | Mean queries | Rescues | Harms | Benefit | 95% interval |
|---|---|---|---|---|---|---|---|
| Fixed-1 | 241 | 0.530 | 1.000 | 0 | 0 | 0.000 | 0.000 to 0.000 |
| Fixed-2 | 216 | 0.475 | 2.000 | 96 | 121 | -0.055 | -0.106 to 0.004 |
| Fixed-5 | 225 | 0.495 | 5.000 | 30 | 46 | -0.035 | -0.063 to 0.007 |
| Policy on the improve-trained score | 238 | 0.523 | 1.497 | 51 | 54 | -0.007 | -0.046 to 0.033 |
| Policy on the change-trained score | 231 | 0.508 | 1.497 | 44 | 54 | -0.022 | -0.061 to 0.016 |
| Policy on the wrong-trained score | 235 | 0.516 | 1.497 | 50 | 56 | -0.013 | -0.053 to 0.028 |

By the third rule the improve target does not give the better policy. Its accuracy minus the change-trained policy's is +0.015, with an interval of -0.026 to +0.064. That is 7 answers of the 455 by my arithmetic. The two policies decide 210 of the 455 differently, so the small gap is not because they consult on the same dates.

Every benefit below Fixed-1's own row is negative as a point, and all five of those intervals include zero. I said before the run that I would report the sign and recommend no policy, and I recommend none. The three consulting policies lost 3, 10 and 6 answers against Fixed-1 by my arithmetic. The run printed -12.5 as the expected loss from consulting on a random half, so each lost less than a random half would. No interval is attached to that comparison, and I do not claim that any score picks better than chance.

## Ensemble forecasts where Gemma voted the same way

I wrote into the notebook that `change` might be read off the direction Gemma voted. The first table shows how strong that route could have been.

| Gemma's vote | Ensemble forecasts | Changes | Rescues | Harms | Change share | Rescue share |
|---|---|---|---|---|---|---|
| Down | 95 | 4 | 2 | 2 | 0.042 | 0.021 |
| Up | 360 | 213 | 94 | 119 | 0.592 | 0.261 |

Granite almost never differs after a down vote. Of the 217 changes, 213 follow an up vote, and so do 94 of the 96 rescues, so Gemma's vote is the strongest sign of a change in the run. The vote is not an input, and the scores did not recover it from the five signals. The second table gives the point AUROCs on all pairs in a fold and on pairs where Gemma voted the same way.

| Score | `improve`, all pairs | `improve`, same vote | Own label, all pairs | Own label, same vote |
|---|---|---|---|---|
| Improve-trained | 0.555 | 0.655 | 0.555 | 0.655 |
| Change-trained | 0.483 | 0.536 | 0.434 | 0.500 |
| Wrong-trained | 0.533 | 0.629 | 0.585 | 0.574 |

The leak I feared would show as a value that falls towards 0.50 once the vote is held fixed. The values for `improve` rise instead, from 0.555 to 0.655 for the improve-trained score and from 0.533 to 0.629 for the reference. The all-pairs value averages over same-vote pairs and pairs that cross the two votes, so the crossing pairs must sit below 0.555 for the improve-trained score. By my count from the first table, most of those pairs set a rescue after an up vote against a down vote that is not a rescue, and the score has no input that tells the two votes apart. I did not measure how it orders them.

I build nothing on the 0.655. It is the most favourable number in the run, it has no interval, and I fixed in advance that this check cannot change a reading under the three rules. The wrong-trained score's value for its own label barely moves, from 0.585 to 0.574, as in E-24.

## Figure

![Accuracy against the share of ensemble forecasts on which the policy consults Granite, for the improve-trained, change-trained and wrong-trained scores, Study 1 real returns](executed/querying_target_market_accuracy_against_share.png)

Each line sweeps one score from consulting on none of the ensemble forecasts to consulting on all of them, and the stars mark the operating point at one half that the table reports. The dashed line joins Fixed-1 and Fixed-2 and is what consulting on a random set would give in expectation. The figure prints no values, so I read it by eye. The improve-trained line sits above the dashed line at each of the nine shares between the ends, and above Fixed-1 at three of them. I fixed the operating point before the run and the figure has no intervals, so a share picked from it would be a choice made after seeing the outcome. I draw no reading from those three points.

## Limits

I had read every outcome here before, and I chose the fitted decision after the 30 November count showed which move had the most events. The identity let me predict the readings before the fit. The note describes what two targets did on these 455 ensemble forecasts and tests nothing afresh.

The fitted decision is not the one the frozen controller made. The controller chose between Gemma's vote and the full ensemble, and I fitted the choice between Gemma's vote and Granite's. Consulting Granite every time loses 25 answers on these dates, so a policy here could at best limit a loss. A reading on this move says nothing direct about the move to the full ensemble.

The intervals are somewhat too narrow. They resample dates with the held-out scores and the fold medians fixed, and so leave out the variation from refitting the models. Four of the five fold models also fit partly on later dates than they score, as in E-24, so no policy here is one I could have run on the day.

The null is a null for these inputs and this model. One member's five signals, one decision, one roster and a logistic regression stand behind Part B. Gemma's vote is not an input, although the same-vote table shows it carries most of what there is to know about a change. I rejected it before the run to keep E-24's input set, and adding it now would be a choice made after seeing that table.

Study 2 is counted and not fitted, because every move there is below the floor of 20 on rescues or on harms. The task has two possible answers, which is what ties "improves" to "changes" here. On a task with many possible answers a changed answer can stay wrong, and the two targets could come apart in a way this run cannot show.
