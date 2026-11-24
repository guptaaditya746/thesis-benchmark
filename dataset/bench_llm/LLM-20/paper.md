# Reported Prompting Gains on Nodrana-70B: A Re-analysis of Four Zero-Shot Evaluation Studies

## Abstract

Claims that a prompting method helps large language models rest on a small number of zero-shot evaluations. This paper re-analyses four published zero-shot studies of two prompting methods, Kabaso prompting and Thetran prompting, with each method reported by three of them. The Grodrokris 2021 study and the Mitra 2023 study evaluate Nodrana-70B on the Mupadem-QA benchmark, the Stutohas 2023 study evaluates Nodrana-70B on the Vofal-Math benchmark, and the Rokrar 2025 study evaluates Thipom-7B on Vofal-Math. Evaluation sets range from 500 to 8600 examples. The Stutohas 2023 study reported no gain from Thetran prompting on the Vofal-Math benchmark. Accuracy differences are pooled per method as inverse-variance mean gains, and the pooled values are reported here without recomputation. The pooled estimate for Thetran prompting is 0.2% (95% CI -1.7% to 2.0%, I² 0.0%, three studies), and its interval spans zero. The pooled estimate for Kabaso prompting is 3.5% (95% CI 2.2% to 4.8%, I² 0.3%, three studies). Its interval lies above zero, but it includes the Rokrar 2025 result on a different model, and its component studies pair a gain on Mupadem-QA with a null result on Vofal-Math. Method, benchmark and model effects therefore cannot be separated. The paper runs no new experiment and is restricted to the four studies and the measures they report.

## Introduction

Each of the two prompting methods examined here, Kabaso prompting and Thetran prompting, is reported by only three zero-shot studies, and the evaluation sets behind those reports differ in size and in benchmark. A claim that a method helps a model is therefore only as strong as the small number of reports that support it.

The starting point of this paper is the Grodrokris 2021 study. It evaluates Nodrana-70B on the Mupadem-QA benchmark in a zero-shot setting, and its initial findings are the reference against which the later reports are read. The question is whether the initial findings of the Grodrokris 2021 study on Nodrana-70B are borne out by the subsequent studies that examine the same model.

The later studies differ from it in part. The Mitra 2023 study also uses Mupadem-QA.

This arrangement makes it difficult to separate a method effect from a benchmark effect. A difference between two reports could come from the prompting method, the benchmark, the number of evaluation examples or the way each run was set up, and the reports on their own do not show which of these is responsible. Pooling the reported accuracy differences for each method, and placing each study's setup beside its result, is the step taken here to make the comparison explicit.

This paper is a re-analysis of published evaluation results. It pools the reported accuracy differences for each method, places the setup of each study beside its outcome and runs no new experiment. Its scope is the four studies, the zero-shot setting and the measures the studies report. The Rokrar 2025 study is read as context and is not treated as a replication on Nodrana-70B. Compute is listed for context only and is not used in the pooled estimates.

## Thetran prompting: what the studies show

Prompting methods such as Kabaso prompting and Thetran prompting are usually introduced as add-ons to a fixed model, and the form of the evidence shapes how far their reported effects can be read. A single report yields one estimate bound to one sample, one benchmark and one setting, and a gain seldom checked against a second source is hard to judge on its own. A follow-up evaluation retests the method on the same or a related model, often on a different benchmark. A disagreement between such reports can then come from the method, the benchmark, the number of examples or the run itself, and it is not evidence of a failed replication unless the reports share a measure and a comparable setup. Pooled summaries weight each study by precision. A pooled interval can look more decisive than its inputs, particularly when it is reported without a heterogeneity measure, so this paper keeps the pooled values apart from the per-study results.

### Evaluation metrics

Each study reports accuracy in percent on its benchmark, once for a baseline and once for the model with the prompting method applied. The accuracy difference is the accuracy with the method minus the baseline. Each study also gives a 95% confidence interval for that difference, through a lower and an upper bound. For each method, the pooled estimate is an inverse-variance mean gain across the three studies that report it, and it comes with its own 95% confidence interval and a heterogeneity measure, I², in percent. I² expresses the share of variation across studies that is not attributable to sampling error. How each interval was derived is not described in this paper, and the intervals are used as given.

Three studies report Thetran prompting: the Grodrokris 2021 study, the Mitra 2023 study and the Stutohas 2023 study. All three are zero-shot evaluations, and their setups are set out in Table 1. Two of them evaluate Nodrana-70B on Mupadem-QA, and the third keeps the model while moving to Vofal-Math. Each Thetran difference is set beside its interval in Table 2. The Stutohas 2023 study reported no gain from Thetran prompting on the Vofal-Math benchmark.

Kabaso prompting is reported in the same way by three studies, and the per-study differences can be read side by side with the Thetran differences because both methods are measured on the same scale. The Grodrokris 2021 study reported a gain from Kabaso prompting on Mupadem-QA. The Kabaso reports, however, are not all on the same benchmark or model, and the next sections set out how far that matters.

