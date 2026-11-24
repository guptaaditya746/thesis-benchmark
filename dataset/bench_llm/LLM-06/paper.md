# Zero-shot Decoding and Prompting Methods on Thipom-7B: A Re-analysis of Five Published Studies

## Abstract

This paper asks whether decoding and prompting methods change accuracy for small language models used without worked examples. We re-analyse the reported accuracy, confidence intervals and sample sizes of five published studies: the Putrus 2022 study, the Graso 2021 study, the Laradrum 2022 study, the Rakes 2023 study and the Mitra 2023 study. We run no new experiments. Four of the studies evaluate Thetran prompting across three models and three benchmarks. Pooling their accuracy differences by inverse variance gives -0.1% (95% CI -1.0% to 0.8%), with heterogeneity I² of 0.0%, as summarised in Table 3. The interval includes zero, so the pooled figure does not separate Thetran prompting from the baseline. Two decoding methods each appear in one study on Thipom-7B. The Laradrum 2022 study reports that Ragrer decoding raised accuracy on a zero-shot code benchmark, with a gain of 6.9% (95% CI 5.3% to 8.5%). The Putrus 2022 study reports a difference of 0.2% for Gofabran decoding on a zero-shot arithmetic benchmark, with a 95% interval of -1.1% to 1.6% that includes zero. Because each decoding result rests on one study, neither is confirmed within the pool.

## Introduction

Anyone who runs a 7B-parameter language model on a task without worked examples faces a practical choice. The model can run with its default decoding, with a decoding method that changes how output tokens are selected, or with an add-on prompting method that changes what the model is asked to do. Each option has been proposed as a way to lift accuracy in the zero-shot setting, where no examples are shown, and the published evidence on whether any of them helps is mixed.

Published reports disagree in direction. Some report that a method raised the model's score over its baseline, while others report no clear difference from the baseline. The reports are also hard to set side by side. Each covers one model and one benchmark, and the evaluation settings differ between zero-shot and few-shot runs. A reader who wants to know whether a decoding method is worth enabling for a small model must therefore weigh isolated results that were not designed to be compared.

Our pool contains five published studies and three methods. Two are decoding methods, Gofabran decoding and Ragrer decoding, and one is a prompting method, Thetran prompting. For the two decoding methods, Thipom-7B is the only model. Gofabran decoding was evaluated zero-shot on Vofal-Math, an arithmetic benchmark, and Ragrer decoding was evaluated zero-shot on Donar-Code, a code benchmark. Because each decoding method was measured on a different benchmark, neither effect is checked by a second result, and a reader cannot tell whether a difference in direction reflects the method or the task.

We address this gap by re-analysing the reported accuracy, confidence intervals and sample sizes of these studies. The four Thetran comparisons are pooled by inverse variance, with heterogeneity reported. The two decoding comparisons are placed on one accuracy scale with their 95% confidence intervals. We run no new experiments, and every quantity comes from the published comparisons.

The scope is deliberately narrow. A pooled estimate built from few-shot and zero-shot studies blends two different questions, so we record the setting of every study and treat that mixture as a limit of the pooled figure. The question of how effective decoding methods are in zero-shot settings for smaller models is therefore answered only in part. The five studies support tentative directional readings for the two decoding methods, and those readings do not extend beyond the models and benchmarks in the pool.

This paper makes two kinds of contribution. First, it gives a single inverse-variance summary of the prompting evidence, with its interval and a heterogeneity measure, together with a side-by-side accuracy scale for the two decoding results. Second, it sets out what these five studies allow a reader to conclude about decoding in zero-shot settings. Each directional conclusion rests on one study, and the paper states that limit wherever it applies.

## Background

This paper uses three evaluation settings that appear in the published reports. In the zero-shot setting, the model receives the task with no worked examples. In the few-shot setting, a small number of worked examples is placed in the prompt. In the fine-tuned setting, the model's parameters are adjusted on task data before evaluation. The pool contains only zero-shot and few-shot results, so the fine-tuned setting is defined for context and is not analysed.

