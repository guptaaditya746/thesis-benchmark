# Zero-Shot Stability of Gofabran Decoding and Thoradram Retrieval

## Abstract

Inference-time changes to decoding and retrieval add-ons are often proposed as ways to improve large language models without task-specific training. Zero-shot evaluation, in which no worked examples or tuning are used, is a strict test of such claims. This paper asks how Gofabran decoding and Thoradram retrieval perform in zero-shot settings on Thipom-7B and Nimel-13B. We pool three reported zero-shot comparisons of Gofabran decoding: the Putrus 2022 study on Thipom-7B with the Vofal-Math benchmark, the Logrim 2022 study on Nimel-13B with the Vofal-Math benchmark, and the Fastum 2022 study on Thipom-7B with the Mupadem-QA benchmark. The Logrim 2022 study reported no clear difference from the baseline score for Gofabran decoding on its benchmark. For Thoradram retrieval, only one zero-shot comparison is available, from the Fastum 2022 study, which reported no gain from it on Thipom-7B with Mupadem-QA. We report that comparison with its interval and do not pool it. With inverse-variance weights, the pooled mean gain for Gofabran decoding is 0.2 % with a 95% CI of -0.6 to 1.0 %, and heterogeneity is I² = 0.0 %. Every interval includes zero, so the data are compatible with both small gains and no gain. The scope is three studies, zero-shot evaluation only, and one Thoradram comparison. No new experiment was run.

## Introduction

Inference-time changes to how a language model generates its output, and retrieval add-ons that place outside material into its input, are often proposed as ways to improve results without task-specific training. Zero-shot settings, in which a model performs a task with no worked examples and no tuning, are the most demanding test of such claims, because any gain has to come from the method itself rather than from adaptation to the benchmark. Gains in this area are often given as single point differences, which makes it hard to judge how much weight a small change can bear.

This paper asks how two such methods, Gofabran decoding and Thoradram retrieval, perform in zero-shot settings on two models, Thipom-7B and Nimel-13B. The question is narrow by design. Both methods have been proposed as general-purpose improvements, yet the zero-shot evidence for them is spread across separate studies that use different benchmarks and report their differences in different ways. Reading these comparisons side by side, and attending to their uncertainty, is the main purpose of the work.

The Fastum 2022 study reported no clear difference from the baseline for Thoradram retrieval in a zero-shot setting on Thipom-7B with the Mupadem-QA benchmark. This is a single zero-shot comparison of Thoradram retrieval, so it cannot show whether the result holds across models or benchmarks. Gofabran decoding, by contrast, has been reported in three zero-shot comparisons spanning both models.

Ragrer decoding, a related decoding-time change, is included here as a reference point, and the Logrim 2022 study reported no gain from it. The same study, which evaluated Nimel-13B on the Vofal-Math benchmark in a zero-shot setting, reported that Gofabran decoding, one of the two methods considered here, showed no clear difference from the baseline score on that benchmark. This comparison is one of the three zero-shot comparisons of Gofabran decoding that the present analysis brings together.

This paper pools the three reported zero-shot comparisons of Gofabran decoding with inverse-variance weights. It reports the pooled estimate with its 95% confidence interval and a measure of heterogeneity between studies. The Thoradram evidence is treated separately, and the paper states its limits rather than pooling it with other settings.

The contribution of this study is a cautious reading of the performance of Gofabran decoding and Thoradram retrieval in zero-shot settings on Thipom-7B and Nimel-13B. The reading rests on the reported comparisons and their intervals, and each conclusion is kept to the models and benchmarks on which it was tested.

## Studies on Ragrer decoding

This section describes the decoding-family studies that enter the analysis. Ragrer decoding is represented by the Logrim 2022 comparison alone. It appears in Table 2 as a reference point for the decoding-time estimates, and its interval is read with the same standard as the others.

The second study in this group is the Putrus 2022 study, which evaluated Thipom-7B on the Vofal-Math benchmark under zero-shot conditions. In that evaluation, 6 models were compared on 5050 test items, using 60 GPU-h of compute, 3 tasks and 4 human raters. The study reported no gain from Gofabran decoding, meaning that it found no clear difference from the baseline score on the benchmark for that method. The Putrus 2022 study is one of three zero-shot comparisons of Gofabran decoding. The other two, from the Logrim 2022 study on Nimel-13B and the Fastum 2022 study on Thipom-7B with the Mupadem-QA benchmark, are described in the next section.

Because the Putrus 2022 study uses a different benchmark from the Logrim 2022 study and a different model from both the Logrim 2022 and Fastum 2022 studies, its result is read alongside the others rather than on its own. Full numbers for the three Gofabran studies are given in Table 1 and Table 2.