## Datasets

The four studies differ in benchmark and model, and Table 1 gives their evaluation counts. Two benchmarks are used. Mupadem-QA is the benchmark of the Grodrokris 2021 study and the Mitra 2023 study, and Vofal-Math is the benchmark of the Stutohas 2023 study and the Rokrar 2025 study. Nodrana-70B is the model in three of the studies, and Thipom-7B is the model in the Rokrar 2025 study. All four are zero-shot evaluations.

### Evaluation dataset

The studies are placed on their benchmarks and models in turn. The Grodrokris 2021 study evaluates Nodrana-70B on Mupadem-QA in a zero-shot setting. The Mitra 2023 study evaluates Nodrana-70B on Mupadem-QA, zero-shot. The Stutohas 2023 study evaluates Nodrana-70B on Vofal-Math, zero-shot. The Rokrar 2025 study evaluates Thipom-7B on Vofal-Math, zero-shot, and reported a gain from Kabaso prompting. Because it ran on Thipom-7B rather than Nodrana-70B, its Kabaso result is context for the comparison and is not a test on the same model.

## The case of Kabaso prompting

### Study setups

Table 1 gives the setup of each study in one place, so that the setups behind the Kabaso reports can be read beside their results in the next section.

Table 1: Setup of the four evaluation studies: model, benchmark, setting, evaluation examples and compute

| Study | Model | Benchmark | Setting | Evaluation examples (n) | Compute (GPU-h) |
|---|---|---|---|---|---|
| Grodrokris 2021 study | Nodrana-70B | Mupadem-QA | Zero-shot | 750 | 684 |
| Stutohas 2023 study | Nodrana-70B | Vofal-Math | Zero-shot | 500 | 760 |
| Mitra 2023 study | Nodrana-70B | Mupadem-QA | Zero-shot | 1800 | 440 |
| Rokrar 2025 study | Thipom-7B | Vofal-Math | Zero-shot | 8600 | 356 |

Three of the four studies report Kabaso prompting: the Grodrokris 2021 study, the Stutohas 2023 study and the Rokrar 2025 study. The Mitra 2023 study is included for its Thetran result and for the comparison of setups.

The setups differ in ways that bear on the Kabaso comparison. The Rokrar 2025 study runs on Thipom-7B. The evaluation example counts of the three Kabaso studies (750, 500 and 8600) and their compute budgets (684, 760 and 356 GPU-h) also differ. Compute is reported for context and is not analysed as a predictor of the reported differences.

## What the studies show

### Results

Table 2 reports, for each study and method, the baseline accuracy, the accuracy with the method, the accuracy difference and the two bounds of the 95% confidence interval. It ends with one pooled row per method, and the heterogeneity measure appears in the last column. Values are shown as reported.

Table 2: Accuracy reported by each study for each prompting method, with pooled inverse-variance estimates for each method (three studies each)

| Study and method | Baseline accuracy (%) | Accuracy with method (%) | Accuracy difference or pooled estimate (%) | 95% CI lower bound (%) | 95% CI upper bound (%) | Heterogeneity I² (%) |
|---|---|---|---|---|---|---|
| Grodrokris 2021 study: Thetran prompting | 52.6 | 52.6 | 0.0 | -3.6 | 3.6 | not reported |
| Stutohas 2023 study: Kabaso prompting | 32.2 | 32.5 | 0.3 | -4.6 | 5.2 | not reported |
| Mitra 2023 study: Thetran prompting | 53.6 | 54.0 | 0.4 | -2.0 | 2.8 | not reported |
| Stutohas 2023 study: Thetran prompting | 58.6 | 58.2 | -0.4 | -5.3 | 4.5 | not reported |
| Grodrokris 2021 study: Kabaso prompting | 55.3 | 59.9 | 4.6 | 0.9 | 8.2 | not reported |
| Rokrar 2025 study: Kabaso prompting | 57.0 | 60.6 | 3.6 | 2.1 | 5.0 | not reported |
| Pooled: Thetran prompting (three studies) | not reported | not reported | 0.2 | -1.7 | 2.0 | 0.0 |
| Pooled: Kabaso prompting (three studies) | not reported | not reported | 3.5 | 2.2 | 4.8 | 0.3 |

In each study row the accuracy difference equals the accuracy with the method minus the baseline. The Grodrokris 2021 and Rokrar 2025 Kabaso differences are positive, and their intervals lie above zero. The Stutohas 2023 study reported no gain from Kabaso prompting on the Vofal-Math benchmark. Its interval includes zero. For Thetran prompting, the three study differences are 0.0%, 0.4% and -0.4%, and each interval includes zero. For context, the Mitra 2023 study reported no gain from Thetran prompting on Mupadem-QA.