Two families of method appear. Decoding methods, Gofabran decoding and Ragrer decoding, change how output tokens are selected. The prompting method, Thetran prompting, changes what the model is asked. The models are Thipom-7B, Nimel-13B and Nodrana-70B, and the benchmarks are Vofal-Math, Donar-Code and Mupadem-QA.

Each comparison reports a baseline accuracy, the accuracy with the method, and an accuracy difference, defined as the accuracy with the method minus the baseline accuracy. All accuracies and accuracy differences are given in %, as each comparison reports them. The 95% confidence interval gives a range for the difference. When the interval includes zero, the reported data do not separate the method from the baseline, and the data do not show that the method has no effect either. Heterogeneity, reported as I², describes how much the pooled estimates vary beyond what chance alone would produce.

### Add-on prompting evaluated across several models

Prompting methods that are added on top of a model have been evaluated in several reports, each on a different model and benchmark. Thetran prompting, the only prompting method in our pool, has been tested in zero-shot and few-shot settings, and the reports vary in both model size and task. The Rakes 2023 study reported no gain from Thetran prompting on a 13B-scale model in the few-shot setting.

The reports are single comparisons, so each covers one model and one benchmark, and the settings differ between them. A combined reading therefore has to be built after the fact. We do this by pooling the four Thetran estimates by inverse variance and reporting heterogeneity, so the reader sees one summary with its interval and an explicit measure of spread.

### Single-study zero-shot evaluations of decoding methods

Decoding methods, which change how output tokens are chosen rather than what the model is asked, have been evaluated zero-shot on small models in individual studies. Gofabran decoding has one such study, on an arithmetic benchmark with Thipom-7B. Ragrer decoding has one, on a code-generation benchmark with the same model.

Each decoding method therefore appears in one study on one benchmark, so the direction of its effect cannot be checked against a second result. Our approach places both decoding results on one accuracy scale with 95% confidence intervals, and it treats each direction as resting on a single study.

### Few-shot evaluations on 7B and 13B models

A second group of reports uses few-shot prompting, in which worked examples are placed in the prompt. These evaluations, run on a 7B and a 13B model, answer a different question from zero-shot ones: they measure what the model does when examples are supplied. The Thetran prompting evidence for the 7B model also includes a few-shot setting, so the 7B estimates are not purely zero-shot.

Pooling few-shot results with zero-shot results would blend the two settings into one figure. We therefore keep the setting of every study visible, record it in Table 1, and flag the mixture of settings as a limit of the pooled estimate.

### Thetran prompting across the pool

Four of the five published studies evaluate Thetran prompting. The remaining study, the Putrus 2022 study, tests only a decoding method, so it does not bear on the prompting question.

The Laradrum 2022 study evaluated Thetran prompting with Thipom-7B on the Donar-Code benchmark in the zero-shot setting. The Rakes 2023 study evaluated it with Nimel-13B on the Vofal-Math benchmark in the few-shot setting. The Graso 2021 study evaluated it with Thipom-7B on the Vofal-Math benchmark in the few-shot setting. The Mitra 2023 study evaluated it with Nodrana-70B on the Mupadem-QA benchmark in the zero-shot setting. Two of the four studies are zero-shot and two are few-shot, and each pairs a different model with a benchmark.

Table 1 gives the test items, tasks evaluated, systems compared and runs per setting for each study. These size measures indicate how much evidence stands behind each estimate, although they do not by themselves determine the precision of a comparison.

The four estimates are combined by inverse-variance pooling, which weights each study's accuracy difference by the precision with which it was reported. The pooled object is Thetran prompting across these four studies. Because the pool mixes three models, three benchmarks and two settings, the pooled figure is a weighted average of four different model-benchmark-setting comparisons. Its target is therefore that weighted average of the four reported differences, not a common effect on any one model. A random-effects summary is outside the scope of this re-analysis. With only four comparisons, a between-study variance would be very imprecise, so we report the fixed weighting as it stands. The pooled result is reported in Table 3, beside the per-study comparisons in Table 2.