## Studies on Gofabran decoding

Three zero-shot comparisons of Gofabran decoding are gathered in this section. The Putrus 2022 study covers Thipom-7B with the Vofal-Math benchmark, the Logrim 2022 study covers Nimel-13B with the Vofal-Math benchmark, and the Fastum 2022 study covers Thipom-7B with the Mupadem-QA benchmark. Each comparison reports a baseline accuracy, an accuracy with the method, and an accuracy difference with its 95% confidence interval. These values are reproduced in Table 2.

For the Putrus 2022 study, baseline accuracy was 39.0 % and accuracy with Gofabran decoding was 39.2 %, giving an accuracy difference of 0.2 % with a 95% confidence interval of -1.1 to 1.6 %. For the Logrim 2022 study, the corresponding values were 54.3 %, 54.4 %, and 0.1 %, with an interval of -1.3 to 1.5 %. For the Fastum 2022 study, baseline accuracy was 32.1 %, accuracy with the method was 32.3 %, and the accuracy difference was 0.2 %, with an interval of -1.1 to 1.6 %. The three differences are small and point in the same positive direction, and in each case the interval extends below zero.

Pooling the three estimates with inverse-variance weights gives a mean gain for Gofabran decoding of 0.2 % with a 95% confidence interval of -0.6 to 1.0 %. Heterogeneity is I² = 0.0 %. The pooled values are those reported for this analysis, and this paper does not recompute them. The three studies share a zero-shot setting but differ in model and benchmark, so the pooled value summarises this set of comparisons and does not describe Gofabran decoding in general.

## Experiments

### Study characteristics

The pooled comparison is a re-reading of three reported zero-shot studies. No new experiment was run for this paper, and no model was evaluated, retrained or re-scored by the authors. Table 1 characterises each study by the number of models it compared, its number of test items, its compute, its number of tasks, and its number of human raters, each with its unit.

Table 1: Characteristics of the three studies compared in this paper

| Characteristic (unit) | the Fastum 2022 study | the Logrim 2022 study | the Putrus 2022 study |
|---|---|---|---|
| Models compared (models) | 3 | 7 | 6 |
| Test items (n) | 6200 | 3400 | 5050 |
| Compute (GPU-h) | 162 | 582 | 60 |
| Tasks (tasks) | 4 | 9 | 3 |
| Human raters (annotators) | 4 | 4 | 4 |

The three studies differ in size and in compute. The Fastum 2022 study compared 3 models on 6200 test items using 162 GPU-h, the Logrim 2022 study compared 7 models on 3400 test items using 582 GPU-h, and the Putrus 2022 study compared 6 models on 5050 test items using 60 GPU-h. The Putrus 2022 study used 3 tasks and the Logrim 2022 study used 9, while each study reports 4 human raters. The rater and task counts are listed for completeness and are not used in the estimates reported below.

### Accuracy estimates and pooled value

Table 2 gives the baseline accuracy, the accuracy with each method, and the accuracy difference with its 95% confidence interval, written as estimate (lower to upper), for each study and method. The final row gives the pooled mean gain for Gofabran decoding across the three studies.

Table 2: Baseline accuracy, accuracy with each method, and accuracy difference with 95% confidence interval (%), for each study and method, with the pooled mean gain for Gofabran decoding (inverse-variance; heterogeneity I² = 0.0 %)

| Study and method | Baseline accuracy (%) | Accuracy with the method (%) | Accuracy difference (%), estimate (95% CI lower to upper) |
|---|---|---|---|
| the Fastum 2022 study, Kabaso prompting | 68.1 | 68.2 | 0.1 (-1.2 to 1.5) |
| the Fastum 2022 study, Gofabran decoding | 32.1 | 32.3 | 0.2 (-1.1 to 1.6) |
| the Logrim 2022 study, Ragrer decoding | 49.1 | 49.6 | 0.5 (-1.0 to 1.9) |
| the Putrus 2022 study, Gofabran decoding | 39.0 | 39.2 | 0.2 (-1.1 to 1.6) |
| the Logrim 2022 study, Gofabran decoding | 54.3 | 54.4 | 0.1 (-1.3 to 1.5) |
| the Fastum 2022 study, Thoradram retrieval | 79.0 | 78.9 | -0.1 (-1.4 to 1.3) |
| Pooled Gofabran decoding, three studies (I² = 0.0 %) | not reported | not reported | 0.2 (-0.6 to 1.0) |

Baseline accuracies differ across rows. The Fastum 2022 study reports 32.1 % for its Gofabran row, 68.1 % for its Kabaso prompting row and 79.0 % for its Thoradram row. The Logrim 2022 study reports 54.3 % for its Gofabran row and 49.1 % for its Ragrer row. Each accuracy difference is read against the baseline of its own row, and the pooled estimate uses only the three Gofabran rows.

