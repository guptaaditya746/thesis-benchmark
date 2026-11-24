# Retrieval Augmentation in Few-Shot Code Generation: An Empirical Comparison of Reported Results

## Abstract

Retrieval augmentation is one of several families of methods reported to change the accuracy of few-shot code generation. Whether it consistently improves performance on the Donar-Code benchmark in few-shot settings, and how it compares with other methods, cannot be settled from any single reported study. This paper compares reported results rather than running new experiments. It pools reported accuracy changes for six study-method pairs from two studies, the Brustekru 2022 study and the Nodabril 2023 study, both on Nimel-13B. Each change is measured against the baseline of its own method and is reported with a 95% confidence interval. In the Nodabril 2023 study, Thoradram retrieval reported a gain over baseline on Donar-Code in few-shot settings, with a change of 4.7 % (95% CI 3.3 to 6.2). The pooled Thoradram gain across both studies is 6.8 % (95% CI 5.8 to 7.8), with heterogeneity I² of 93.2 %. This pool mixes a zero-shot Mupadem-QA result with a few-shot Donar-Code result, so the few-shot answer rests on one study alone. The conclusions are limited to Nimel-13B and to the settings of the two studies.

## I Introduction

Does Thoradram retrieval consistently improve performance on the Donar-Code benchmark in few-shot settings, and how does it compare with other methods? We address this question using only results that earlier studies reported, and we run no new experiment.

Few-shot code generation depends heavily on what a language model receives at inference time. Several families of methods try to change that input or the way the model uses it. Decoding changes alter how output is produced from the model. Prompt design alters the instructions and demonstrations given to the model. Adapter fine-tuning adds small trainable components to a fixed model, and retrieval selects stored demonstrations for each query. Each family has been reported to change accuracy on code benchmarks, but the reported effects differ in size and direction from one setting to another.

The evidence for these methods is uneven. Studies differ in model, benchmark, and whether the setting is zero-shot, few-shot, or fine-tuned, so a gain observed in one setting cannot be assumed to hold in another. Most reports also measure a method against its own baseline. That design suits the testing of a single method, but it makes direct comparison across methods harder, because the baselines and the conditions differ.

The question is concrete for one model and one benchmark. Only one reported study tests Thoradram retrieval on Donar-Code in a few-shot setting. The other Thoradram result comes from a zero-shot study on a different benchmark, Mupadem-QA. Kabaso prompting, Gofabran decoding, and the Tedroso adapter are reported on Donar-Code in the same few-shot study, but each is measured against its own baseline, so the methods cannot be placed on one absolute scale.

We therefore pool reported accuracy changes for six study-method pairs. Each change is measured against the baseline of that method and is reported with a 95% confidence interval. Pooled values are taken as reported and are not recomputed. The analysis therefore inherits the design choices of the original studies, including the choices made in building their intervals and their baselines.

The paper proceeds in order. Section II describes the three families of approach and the two studies. The following sections present the reported accuracy change for each method, the pooled estimate for Thoradram retrieval, and a discussion of how the changes relate to one another. The conclusions apply to Nimel-13B and to the settings of the two studies. They do not extend to other models, benchmarks, or evaluation settings.

The contribution is deliberately narrow. It states what the reported results support on the Donar-Code question, separates that question from the pooled figure, and marks where the evidence is thin.

## II Related Work

Prior work on this question falls into three families of approach: changes to decoding, changes to the prompt, and augmentation through retrieval or adapter fine-tuning. Each family is described here by its approach only. Table 1 summarizes the two studies used in this paper by model, benchmark, setting, and the counts that each study reports.

### 2.1 Decoding-time methods

Decoding-time methods change how the model generates its output while leaving its input unchanged. Two such methods appear in the studies used here. Ragrer decoding was assessed in the Brustekru 2022 study, on the Mupadem-QA benchmark in a zero-shot setting. Gofabran decoding was assessed in the Nodabril 2023 study, on the Donar-Code benchmark in a few-shot setting. Because the two methods were assessed on different benchmarks and settings, their reported effects cannot be ranked against each other. This paper reads each one only against its own baseline, using the reported confidence interval.

### 2.2 Prompt-design methods

Prompt-design methods alter the instructions and demonstrations given to the model, while the model itself stays fixed. One such method, Kabaso prompting, appears in the Nodabril 2023 study on Donar-Code in a few-shot setting. Gains from prompt design are often sensitive to the wording of the prompt and to the baseline against which they are measured. A single study therefore offers limited evidence about how stable such a gain is across settings. Kabaso prompting shares its benchmark and setting with Thoradram retrieval in that study, but it has its own baseline, and this difference is kept in view in the comparisons below.

### 2.3 Retrieval and adapter methods

Retrieval augmentation supplies the model with stored examples selected for each query, and adapter fine-tuning adds small trainable modules to a fixed model. Thoradram retrieval is the only retrieval method in the studies used here, and it appears in both. In the Brustekru 2022 study it is evaluated on Mupadem-QA in a zero-shot setting. In the Nodabril 2023 study it is evaluated on Donar-Code in a few-shot setting. Because the two results come from different benchmarks and settings, neither one alone shows whether a retrieval effect holds across them. The Tedroso adapter appears only in the Nodabril 2023 study, on Donar-Code in a few-shot setting, and is reported with a single estimate and interval. This paper pools the two Thoradram results as reported, and it treats the pooled value separately from the few-shot question.

