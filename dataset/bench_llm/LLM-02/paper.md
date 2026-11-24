# Prompting Efficacy in Arithmetic Reasoning: A Comparative Study

## Abstract

Prompting methods are often reported to improve arithmetic reasoning, but each published study tests one model, one benchmark and one setting, so single reports cannot show whether a gain is consistent. We re-analyse five published studies: the Rokrar 2025 study (Thipom-7B, Vofal-Math, zero-shot), the Mitra 2023 study (Nodrana-70B, Mupadem-QA, zero-shot), the Tekos 2025 study (Thipom-7B, Mupadem-QA, zero-shot), the Nodabril 2023 study (Nimel-13B, Donar-Code, few-shot) and the Rakes 2023 study (Nimel-13B, Vofal-Math, few-shot). For each method, we pool the reported accuracy differences with inverse-variance estimates and report the heterogeneity statistic I² beside each pooled value. The Rakes 2023 study reports a gain from Thoradram retrieval over its baseline. Pooled Kabaso prompting gives 4.6% (95% CI 3.4 to 5.8, I² 82.4%) across two zero-shot studies. Pooled Thoradram retrieval gives 5.7% (95% CI 4.6 to 6.8, I² 74.9%) across two few-shot studies. Pooled Thetran prompting gives -0.0% (95% CI -1.3 to 1.3, I² 0.0%), combining one zero-shot and one few-shot study. Because each pool contains only two studies, the I² values are imprecise, and the pooled values describe these five reports only. The results are mixed: Thetran shows no pooled difference from baseline, and the Kabaso gains come from zero-shot studies alone.

## Introduction

Two recent reports on prompting for arithmetic reach different verdicts. The Rokrar 2025 study tests Thipom-7B in a zero-shot setting on the Vofal-Math benchmark and reports a gain from Kabaso prompting over the model's baseline score. The Mitra 2023 study tests Nodrana-70B in a zero-shot setting on the Mupadem-QA benchmark. It reports no gain from Thetran prompting. Each report can be correct for its own model and benchmark, yet a reader who meets only one of them cannot tell whether a prompting method helps arithmetic in general, or only for the model and benchmark that happened to be chosen.

This disagreement motivates the question this paper asks: whether prompting techniques provide consistent gains in arithmetic tasks. Consistency here is a narrower property than average benefit. A method can produce a clear gain in one study and no clear difference in another without either study being in error, so the question concerns the pattern across studies rather than any single verdict. It asks whether a method that helps in one reported setting also helps in others, and whether the size of the reported effect holds steady across models, benchmarks and settings.

The wider set of reports points in the same direction in some places and apart in others. The Tekos 2025 study tests Thipom-7B on the Mupadem-QA benchmark in a zero-shot setting and reports a gain from Kabaso prompting. The Rakes 2023 study runs Nimel-13B on the Vofal-Math benchmark in a few-shot setting. It reports a gain from Thoradram retrieval over its baseline. Taken together, these reports suggest that the answer may depend on the model, the benchmark and the evaluation setting, which is the pattern a side-by-side reading is designed to expose.

We therefore re-analyse five published studies. Together they span several models and benchmarks, as well as zero-shot and few-shot settings. Each study reports one model, one benchmark and one setting for its comparisons, although each also evaluates several tasks and compares several systems, as Table 1 shows. Each study contributes one baseline-versus-method comparison for each method it reports. Reading these comparisons side by side, we pool the reported effects for each method with inverse-variance weights and report the heterogeneity statistic I² beside every pooled estimate. I² gives the share of the spread between studies that exceeds what sampling error alone would produce. It makes the disagreement visible rather than hiding it inside a single average. With only two studies per pool, however, this share is itself imprecise.

The scope of the claim is deliberately narrow. No new experiment is run here. Every effect is taken from the accuracy that the original study reports, and the pooled values describe only these five studies. They are not estimates for prompting in general, for other models, or for benchmarks outside this set. Readers should therefore treat the pooled figures as a summary of the reported evidence rather than as a forecast of how a method will perform in a new setting.

The contribution of this study is an evidence-weighed answer to one question: whether prompting techniques provide consistent gains in arithmetic tasks, judged from the five reported studies and their pooled effects for each method.

## Related Work

### 2.1 Zero-shot prompting evaluations