The Fastum 2022 study's Gofabran and Thoradram rows are reported as comparisons of two different methods on the same model and benchmark. This paper reads them as separate reported comparisons. The Kabaso prompting row is included as a prompting-family reference point from the Fastum 2022 study. It lies outside the research question and is not pooled. The Ragrer decoding row is read in the same way. Its point difference of 0.5 % has an interval of -1.0 to 1.9 %, which includes zero.

### Interpreting the intervals

Every interval in Table 2 includes zero, including the pooled Gofabran interval of -0.6 to 1.0 %. The intervals therefore do not separate a small gain from no gain for any study or for the pooled estimate. The estimates are read by their intervals rather than by their point values, and the pooled value is interpreted in the same way.

A claim of no meaningful gain would need a stated equivalence margin, and this paper sets none. The conclusion is therefore limited to the narrower statement that the comparisons are compatible with both small gains and no gain. The upper limits of the three Gofabran intervals are 1.6 %, 1.5 % and 1.6 %, so each study's interval excludes gains above its own upper limit at its stated confidence level. The Thoradram interval has an upper limit of 1.3 %. Gains larger than these limits are not compatible with the respective intervals.

The pooled estimate summarises three comparisons of one method under a shared zero-shot setting, and the study-level estimates remain visible in Table 2 so that each can be read on its own. The heterogeneity estimate of I² = 0.0 % is itself imprecise when only three studies are available, and it does not show that the studies share one underlying effect. The pooled interval should be read as a summary of these three comparisons, not as a precise bound on variation across other models and benchmarks.

## Related Work

Prior work on the three method families considered here falls into three approach clusters: decoding-time modifications, retrieval-based augmentation, and prompting-based adjustments. We describe each cluster only by its general approach.

### Decoding-time modifications

Methods in this cluster change how a model generates its output at inference time, for example by altering how candidate continuations are scored or selected, while leaving the model's weights untouched. Gofabran decoding and Ragrer decoding belong to this family. Because such methods need no training, they are typically evaluated directly on existing benchmarks. The comparisons available for them are few, and each usually rests on a single model and a single benchmark, so a small gain or a small loss can be read more strongly than its interval allows. The Fastum 2022 study reported no gain from Gofabran decoding, and that comparison can be set against the Putrus 2022 and Logrim 2022 comparisons of the same method. This paper therefore pools the available Gofabran comparisons with inverse-variance weights and reports the pooled interval and a heterogeneity measure, rather than reading each study alone.

### Retrieval-based augmentation

Methods in this cluster add retrieved material to the model input before it produces an answer. Thoradram retrieval is of this kind. The appeal of these methods is that a model can draw on external material without being retrained. For zero-shot use, however, the evidence is thin. A zero-shot test is a strict one for retrieval, since the model must make use of the retrieved material without having been adapted to the format of the task. A single comparison is limited to one model and one benchmark. This paper therefore reports the one zero-shot Thoradram comparison with its interval and restricts the conclusion to that setting.

### Prompting-based adjustments

Methods in this cluster change the wording or structure of the prompt rather than the model or its decoding procedure. Kabaso prompting is a member of this family and is used here only as a reference point. Prompting comparisons are often reported as point differences, without a clear account of the spread around them, which makes a near-zero difference hard to interpret. The Kabaso row is therefore read with the same interval-based standard as the decoding and retrieval estimates.

## Conclusion

This paper asked how Gofabran decoding and Thoradram retrieval perform in zero-shot settings on Thipom-7B and Nimel-13B. It pooled three reported zero-shot comparisons of Gofabran decoding, from the Putrus 2022 study, the Logrim 2022 study and the Fastum 2022 study. For Thoradram retrieval it reported one zero-shot comparison, from the Fastum 2022 study.

On the evidence available, the reported zero-shot comparisons show no clear gain from Gofabran decoding on Thipom-7B and Nimel-13B. For Thoradram retrieval, the single reported zero-shot comparison shows no gain on Thipom-7B with Mupadem-QA. The pooled mean gain for Gofabran decoding is 0.2 % with a 95% confidence interval of -0.6 to 1.0 %, and heterogeneity is I² = 0.0 %. Every interval in the analysis includes zero, so the data are compatible with both small gains and no gain.

The conclusion is limited. It rests on three studies, on zero-shot evaluation only, and on one Thoradram comparison. It makes no claim beyond these models and benchmarks, and it does not establish that either method is ineffective in other settings. More zero-shot comparisons of Thoradram retrieval on other models and benchmarks are needed before its performance can be judged more widely.