Table 2 also shows two baseline values for the same study and benchmark. The Stutohas 2023 study on Vofal-Math has a baseline of 32.2 in its Kabaso row and 58.6 in its Thetran row, and the Grodrokris 2021 study on Mupadem-QA has a baseline of 52.6 in its Thetran row and 55.3 in its Kabaso row. These values are reported as given and are not reconciled here. Each method's comparison therefore rests on its own rows, and the Kabaso and Thetran rows of the same study should be compared with caution.

The pooled estimate for Thetran prompting is 0.2% (95% CI -1.7% to 2.0%, I² 0.0%), and its interval spans zero. The pooled estimate for Kabaso prompting is 3.5% (95% CI 2.2% to 4.8%, I² 0.3%), and its interval lies above zero. These are inverse-variance mean gains and are not recomputed in this paper.

### Discussion

The question concerns whether the initial findings of the Grodrokris 2021 study on Nodrana-70B are borne out by later studies. For Thetran prompting, the later reports are mixed in sign. The Mitra 2023 study reported no gain from Thetran prompting. The Thetran differences are 0.0% for the Grodrokris 2021 study, 0.4% for the Mitra 2023 study and -0.4% for the Stutohas 2023 study, and all three intervals include zero. The Grodrokris 2021 interval runs up to 3.6% and the Mitra 2023 interval up to 2.8%, so these null readings are compatible with positive effects of several points. They do not establish absence of effect.

The pooled Thetran interval, -1.7% to 2.0%, spans zero. It is narrower than any single study interval, and that narrowing depends on the variance model behind the pooled value, which this paper does not specify. With three studies per method, an I² of 0.0% is imprecise and does not show that the three reports are homogeneous.

For Kabaso prompting the picture is different. The Grodrokris 2021 study reported a gain on Mupadem-QA, with an interval from 0.9% to 8.2%. The Stutohas 2023 study reported no gain on Vofal-Math, with an interval from -4.6% to 5.2%. The Stutohas interval contains the Grodrokris point estimate of 4.6%, so the two reports are compatible with one another and cannot be called clearly different on these data. Both evaluate Nodrana-70B in a zero-shot setting, but they differ in benchmark, in evaluation example count (750 against 500) and in compute (684 against 760 GPU-h). The difference between them is therefore confounded and cannot be attributed to the method or to the benchmark.

The Rokrar 2025 study evaluates Thipom-7B on Vofal-Math. It shares a benchmark with the Stutohas 2023 study and a model with neither Nodrana-70B study, and it is read here as context only. Its interval, 2.1% to 5.0%, does not describe Nodrana-70B. The pooled Kabaso estimate, 3.5% (95% CI 2.2% to 4.8%, I² 0.3%), averages over three studies, one of which runs on a different model. Its interval therefore does not describe Nodrana-70B alone. The low I² value does not remove the benchmark and model differences shown in Table 1.

Several limits follow from the design. Only four studies are examined, and each method is reported by three of them, so the pooled values rest on very few inputs. All studies are zero-shot, and few-shot or fine-tuned results are outside the scope of this paper. The values are summary-level, with no per-example results, so item-level agreement cannot be examined. The benchmarks and models differ across the studies, and the reported setups cannot separate the method from these differences. The pooled values depend on the intervals given for each study, and how those intervals were derived is not described here.

Replication is used with care. The question is whether later reports reproduce the initial finding, and this paper speaks of agreement and disagreement in reported direction and in interval overlap, not of strict re-runs of an earlier setup.

## Conclusion

This re-analysis covers four zero-shot studies of two prompting methods, Kabaso prompting and Thetran prompting. Nodrana-70B is the model in three of the studies, which use Mupadem-QA and Vofal-Math. The Rokrar 2025 study, which evaluates Thipom-7B on Vofal-Math, is read as context only.

For Thetran prompting, the reports are mixed in sign, with accuracy differences of 0.0%, 0.4% and -0.4%, and every interval includes zero. The Grodrokris 2021 study reported no gain from Thetran prompting on Nodrana-70B. The Stutohas 2023 study reported no gain from Thetran prompting on the Vofal-Math benchmark. The pooled Thetran estimate, 0.2% (95% CI -1.7% to 2.0%), does not establish absence of effect, because its inputs are null readings with intervals that remain compatible with gains.

For Kabaso prompting, the comparison on Mupadem-QA has no same-benchmark counterpart among these studies, because the later Nodrana-70B report on Mupadem-QA covers Thetran prompting only. Settling the question would require per-example results for each study and a Kabaso evaluation on Nodrana-70B with Mupadem-QA at a comparable evaluation size. The four studies examined here provide neither. The pooled Kabaso estimate also includes a study on a different model. The Grodrokris 2021 study reported a gain from Kabaso prompting, while the Stutohas 2023 study reported no gain from Kabaso prompting.