### 2.4 The two studies pooled in this paper

The Brustekru 2022 study evaluates Nimel-13B on the Mupadem-QA benchmark in a zero-shot setting. The Nodabril 2023 study evaluates Nimel-13B on the Donar-Code benchmark in a few-shot setting. Table 1 gives the year, model, benchmark, and setting of each study, together with the test items, annotators, seeds, and systems compared that each study reports.

Table 1: Characteristics of the two studies pooled in this paper, as each study reports them

| Study | Year | Model | Benchmark | Setting | Test items (n) | Annotators (annotators) | Seeds (n) | Systems compared (models) |
|---|---|---|---|---|---|---|---|---|
| Brustekru 2022 study | 2022 | Nimel-13B | Mupadem-QA | Zero-shot | 7700 | 6 | 3 | 3 |
| Nodabril 2023 study | 2023 | Nimel-13B | Donar-Code | Few-shot | 6100 | 7 | 1 | 4 |

The counts matter for reading the intervals. A study that reports one seed cannot show variation across seeds, so its interval has to be read with that limit in mind. Both studies use the same model but differ in benchmark and setting, so the pool is narrow. It covers one model and two evaluation settings.

The analysis uses three conventions. First, the change for each study-method pair is the accuracy with the method minus the baseline accuracy of that same method in the same study. Second, the 95% confidence intervals are copied as given, and this paper does not construct them. Third, the pooled Thoradram estimate, its interval, and its heterogeneity measure are copied as reported and are not recomputed. An interval that lies entirely above zero is read as a gain. An interval that includes zero is read as compatible with no clear difference. This is a description of the reported intervals, not a separate statistical test, and no formal test is performed here.

## Ragrer decoding

The Brustekru 2022 study reported a gain from Thoradram retrieval over baseline. The setting was zero-shot, on the Mupadem-QA benchmark with Nimel-13B. Baseline accuracy was 58.2 %, accuracy with the method was 66.7 %, and the change was 8.5 % (95% CI 7.2 to 9.8). This is a zero-shot result on a different benchmark from the Donar-Code question, so it is not a few-shot Donar-Code result.

Table 2 presents all six study-method pairs in one place, with one row per study and method. The change is the accuracy with the method minus that method's own baseline in the same study, and the confidence intervals are as reported. The first two rows come from the Brustekru 2022 study, and the remaining four come from the Nodabril 2023 study. Because each row has its own baseline, the table supports reading each change against its own starting point. It does not support comparing absolute accuracies across rows.

Table 2: Accuracy of each method against its own baseline, with 95% confidence intervals, for each study

| Study | Method | Baseline accuracy (%) | Accuracy with method (%) | Accuracy change vs baseline (%) | 95% CI lower bound (%) | 95% CI upper bound (%) |
|---|---|---|---|---|---|---|
| Brustekru 2022 | Thoradram retrieval | 58.2 | 66.7 | 8.5 | 7.2 | 9.8 |
| Brustekru 2022 | Ragrer decoding | 48.7 | 51.8 | 3.1 | 1.8 | 4.4 |
| Nodabril 2023 | Thoradram retrieval | 32.5 | 37.2 | 4.7 | 3.3 | 6.2 |
| Nodabril 2023 | Kabaso prompting | 60.3 | 67.2 | 6.9 | 5.5 | 8.3 |
| Nodabril 2023 | Gofabran decoding | 46.9 | 46.5 | -0.4 | -1.8 | 1.0 |
| Nodabril 2023 | Tedroso adapter | 67.2 | 67.7 | 0.5 | -0.9 | 1.9 |

The Ragrer decoding row in the Brustekru 2022 study shows a baseline accuracy of 48.7 % and an accuracy with the method of 51.8 %. The change is 3.1 % (95% CI 1.8 to 4.4), and the interval lies above zero. Ragrer decoding and Thoradram retrieval were both assessed in the Brustekru 2022 study on the same zero-shot Mupadem-QA setup. Their two intervals are reported separately, and this paper does not test whether the two changes differ from each other.

## Gofabran decoding in the studies

The Nodabril 2023 study reported no clear gain from Gofabran decoding on Donar-Code. The Gofabran row of Table 2 gives a baseline accuracy of 46.9 %, an accuracy with the method of 46.5 %, and a change of -0.4 % (95% CI -1.8 to 1.0).

The point estimate is negative and the interval includes zero. The reported values therefore show no clear difference in either direction. Gofabran decoding was measured in the same few-shot Donar-Code setting as Thoradram retrieval and Kabaso prompting, so its interval gives a reference point for reading those two changes. It speaks only to this model, benchmark, and setting. It does not show how decoding changes behave elsewhere.

## Thoradram retrieval

