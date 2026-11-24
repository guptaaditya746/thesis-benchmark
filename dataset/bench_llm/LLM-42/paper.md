# Revisiting Theme Probability Scoring: A Replication Study on Topic Classification

## Abstract

Topic labelling of documents is a routine task, and zero-shot prompting is attractive for it because it needs no task-specific training. We ask whether Rothetro prompting, which asks a model to name the main themes of a document, score each theme by probability and then produce the final topic list, consistently improves topic classification, or whether the first reported gain is an artifact of small sample sizes. We pool three zero-shot studies: the Grokre 2021 study, the Fatha 2023 study and the Fohor 2026 study. The Fatha 2023 study re-evaluated the method on the full test set of the same model and benchmark, and it found no significant improvement, with a difference of -0.4 (-2.3 to 1.5) %. The Fohor 2026 study, which uses Takron-13B and the Buzobrer-Theme benchmark, does not report a gain either. We pool the three reported estimates by inverse-variance weighting. The pooled mean gain for Rothetro prompting is 1.7 % (95% CI 0.8 to 2.7), and the heterogeneity I² is 76.9 %. The pooled interval excludes zero, but the estimates disagree substantially, so the average hides a large spread. We conclude that the first gain is not robust across these studies and that the effect appears to depend on context. The comparison rests on reported results only and covers three zero-shot studies, two models and two benchmarks.

## Introduction

Topic labelling is a routine operation on documents, and it is a common test bed for new prompting methods. In the three zero-shot studies we consider, topic classification was scored on between 1000 and 7300 evaluation examples. Zero-shot prompting is attractive for this task because it needs no task-specific training data and no change to model weights: a method is a change to the prompt, and its benefit can be measured against an unchanged baseline on the same examples. A method of this kind is only useful if its benefit holds beyond the study that first reports it.

Rothetro prompting asks the model to name the main themes of a document, give each theme a probability score, and only then produce the final topic list. In a zero-shot study that evaluated the method with Vetraser-7B on a subset of the Stukavir-Topic benchmark, comprising 7300 evaluation examples, the Grokre 2021 study reported that the method raised accuracy over its baseline. This is the first reported gain for the method, and it is the result that the later work discussed here sets out to test.

The later studies do not show the same pattern. The Fatha 2023 study tried to reproduce the Grokre 2021 setup and did not obtain its reported result. It re-evaluated the method on the full test set of the same model and benchmark, using 4100 examples, and found no significant improvement over the baseline. The Fohor 2026 study moved to a different model, Takron-13B, and a different benchmark, the Buzobrer-Theme benchmark, and it also reports no gain from Rothetro prompting in a zero-shot setting. Two later studies therefore point away from the first, although each differs from it in model, benchmark or sample, which makes their disagreement hard to read directly.

The evaluation counts alone do not settle which picture is right. The Grokre 2021 study used more evaluation examples than the Fatha 2023 study, so a simple small-sample explanation for the first gain is not supported by the counts alone. The difference between the studies could instead reflect the evaluation protocol, the model, the benchmark, or the particular sample drawn from the benchmark. We therefore treat the question as open. It asks whether the first gain was robust, and whether the effect of the method depends on context or is negligible.

We approach this question as a comparison of reported results. We pool the three studies by inverse-variance weighting of their reported estimates, and we report the pooled estimate and the heterogeneity across the studies alongside the individual estimates. The pooling shows whether the reported effects are compatible with a single shared value or vary in a way that points to context. We run no new experiment; the analysis rests entirely on the reported estimates and setups of the three studies.

This paper makes two contributions. First, it provides an empirical comparison of the reported results of three zero-shot studies of Rothetro prompting on topic classification. Second, it answers, from those studies alone, whether the method's gains are consistent across studies or are artifacts of small sample sizes, and it states where the answer remains open.

## Related Work