Evaluations of prompting methods on arithmetic benchmarks, run without worked examples in the prompt, form the most direct body of prior work for this paper. The design of such a report is simple: one model, one benchmark, a prompted run and a baseline run of the same model. This design isolates the effect of the prompt and makes the comparison easy to read. The choice of baseline can still shape the size of the reported difference, so two reports of the same method may not be directly comparable. Because a single report tests one model on one benchmark, consistency across models and benchmarks cannot be read from any one of them. Our study places the zero-shot studies side by side and pools their reported accuracy differences for each method, so that the spread between them becomes visible.

### 2.2 Few-shot exemplar evaluations

A second group of evaluations places a small number of worked examples in the prompt before the test item. These evaluations ask whether demonstrations can steer a model toward correct arithmetic procedures, and they change the setting in which a method is applied. The number and selection of examples are design choices, so the resulting effects can depend on choices that differ between reports. In our set, the few-shot studies test Thetran prompting and Thoradram retrieval, while Kabaso prompting appears only in zero-shot studies. We keep the two settings in view when reading the intervals, rather than merging them into one average that would hide the difference in conditions.

### 2.3 Retrieval-augmented arithmetic evaluations

A third group adds a retrieval component to arithmetic reasoning with a language model, so that material relevant to the question is placed in the context before the model answers. These evaluations test whether external information improves accuracy beyond what the model achieves from its own parameters. Retrieval adds a second source of variation, the quality of what is retrieved, which is separate from the reasoning step itself. Each Thoradram report in our set uses a single benchmark, so a single-benchmark result does not show how far the effect varies from one benchmark to another. We pool the retrieval results in our set and report the heterogeneity statistic alongside each pooled estimate, so that between-study variation is shown directly.

## Dataset

### Studies and their setups

The analysis draws on five published studies. Four of them are introduced in the Introduction. The fifth, the Nodabril 2023 study, runs Nimel-13B on the Donar-Code benchmark in a few-shot setting and is introduced here. The set mixes zero-shot and few-shot settings. Each study reports one model, one benchmark and one setting for its comparisons, while also evaluating several tasks and comparing several systems.

Table 1 lists the setup of each study, with one row per study, sorted by test set size with the smallest first. Each row gives the model, the benchmark and the setting, followed by the tasks evaluated, the test set size, the GPU time, the number of human raters and the number of systems compared. Each unit is given in the column header.

Table 1: Setup of each study, sorted by test set size (smallest first)

| Study | Model | Benchmark | Setting | Tasks evaluated (tasks) | Test set size (n) | GPU time (GPU-h) | Human raters (annotators) | Systems compared (models) |
|---|---|---|---|---|---|---|---|---|
| Mitra 2023 | Nodrana-70B | Mupadem-QA | zero-shot | 12 | 1800 | 440 | 7 | 9 |
| Tekos 2025 | Thipom-7B | Mupadem-QA | zero-shot | 6 | 2000 | 864 | 2 | 4 |
| Rakes 2023 | Nimel-13B | Vofal-Math | few-shot | 7 | 6000 | 534 | 2 | 8 |
| Nodabril 2023 | Nimel-13B | Donar-Code | few-shot | 14 | 6100 | 114 | 7 | 4 |
| Rokrar 2025 | Thipom-7B | Vofal-Math | zero-shot | 12 | 8600 | 356 | 2 | 3 |

The GPU time, human-rater counts and system counts are shown as descriptors of each study's setup. They give context for the reports, but they are not used as explanatory variables, and the analysis that follows does not depend on them.

### Method labels

The methods carry the labels used in the original reports. Kabaso prompting and Thetran prompting belong to the prompting family, and Thoradram retrieval belongs to the retrieval family. This paper uses these labels as given and does not describe the internal procedure of any method. Pooling across studies assumes that a shared label refers to a comparable intervention. This assumption is a limit of the design, and it is stated here so that each pooled value can be read with it in mind.

## Methodology

### Pooling of reported effects

Each study in the set reports, for a given method, its accuracy with the method and its baseline accuracy on the same benchmark. We define the accuracy difference of a study as its accuracy with the method minus its baseline accuracy, as reported. Each accuracy difference is accompanied by a 95% confidence interval, which we report as lower and upper bounds.

For each method, the pooled estimate is an inverse-variance mean across the studies that report that method. The pooled values are presented as reported and are not recalculated from the per-study rows in Table 2. This paper does not restate the standard-error calculation behind the pooled intervals. Each pooled estimate is reported with its 95% confidence interval and its heterogeneity statistic I², which gives the share of the spread between studies that exceeds what sampling error alone would produce.