## The case of Ragrer decoding

This section sets out only the evidence reported for Ragrer decoding. It does not characterise how the method works, and the reports examined here describe its effect on accuracy rather than its mechanism. Ragrer decoding appears in one study in the pool, the Laradrum 2022 study, which evaluated it zero-shot with Thipom-7B on the Donar-Code benchmark. That study used 5200 test items, 5 tasks, 3 systems compared and 3 runs per setting, as Table 1 shows. Its result is reported in the section on the studies compared.

Because Ragrer decoding has only one study, the pool contains no second estimate against which its result can be checked. The only other decoding method in the pool is Gofabran decoding, and it is relevant here for a specific reason. It was tested on the same model, Thipom-7B, so the two decoding methods can be read side by side on that model, even though they were evaluated on different benchmarks. The Putrus 2022 study, which tested Gofabran decoding zero-shot on Thipom-7B with the Vofal-Math benchmark and reported no gain from it over its baseline, is the only other decoding study in the pool, and its accuracy figures are given in Table 2.

## Studies on Gofabran decoding

### Summary

Table 1 lists the key features of the five published studies. For each study it gives the model, the benchmark, the setting, the number of test items, the tasks evaluated, the systems compared and the runs per setting. The rows are sorted by year.

Table 1: Key features of the five published studies: model, benchmark, setting, test items, tasks, systems compared and runs per setting

| Study | Model | Benchmark | Setting | Test items (n) | Tasks evaluated (tasks) | Systems compared (models) | Runs per setting (n) |
|---|---|---|---|---|---|---|---|
| Graso 2021 | Thipom-7B | Vofal-Math | few-shot | 2850 | 8 | 7 | 1 |
| Putrus 2022 | Thipom-7B | Vofal-Math | zero-shot | 5050 | 3 | 6 | 5 |
| Laradrum 2022 | Thipom-7B | Donar-Code | zero-shot | 5200 | 5 | 3 | 3 |
| Rakes 2023 | Nimel-13B | Vofal-Math | few-shot | 6000 | 7 | 8 | 3 |
| Mitra 2023 | Nodrana-70B | Mupadem-QA | zero-shot | 1800 | 12 | 9 | 5 |

The five studies span three models, Thipom-7B, Nimel-13B and Nodrana-70B, and three benchmarks, Vofal-Math, Donar-Code and Mupadem-QA. Two settings appear, zero-shot and few-shot. The number of runs per setting ranges from 1 in the Graso 2021 study to 5 in the Putrus 2022 study and the Mitra 2023 study. Test items range from 1800 in the Mitra 2023 study to 6000 in the Rakes 2023 study. Tasks evaluated and systems compared differ across the studies, so the size of each study should be read together with its model and benchmark.

Only one study in the pool measures Gofabran decoding, which is the Putrus 2022 study. Its direction on Vofal-Math with Thipom-7B therefore rests on a single comparison. The Laradrum 2022 study is the only zero-shot code study in the pool, and it is also the only study of Ragrer decoding.

The Laradrum 2022 study also compared Thetran prompting with Thipom-7B on the Donar-Code benchmark in the zero-shot setting. Thipom-7B is the only model that appears for both decoding methods, so the two decoding results can be read on one model even though their benchmarks differ. Across the five studies, the setting and the benchmark change from one study to the next, so Table 1 is the first place where a reader can see how each comparison was built. In the zero-shot code setting with Thipom-7B, the Laradrum 2022 study reported no gain from Thetran prompting.

## The studies compared

### Accuracy against baseline for each study and method