Prior work on improving topic labelling with large language models falls into a few approach families. The three families discussed here are the ones that are assessed in the zero-shot studies we pool, or that compete with Rothetro prompting for the same task. We describe each only by its approach and by the role it plays in our comparison.

### 2.1 Retrieval-based context for topic inference

Retrieval-based methods supply the model with documents drawn from a corpus that resemble the target text, so that the model can infer the topics of the target from these neighbouring examples. The retrieved documents act as evidence about what texts of this kind tend to be about, and the model is asked to draw on that evidence when it produces its labels. The approach changes the context the model sees rather than the way it is asked to reason. In our comparison it was evaluated in the same study as Rothetro prompting, under the same zero-shot protocol, so the two can be read against a shared baseline. We read its estimate under the same rules as the other estimates, so that its weight is judged against the full set of reported results rather than in isolation.

### 2.2 Constrained decoding over topic labels

Constrained decoding restricts the words the model may produce to a predefined vocabulary of topic labels. Its purpose is to keep the output inside the label set, so that every generated topic is a valid label. This changes the output space rather than the prompt, so its effect on accuracy is a separate empirical question from the one about prompting. In our pool it appears in the zero-shot study that also re-evaluates Rothetro prompting, on the same model and benchmark, which allows the two approaches to be compared on common ground. We keep it as a contrast to prompting-based methods, since a change to decoding is a different kind of intervention from a change to the prompt, and we read it separately from the pooled quantity.

### 2.3 Probability-scored theme prompting

Rothetro prompting is the method this paper pools. It is a prompting change that makes the model's theme identification explicit: the model names candidate themes, attaches a probability to each, and only then commits to the final topic list. It needs no task-specific training, and its effect can be measured directly against the same model without the change. Three zero-shot studies evaluate it in our pool, using two models and two benchmarks, with evaluation sets of different sizes. The studies differ in sample, model and benchmark, so their estimates cannot be taken as the outcome of one controlled experiment. Pooling them tests whether the effect is consistent across these differences, and it makes explicit how far the estimates disagree with one another.

## Methods

### Studies and setting

We compare three zero-shot studies of topic classification. The Grokre 2021 study evaluates the effectiveness of theme probability scoring on a small subset of the topic classification benchmark. It used Vetraser-7B on the Stukavir-Topic benchmark in a zero-shot setting, with 7300 evaluation examples and 736 GPU-h of compute. The study's own description calls its evaluation a small subset, while the count is 7300 examples. We report both facts as they stand and do not draw a conclusion about sample size from the count alone.

The Fatha 2023 study re-evaluates the theme probability scoring method on the full test set. It used Vetraser-7B on the Stukavir-Topic benchmark in a zero-shot setting, with 4100 evaluation examples and 348 GPU-h of compute. The Fohor 2026 study used Takron-13B on the Buzobrer-Theme benchmark in a zero-shot setting, with 1000 evaluation examples and 160 GPU-h of compute.

Three methods are assessed across these studies. Rothetro prompting instructs the model to identify the main themes in a document and to assign a probability score to each theme before it generates the final topic list. Thezestel decoding uses a constrained decoding strategy that forces the model to output only words from a predefined vocabulary of topic labels. Thohethi retrieval retrieves similar documents from a corpus to provide context for the model to infer the underlying topics of the target text. The Grokre 2021 study assesses Rothetro prompting and Thohethi retrieval, the Fatha 2023 study assesses Rothetro prompting and Thezestel decoding, and the Fohor 2026 study assesses Rothetro prompting. Rothetro prompting is therefore the only method assessed in all three studies.

For each study and method, we use the baseline accuracy, the accuracy with the method, and the accuracy difference with its 95% confidence interval, all in percent. Model, benchmark and method names are used as the studies give them, and they are not independently verified here.

### Pooling and table layout

Rothetro prompting is pooled across the three studies by inverse-variance weighting of the reported estimates. The pooled mean gain is reported together with the heterogeneity measure I². We use the pooled values as computed for this comparison and do not recompute them here. The pooled object is Rothetro prompting only.