The weighting used here adds no between-study variance term, so the intervals reflect the within-study uncertainty carried by each report. When two of the three heterogeneity values are high, the intervals should therefore be read as a limit of the analysis rather than as a complete account of between-study spread.

The differences are absolute, in percentage points on each study's own baseline. The baselines in the set range widely, and a ceiling effect can change the size of an absolute difference. A relative or logit-scale analysis is not part of this paper.

As context for the retrieval estimate, the Nodabril 2023 study reports a gain from Thoradram retrieval in a few-shot setting.

### Scope of the pooled studies

Pooling covers two studies per method. The Kabaso pooled estimate uses the Rokrar 2025 and Tekos 2025 studies, both zero-shot. Both use Thipom-7B, so this pool varies the benchmark, Vofal-Math and Mupadem-QA, but not the model. The Thoradram pooled estimate uses the Nodabril 2023 and Rakes 2023 studies, both few-shot. Both use Nimel-13B on different benchmarks, Donar-Code and Vofal-Math. The Thetran pooled estimate combines the Mitra 2023 study, which is zero-shot, with the Rakes 2023 study, which is few-shot. Its two studies differ in model, benchmark and setting, so the pooled value does not answer a question about any single setting. The Rakes 2023 study enters two pooled estimates, one for each method it reports.

With only two studies per estimate, a single study can shift a pooled value considerably. The heterogeneity figures are therefore read alongside the pooled values rather than in place of them. An I² value computed from two studies is imprecise, and it should be treated as indicative only. We add no subgroup, weighting, sensitivity or selection analyses beyond the inverse-variance pooling described here.

## Experiments

### Re-analysis scope

No new experiment was run for this paper. All values come from the five published studies, and each of those studies reports one model, one benchmark and one setting for its comparisons. This section records only what each study reported. The per-study values and the pooled estimates are presented in the Evidence sections that follow.

This paper does not describe a literature search, inclusion criteria or a screening procedure for the five studies, and it includes no publication-bias or sensitivity analysis. Selection effects therefore cannot be excluded, and the pattern reported here should be read as a summary of this set of studies. Moderator and subgroup analyses are outside the scope of the paper, so no explanation is offered for the heterogeneity that is observed.

### Evaluation Metrics

The metric in each study is accuracy in percent on that study's benchmark. The accuracy difference is the reported gain or drop of a method against its baseline, in %. A negative accuracy difference means that the method scored below its baseline. The 95% confidence interval bounds are given in % for each accuracy difference and each pooled estimate, and the heterogeneity I² is given in % for each pooled estimate. All differences are on the absolute accuracy scale. These definitions match the units used in the tables.

## Evidence on Thetran prompting

### Per-study rows

Table 2 reports the accuracy of each method against its baseline in each study, followed by the three pooled estimates. Per-study rows for Thetran prompting appear for two studies, the Mitra 2023 study and the Rakes 2023 study, and the pooled Thetran estimate draws on both.

Table 2: Reported accuracy of each method against its baseline in each study, with pooled inverse-variance estimates per method

| Study, setting and method | Baseline accuracy (%) | Accuracy with the method (%) | Accuracy difference (%) | 95% CI lower bound (%) | 95% CI upper bound (%) | Heterogeneity I² (%) |
|---|---|---|---|---|---|---|
| Rokrar 2025, zero-shot, Kabaso prompting | 57.0 | 60.6 | 3.6 | 2.1 | 5.0 | not reported |
| Nodabril 2023, few-shot, Thoradram retrieval | 32.5 | 37.2 | 4.7 | 3.3 | 6.2 | not reported |
| Rakes 2023, few-shot, Thetran prompting | 45.0 | 44.8 | -0.2 | -1.8 | 1.3 | not reported |
| Rakes 2023, few-shot, Thoradram retrieval | 57.8 | 64.7 | 6.9 | 5.3 | 8.5 | not reported |
| Tekos 2025, zero-shot, Kabaso prompting | 80.0 | 86.7 | 6.7 | 4.6 | 8.8 | not reported |
| Mitra 2023, zero-shot, Thetran prompting | 53.6 | 54.0 | 0.4 | -2.0 | 2.8 | not reported |
| Pooled, zero-shot, Kabaso prompting (2 studies) | not reported | not reported | 4.6 | 3.4 | 5.8 | 82.4 |
| Pooled, few-shot, Thoradram retrieval (2 studies) | not reported | not reported | 5.7 | 4.6 | 6.8 | 74.9 |
| Pooled, zero- and few-shot, Thetran prompting (2 studies) | not reported | not reported | -0.0 | -1.3 | 1.3 | 0.0 |