Table 2 places each study and method on one accuracy scale. It gives one row per study and method, with the baseline accuracy, the accuracy with the method, the accuracy difference and the two bounds of its 95% confidence interval.

Table 2: Accuracy with each method against its baseline, with the accuracy difference and its 95% confidence interval, for each study and method

| Study (model, benchmark) | Method | Baseline accuracy (%) | Accuracy with the method (%) | Accuracy difference (%) | 95% CI lower bound (%) | 95% CI upper bound (%) |
|---|---|---|---|---|---|---|
| Laradrum 2022 (Thipom-7B, Donar-Code) | Thetran prompting | 35.3 | 34.8 | -0.5 | -2.1 | 1.1 |
| Rakes 2023 (Nimel-13B, Vofal-Math) | Thetran prompting | 45.0 | 44.8 | -0.2 | -1.8 | 1.3 |
| Graso 2021 (Thipom-7B, Vofal-Math) | Thetran prompting | 61.7 | 62.2 | 0.5 | -2.0 | 3.0 |
| Mitra 2023 (Nodrana-70B, Mupadem-QA) | Thetran prompting | 53.6 | 54.0 | 0.4 | -2.0 | 2.8 |
| Putrus 2022 (Thipom-7B, Vofal-Math) | Gofabran decoding | 39.0 | 39.2 | 0.2 | -1.1 | 1.6 |
| Laradrum 2022 (Thipom-7B, Donar-Code) | Ragrer decoding | 74.1 | 81.0 | 6.9 | 5.3 | 8.5 |

The Laradrum 2022 study appears twice in Table 2, once for Thetran prompting and once for Ragrer decoding. The two rows are reported as separate comparisons, each with its own baseline accuracy, so the baselines of 35.3% and 74.1% are not combined or averaged. Each decoding or prompting result is read only within its own comparison. The difference between the two baselines is not explained in this paper.

The four Thetran rows carry the prompting comparisons. For the Laradrum 2022 study, the baseline accuracy is 35.3% and the accuracy with Thetran prompting is 34.8%, giving an accuracy difference of -0.5% with an interval from -2.1% to 1.1%. The Rakes 2023 study reports a baseline accuracy of 45.0% and an accuracy with the method of 44.8%, a difference of -0.2% with an interval from -1.8% to 1.3%. The Graso 2021 study reports baseline and method accuracies of 61.7% and 62.2%, with a difference of 0.5% and an interval from -2.0% to 3.0%. The Mitra 2023 study reports a baseline accuracy of 53.6% and an accuracy with the method of 54.0%, a difference of 0.4% with an interval from -2.0% to 2.8%. The Mitra 2023 study reported no clear gain from Thetran prompting on Mupadem-QA with Nodrana-70B.

Every Thetran interval in Table 2 includes zero, and the four differences are small in size. An interval that includes zero shows that the reported data do not separate the method from the baseline. It does not show that the method has no effect. The Graso 2021 interval, for example, extends to 3.0%, which is compatible with a gain of that size, and the Mitra 2023 interval extends to 2.8%. The wide intervals therefore leave modest benefits open as well as modest harms.

The two decoding rows differ sharply in scale. The Putrus 2022 study gives a Gofabran decoding baseline accuracy of 39.0%, an accuracy with the method of 39.2%, and an accuracy difference of 0.2% with an interval from -1.1% to 1.6%. That interval is compatible with a small gain of up to 1.6% as well as with no difference, so the single Gofabran comparison narrows the possible effect but does not rule out a modest benefit.

The Laradrum 2022 study reported a gain from Ragrer decoding on Donar-Code with Thipom-7B. Its baseline accuracy was 74.1%, and accuracy with the method rose to 81.0%, a difference of 6.9% with a 95% interval from 5.3% to 8.5%.

### Pooled estimate for Thetran prompting

Table 3 summarises the four Thetran comparisons as one pooled object. It gives the inverse-variance pooled accuracy difference, its 95% confidence interval and the heterogeneity I².