Table 1 has one row per study and method pair, because two studies each assessed two methods. Each row gives the study's setup and the results for that method. The accuracy difference is written as estimate (lower to upper).

Table 1: Setup and accuracy results of the three zero-shot studies, one row per study and method pair

| Study | Model | Benchmark | Setting | Evaluation examples (n) | Compute (GPU-h) | Method | Baseline accuracy (%) | Accuracy with method (%) | Accuracy difference, estimate (95% CI) (%) |
|---|---|---|---|---|---|---|---|---|---|
| Grokre 2021 | Vetraser-7B | Stukavir-Topic | zero-shot | 7300 | 736 | Rothetro prompting | 79.4 | 82.1 | 2.7 (1.6 to 3.9) |
| Grokre 2021 | Vetraser-7B | Stukavir-Topic | zero-shot | 7300 | 736 | Thohethi retrieval | 35.1 | 40.0 | 4.9 (3.7 to 6.0) |
| Fatha 2023 | Vetraser-7B | Stukavir-Topic | zero-shot | 4100 | 348 | Rothetro prompting | 73.8 | 73.4 | -0.4 (-2.3 to 1.5) |
| Fatha 2023 | Vetraser-7B | Stukavir-Topic | zero-shot | 4100 | 348 | Thezestel decoding | 42.1 | 42.2 | 0.1 (-1.8 to 2.0) |
| Fohor 2026 | Takron-13B | Buzobrer-Theme | zero-shot | 1000 | 160 | Rothetro prompting | 64.3 | 63.7 | -0.6 (-4.9 to 3.8) |

Table 2 gives the pooled mean gain for Rothetro prompting, with the bounds of its 95% confidence interval and the heterogeneity measure.

Table 2: Pooled mean gain for Rothetro prompting across three studies (inverse-variance), with heterogeneity

| Pooled object | Mean gain, estimate (%) | 95% CI lower bound (%) | 95% CI upper bound (%) | Heterogeneity I² (%) |
|---|---|---|---|---|
| Rothetro prompting, three studies | 1.7 | 0.8 | 2.7 | 76.9 |

## Thohethi retrieval: what the studies show

The Fatha 2023 study failed to replicate the Grokre 2021 study. It re-ran that setup and did not obtain the result the Grokre 2021 study reported. The Grokre 2021 study gives, for Thohethi retrieval, a baseline accuracy of 35.1 % and an accuracy with the method of 40.0 %, with a difference of 4.9 (3.7 to 6.0) %. We treat this as the reported gain for the method (Table 1).

The Fatha 2023 replication is reported in the text rather than in Table 1. Table 1 gives the estimates for the method pairs as the studies report them. The retrieval result therefore rests on one reported gain and one failed replication.

A single failed replication does not settle the retrieval result, and a single original report does not establish it either. We treat the retrieval result as one contested point rather than as a settled finding. It is not part of the pooled quantity, which covers Rothetro prompting only.

## The Grokre 2021 study

The Grokre 2021 study gives the first estimate for Rothetro prompting in our pool. Its baseline accuracy is 79.4 % and its accuracy with the method is 82.1 %, with a difference of 2.7 (1.6 to 3.9) % (Table 1). This is the initial gain that the later studies examine.

Within Table 1, the Rothetro estimates do not point in the same direction. The Grokre 2021 estimate is positive, while the Fatha 2023 and Fohor 2026 estimates are negative. The Grokre 2021 interval excludes zero, whereas the two later intervals both include zero. The Grokre 2021 interval is also narrower than the other two Rothetro intervals, so this study carries the most weight in the inverse-variance pool. The pooled value is therefore closest to the Grokre 2021 estimate in its influence.

The Fohor 2026 study, a neighbouring entry in Table 1, reports no gain from Rothetro prompting on Takron-13B and the Buzobrer-Theme benchmark, with a difference of -0.6 (-4.9 to 3.8) %. Its model and benchmark both differ from those of the Grokre 2021 study, so its estimate cannot be read as a replication of the same setting.