In the per-study rows, the differences for Kabaso prompting are positive in both studies that test it, and the differences for Thoradram retrieval are positive in both studies that test it. The two Thetran differences are close to zero, one slightly negative and one slightly positive. The Kabaso rows of the Rokrar 2025 and Tekos 2025 studies enter the Kabaso pooled estimate, and both use Thipom-7B.

The Mitra 2023 study, a zero-shot study on the Mupadem-QA benchmark with Nodrana-70B, reports no clear difference from baseline for Thetran prompting. Its accuracy difference is 0.4%, and its 95% confidence interval runs from -2.0 to 2.8%. The interval includes both small losses and small gains, so this report does not establish that the method has no effect of any size. The Thetran rows of the Rakes 2023 study also appear in Table 2, and their interpretation is taken up in the Conclusion.

### Pooled estimates

The pooled Thetran estimate is -0.0% (95% CI -1.3 to 1.3, I² 0.0%). The value is shown as -0.0%, which rounds to zero at one decimal place, so its sign carries no meaning beyond rounding. The estimate combines one zero-shot study and one few-shot study, so it does not describe either setting on its own, and its I² value rests on two studies.

The pooled Kabaso estimate is 4.6% (95% CI 3.4 to 5.8, I² 82.4%). Both studies in this estimate are zero-shot, both use Thipom-7B, and heterogeneity is high. The pooled gain is positive, but with two studies and an I² value of this size it should not be described as a clear effect. The Kabaso estimate therefore rests on zero-shot studies alone, and only the benchmark varies within it.

## Evidence on Thoradram retrieval

### Per-study rows

The Nodabril 2023 study, which runs Nimel-13B on the Donar-Code benchmark in a few-shot setting, reports a gain from Thoradram retrieval. Its accuracy difference is 4.7%, and its 95% confidence interval runs from 3.3 to 6.2%. The Thoradram rows of the Rakes 2023 study appear in Table 2 and enter the pooled estimate below.

### Pooled estimate

The pooled Thoradram estimate is 5.7% (95% CI 4.6 to 6.8, I² 74.9%). Both Thoradram studies are few-shot, so the pooled estimate describes few-shot settings only. Both studies use Nimel-13B and test it on two different benchmarks, Donar-Code and Vofal-Math. The pooled estimate therefore varies the benchmark but not the model. With two studies and a high I² value, the pooled figure is a summary of these two reports and is not a general property of retrieval.

## Conclusion

Across the five studies, the pooled values for arithmetic prompting are not uniform. Kabaso prompting has a positive pooled estimate of 4.6% across the two zero-shot studies tested, although its heterogeneity is high. Thoradram retrieval has a pooled estimate of 5.7% across the two few-shot studies tested, with high heterogeneity as well. Thetran prompting has a pooled estimate of -0.0%, which shows no pooled difference from baseline.

The answer to whether prompting techniques provide consistent gains depends on what consistency requires. Each pooled gain rests on a single setting: Kabaso on zero-shot studies and Thoradram on few-shot studies. The evidence therefore does not establish a gain for either method that holds across both zero-shot and few-shot conditions. Each pooled estimate also rests on two studies, so the heterogeneity values are imprecise, and the pooled values should be read as summaries of the reported evidence rather than as stable effects for these methods.

Thetran prompting shows no pooled difference from baseline, but that pooled value combines a zero-shot study with a few-shot study, so it covers both settings and neither one alone. The interval of the zero-shot Mitra 2023 study includes both small losses and small gains, and no equivalence margin is set in this paper. The no-difference verdict therefore describes the reported intervals and does not prove the absence of an effect. The Rakes 2023 study reports no gain from Thetran prompting.

Taken together, prompting methods such as Thetran and Kabaso yield mixed results across these five studies. Kabaso gains appear only in zero-shot studies, and Thetran shows no gain in its zero-shot study. Whether prompting techniques provide consistent gains in arithmetic tasks therefore remains open beyond these five studies.