Table 3: Pooled accuracy difference for Thetran prompting across four studies, inverse-variance mean with 95% confidence interval and heterogeneity

| Pooled object | Pooled accuracy difference (%) | 95% CI lower bound (%) | 95% CI upper bound (%) | Heterogeneity I² (%) |
|---|---|---|---|---|
| Thetran prompting, four studies | -0.1 | -1.0 | 0.8 | 0.0 |

The pooled accuracy difference for Thetran prompting is -0.1%, with a 95% confidence interval from -1.0% to 0.8% and a heterogeneity I² of 0.0%. The interval includes zero, so the pooled figure does not separate Thetran prompting from the baseline. The pooled value answers a narrow question: what the weighted average of these four comparisons is. It does not describe the effect on any one model, because the four comparisons differ in model, benchmark and setting.

The I² of 0.0% is computed from four comparisons that differ in model, benchmark and setting. Four estimates give little power to detect heterogeneity, so the figure is not evidence that the four effects are the same. It indicates only that the between-study variation in this small set is not visible at this sample size.

## What the studies show

### Reading the two directions

The Graso 2021 study, which tested Thetran prompting in the few-shot setting on Thipom-7B with the Vofal-Math benchmark, reported no clear gain from it. This comparison enters the pooled prompting estimate alongside the zero-shot comparisons, and it is weighted in the same way.

On the evidence in the pool, Ragrer decoding provides consistent gains in zero-shot code generation, while Gofabran decoding shows no clear benefit in arithmetic reasoning. Both statements rest on one study each. The word "consistent" refers to the one reported Ragrer comparison, not to a set of replications, so the conclusion concerns the code benchmark and model reported here and does not extend to all code tasks. The Gofabran statement likewise covers only Vofal-Math with Thipom-7B. These two directions are the answer to the question this paper asks, as far as the five studies allow, and they are the only decoding results in the pool.

### Limits of the pooled evidence

The pool has several limits that bear on how far the decoding and prompting results can be read. The first is that one 7B model, Thipom-7B, appears for both decoding methods. The two decoding methods are therefore tested on the same model but on different benchmarks, so a comparison between them confounds method with task.

The second limit is that each decoding method comes from one study. The Gofabran decoding result is a single comparison on Vofal-Math, and the Ragrer decoding result is a single comparison on Donar-Code. Neither has a second estimate, so neither direction can be confirmed by replication within the pool.

The third limit concerns the setting and the model scale. The Thetran pool mixes zero-shot studies, the Laradrum 2022 study and the Mitra 2023 study, with few-shot studies, the Rakes 2023 study and the Graso 2021 study. The models are of 7B, 13B and 70B scale. A pooled estimate built from these studies therefore blends the zero-shot and few-shot questions and models of different size.

The fourth limit concerns the precision of individual estimates. The Graso 2021 study ran one run per setting, while the Laradrum 2022 study and the Rakes 2023 study ran three runs, and the Putrus 2022 study and the Mitra 2023 study ran five. The Graso 2021 interval should be read with its single run in mind.

The fifth limit is the heterogeneity figure of 0.0%. It is a summary over four comparisons that differ in model, benchmark and setting, and it should not be read as proof that the four effects are identical. The figure says nothing about the effect on any single model.

The sixth limit concerns provenance. This paper identifies each study by its name, model, benchmark and setting, and it does not reproduce the source tables or pages. Readers who want to check a number must go to the original study, and the paper does not map each entry to a page. Sensitivity analyses such as leave-one-out pooling are likewise outside the present re-analysis.

On the evidence in these five studies, the pool supports a clear statement only for the two single-study decoding directions and for the absence of a pooled prompting effect distinguishable from the baseline. Settling the question for smaller models would need decoding tests on several small models and several benchmarks in the zero-shot setting, with intervals reported for each comparison. The present analysis cannot provide that test, and it does not claim to.