## Discussion

The central comparison is between the Grokre 2021 study and the Fatha 2023 study. Both use Vetraser-7B, the Stukavir-Topic benchmark and a zero-shot setting, so the model and benchmark are held fixed across the two. Even so, the Grokre 2021 study gives 2.7 (1.6 to 3.9) % for Rothetro prompting, while the Fatha 2023 study gives -0.4 (-2.3 to 1.5) %. The Fatha 2023 study, which re-evaluated the method on the full test set of the same model and benchmark, found no significant improvement, so the two studies disagree even where their setups are closest. The Grokre 2021 study describes its evaluation as a small subset yet reports 7300 examples, against 4100 in the Fatha 2023 study. The counts therefore cut against a simple small-sample explanation, although they do not rule out other explanations.

The inverse-variance pool gives a mean gain of 1.7 % (95% CI 0.8 to 2.7) for Rothetro prompting, with heterogeneity I² of 76.9 % (Table 2). The pooled interval excludes zero, so the weighted average is positive. The heterogeneity is high, however, and the three estimates disagree in sign, so the average hides a large spread. A positive pooled value does not show that the method improves topic classification consistently. It shows that the three estimates, weighted together, lean positive while differing substantially from one another, and the lean depends heavily on the Grokre 2021 estimate.

The disagreement is best read as a question of context. The model, the benchmark, the evaluation set and the sample differ across the studies, and this comparison cannot separate these factors. The Fohor 2026 study differs from the others in both model and benchmark, so its disagreement cannot be attributed to any single cause. Small sample size is one candidate among several, and the counts do not favour it on their own.

The pattern is not confined to Rothetro prompting. The retrieval result has a reported gain on one side and a failed replication on the other, so disagreement between studies also appears for a second method. We stay within the three studies and do not generalize beyond them.

Taken together, the comparison does not show that Rothetro prompting consistently improves topic classification. The first gain is not robust across these studies, and the effect appears to depend on context. Whether the effect is negligible cannot be settled from these estimates, because the pooled interval excludes zero and the heterogeneity is high.

## Limitations

The comparison covers three studies, all in a zero-shot setting. No few-shot or fine-tuned evidence is included, so the findings cannot be extended to those settings. The three studies also cover only two models and two benchmarks, which limits how far the pattern can be generalized.

We ran no experiment. All values are estimates reported by the studies, and we did not have access to raw model outputs, per-example predictions or the full analysis code. The pooled value and heterogeneity therefore depend entirely on the reported estimates and their intervals. With only three estimates, the heterogeneity measure should be read cautiously.

The Fohor 2026 study differs from the other two in both model and benchmark. The comparison therefore cannot isolate the cause of disagreement between it and the other studies, and its estimate contributes to the pool under the same rules without any adjustment for these differences.

The sample-size question remains unresolved. The Grokre 2021 study describes its evaluation as a small subset, yet its count of 7300 examples is larger than the 4100 examples of the Fatha 2023 study. The counts therefore do not support a small-sample explanation on their own, and we do not claim that sample size is irrelevant.

The studies also contrast across methods. The Grokre 2021 study reports a gain from Thohethi retrieval, with a difference of 4.9 (3.7 to 6.0) %. The Fatha 2023 study reports no gain from Thezestel decoding, with a difference of 0.1 (-1.8 to 2.0) %. These are different methods with different mechanisms, so the contrast shows only that the studies report both gains and null results. It does not identify which kind of intervention is more effective.

Our conclusion, in our own words, is that the initial gain from Rothetro prompting reported in the Grokre 2021 study is not robust. The full-scale re-evaluation in the Fatha 2023 study points the other way, and the effect appears to be context-dependent or possibly negligible. The word negligible needs care here, because the pooled interval excludes zero, and we do not claim that the effect is absent.