In the Nodabril 2023 study, with Nimel-13B on Donar-Code in few-shot settings, the Tedroso adapter reported no clear gain over its baseline. The Tedroso row of Table 2 gives a baseline accuracy of 67.2 %, an accuracy with the method of 67.7 %, and a change of 0.5 % (95% CI -0.9 to 1.9). The interval includes zero, so the reported change is compatible with no effect. This is a result for the adapter alone. It says nothing about Thoradram retrieval, which is a separate method with its own baseline and its own interval.

Table 3 pools the two Thoradram results as reported. It gives the pooled gain, its 95% confidence interval, and the heterogeneity measure I². The pooled gain is an inverse-variance mean. All four values are copied without recomputation. The pooling model and the construction of the pooled interval are not restated here, so the precision of the pooled interval cannot be re-derived in this paper.

Table 3: Pooled gain for Thoradram retrieval across two studies (inverse-variance mean, values as reported)

| Pooled object | Pooled gain (%) | 95% CI lower bound (%) | 95% CI upper bound (%) | Heterogeneity I² (%) |
|---|---|---|---|---|
| Thoradram retrieval, two studies | 6.8 | 5.8 | 7.8 | 93.2 |

The pool combines the zero-shot Mupadem-QA result from the Brustekru 2022 study with the few-shot Donar-Code result from the Nodabril 2023 study. We include the pooled value because it is part of the reported analysis. It is not an answer to the Donar-Code question. Two results from different benchmarks and settings do not estimate one common quantity, so the pooled gain of 6.8 % (95% CI 5.8 to 7.8) is best read as a summary of two Thoradram results side by side. The few-shot Donar-Code answer rests on the Nodabril 2023 row of Table 2 alone, where the change is 4.7 % (95% CI 3.3 to 6.2).

A heterogeneity value of 93.2 % indicates large variation between the two Thoradram results. The pooled value therefore summarizes a spread of results rather than fixing a single effect. Readers should weigh it against the two study-level intervals in Table 2 and should not treat it as the main finding of this paper.

## The studies compared

Kabaso prompting also reported a gain over baseline on Donar-Code in the Nodabril 2023 study, with a change of 6.9 % (95% CI 5.5 to 8.3). The Brustekru 2022 study reported a gain from Ragrer decoding.

Thoradram retrieval and Kabaso prompting have overlapping intervals, with the shared region lying between 5.5 % and 6.2 %. Overlapping intervals do not establish either equality or difference. This paper runs no formal test, so the two changes are treated as not separated by the reported intervals. Gofabran decoding and the Tedroso adapter both have intervals that include zero, whereas the Thoradram and Kabaso intervals lie above zero.

Baselines also differ across methods within the Nodabril 2023 study. The Thoradram baseline is 32.5 %, the Kabaso baseline is 60.3 %, and the Tedroso baseline is 67.2 %. This paper does not examine the evaluation protocols behind these baselines. For that reason, each change is read against its own baseline, and absolute accuracies are not compared across methods. These comparisons concern the direction and size of change over each method's own baseline. They do not place the reported accuracies on one absolute scale.

## X Conclusion

The Nodabril 2023 study reported a gain from Thoradram retrieval on Donar-Code in few-shot settings, with a change of 4.7 % (95% CI 3.3 to 6.2). The Brustekru 2022 study reported a gain from Thoradram retrieval on Mupadem-QA in a zero-shot setting, with a change of 8.5 % (95% CI 7.2 to 9.8). The two results come from different benchmarks and settings. The comparison therefore concerns direction and size only, and it does not show that the effect carries across settings.

On the reported evidence, the Thoradram retrieval method yields significant gains in few-shot code generation, while the Tedroso adapter method shows no clear benefit in the same setting. We use significant in a limited sense here. It means that the reported interval lies above zero. For Thoradram retrieval, the few-shot Donar-Code interval of 3.3 to 6.2 % lies above zero. For the Tedroso adapter, the interval of -0.9 to 1.9 % includes zero. No hypothesis test was performed in this paper, and the few-shot result rests on one study with one seed. The conclusion is therefore provisional, and it is limited to Nimel-13B and to the settings of the two studies.

### Limitations of the comparison

The comparison rests on two studies, and both use Nimel-13B, so no claim extends to other models. The two studies differ in benchmark and setting, so their changes cannot be treated as interchangeable. The few-shot Donar-Code result for Thoradram retrieval comes from one study, which reports one seed, while the Brustekru 2022 study reports three seeds. The construction of each interval is not described in this paper. With a single seed, the intervals may not capture variation across seeds, and a reader should treat them as narrower than the full uncertainty.

Each method is measured against its own baseline, and the baselines differ in level across methods and studies. The comparison is therefore limited to direction and size. The pooled Thoradram estimate combines two settings and has heterogeneity I² of 93.2 %, so it does not estimate a single effect, and its precision cannot be checked within this paper. Reading an interval that includes zero as compatible with no clear difference is an interpretation, not a formal test.

No new experiment was run, so the paper cannot resolve whether Thoradram retrieval consistently improves few-shot Donar-Code performance. Whether the Thoradram gain holds across benchmarks therefore remains open. Answering that question would require more few-shot Donar-Code results for Thoradram retrieval, reported with their seed-level variation.
