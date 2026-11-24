# Zero-shot prompting efficacy on the Mupadem-QA benchmark: A comparative analysis of Thipom-7B and Nimel-13B

## Abstract

Whether a prompting method keeps its effect as model size changes is an open question for zero-shot evaluation. We pool five study settings that use two models, Thipom-7B and Nimel-13B, and three benchmarks, Donar-Code, Vofal-Math and Mupadem-QA, to ask how consistently prompting methods perform across model scales. One of the five settings is few-shot; it is kept in the pool and flagged wherever it is used. The Tilutron 2020 study reported a gain for Kabaso prompting on Mupadem-QA with Nimel-13B, from 48.5% to 55.1% accuracy, 6.6% (4.9 to 8.3). The inverse-variance pooled mean gain across the five Kabaso estimates is 5.8% (5.2 to 6.3), with an I² of 92.4%, which indicates strongly heterogeneous estimates that a single pooled value cannot represent. For Thetran prompting, the single Mupadem-QA study reports no gain, 0.2% (-1.5 to 1.9), and one null result cannot show that its effect varies with scale. Mupadem-QA evidence comes from one mid-sized study, and no matched small-model comparison on that benchmark is available, so consistent Mupadem-QA gains across both model sizes are not established. The paper is a position paper that runs no new experiment; it identifies the matched zero-shot comparison needed to settle the question.

## Introduction

Each new prompting method is usually evaluated on one model and one benchmark, so a reported gain rarely says how the method behaves at another model size.

Prompting changes how a large language model responds to a task without changing the model itself, which makes it an inexpensive way to improve results. A method that helps one model on one benchmark is often expected to help other models as well, but that expectation is seldom tested across model scales. This paper asks how consistently prompting methods perform across different model scales in zero-shot settings, where the model receives the task without worked examples.

The Tilutron 2020 study reports a gain for Kabaso prompting on Mupadem-QA with Nimel-13B in a zero-shot setting. The Bitor 2026 study, which evaluates a zero-shot setting on Donar-Code with Nimel-13B, also reports a gain from Kabaso prompting, so the reported pattern is not confined to Mupadem-QA. The pooled evidence also contains one few-shot study, which changes the task conditions and so is not a zero-shot observation. The reported gains come from different benchmarks, and only one of the mid-sized studies uses Mupadem-QA. The pattern is encouraging, yet it does not by itself show that a gain on one benchmark holds as model size changes.

The question is harder than it looks, because the studies that bear on it do not start from the same place. The settings differ in benchmark, in model size and in whether worked examples are supplied. A method that lifts a weak baseline may have little room to help a strong one, so a gain measured in one setting says little about how the same method behaves in another. Baseline accuracy also varies widely across the pooled rows, as Table 3 shows, which is one reason the gains cannot be read as a single quantity.

Evidence for the second method, Thetran prompting, is thinner. The Tilutron 2020 study of Thetran prompting, which uses Mupadem-QA and Nimel-13B in a zero-shot setting, reports no clear difference from its baseline. A single null result cannot establish that the effect of Thetran varies with scale. That variability is a hypothesis which the pooled evidence is consistent with, and it needs a direct test before it can be stated as a finding.

Pooling the five Kabaso estimates gives an inverse-variance mean gain of 5.8% (5.2 to 6.3), but I² is 92.4%, so the individual estimates are strongly heterogeneous. The pool mixes a few-shot study with zero-shot studies and draws on three benchmarks, so the mean summarises a spread of effects rather than one effect that holds everywhere. The small-model evidence comes from a different benchmark than the mid-sized Mupadem-QA evidence, so the two cannot be combined into one matched comparison. A matched comparison of Kabaso and Thetran on Mupadem-QA, across a small and a mid-sized model under zero-shot settings, is needed to settle the cross-scale question directly.

This paper is a position paper. It pools existing study-level evidence, states the claim that the evidence supports, and marks the comparison that the evidence cannot settle. It runs no new experiment, so its conclusions are scoped to five study settings, two model sizes and three benchmarks, and they do not describe scaling behaviour in general.

The contribution is a scoped synthesis rather than a final answer to the cross-scale question. On the pooled evidence, Kabaso gains are reported in each of the five studies, the Mupadem-QA comparison that would test scale consistency directly remains open, and the variability of Thetran is a hypothesis rather than a result. The synthesis therefore sets out what the existing evidence can and cannot say about consistency across model scale.

## Background

Prior work approaches cross-scale consistency through three routes: zero-shot evaluations that compare a prompting method against a baseline without it, few-shot evaluations that supply worked examples, and evaluations on a smaller model. Each route tests a method in one setting, so none of them gives a matched comparison across scales on one benchmark. The subsections below group the relevant work by these routes.

### Single-study zero-shot evaluations

Zero-shot studies compare a prompting method against a baseline on one model and one benchmark, with the task given without examples. The studies in this group share a mid-sized model but differ in benchmark, and each establishes an effect in one place. The Sitafur 2020 study, which evaluates zero-shot prompting on Vofal-Math with Nimel-13B, is one neighbouring setting in which Kabaso prompting reported a gain. The Tilutron 2020 study, the only Mupadem-QA study in the set, was run with one random seed, so its estimate carries no seed-level replication. Because it involves a single model size, it cannot show how an effect changes with scale. We keep these studies as separate settings, pool them to ask whether a Kabaso gain recurs across benchmarks, and treat the Mupadem-QA study as the only direct test of that benchmark rather than generalising from it.

### Few-shot evaluations

Few-shot evaluations place worked examples alongside the task, so they measure a prompting method under different conditions from zero-shot ones. The Dedrola 2021 study is one such study; it tests a method on a mid-sized model using the Donar-Code benchmark. Its result is a real observation, but it is not a zero-shot gain, and it is easy to pool with zero-shot estimates without noticing the difference. Its maximum context is also shorter than that of the zero-shot studies, which is a further difference in evaluation conditions. We keep the study in the pooled estimate, flag it wherever it is used, and avoid reading it as zero-shot evidence. For the same reason, we do not compute a zero-shot-only pooled value.

### Evaluations on a smaller model

Evaluations on a smaller model ask whether an effect seen at one scale also appears at a smaller one. The Rokrar 2025 study is one zero-shot study of this kind; it uses the smaller Thipom-7B model on the Vofal-Math benchmark. Its benchmark differs from that of the mid-sized Mupadem-QA study, so small-model evidence and mid-sized Mupadem-QA evidence cannot be combined into one matched comparison. The study bears on whether a Kabaso effect is also reported at the smaller scale, but it does not close the Mupadem-QA gap, and we do not present it as a substitute for that comparison.

## Methods

### Study selection and characteristics

The evidence base consists of five studies: the Bitor 2026 study, the Dedrola 2021 study, the Tilutron 2020 study, the Sitafur 2020 study and the Rokrar 2025 study. Four of them use Nimel-13B, and the Rokrar 2025 study uses Thipom-7B. Among them, the Dedrola 2021 study reports a gain from Kabaso prompting in a few-shot setting on Donar-Code with Nimel-13B. The other four studies are zero-shot. Table 1 gives the model, compute and test set size of each study.

Table 1: Characteristics of the five pooled studies: model, compute and test set size

| Study | Model | Compute (GPU-h) | Test set size (n) |
|---|---|---|---|
| Bitor 2026 | Nimel-13B | 256 | 4550 |
| Dedrola 2021 | Nimel-13B | 560 | 8850 |
| Tilutron 2020 | Nimel-13B | 680 | 2800 |
| Sitafur 2020 | Nimel-13B | 104 | 7400 |
| Rokrar 2025 | Thipom-7B | 356 | 8600 |

Table 1 reports these characteristics for context. The pooled analysis uses only the reported effect estimates and their intervals, so compute and test set size do not enter the calculation.

The five studies are those considered here. They were not drawn from a systematic search, and every Kabaso estimate in the set is positive. This sign pattern may reflect selection toward reported gains, so the pooled mean should not be read as an average over the literature on these methods. Each study also uses its own benchmark, model, setting and seed count. Task formats, prompt wording and scoring rules are not standardised across the studies in this paper, so comparability is assumed only at the level of the benchmark name.

### Effect measures and pooling

For each study and method, the effect is the accuracy with the method minus the baseline accuracy on the same benchmark. It is expressed in percent and reported with its 95% confidence interval. Baseline accuracy and accuracy with the method are both given in percent.

The pooled mean gain is an inverse-variance mean across the five Kabaso estimates, and I² is the heterogeneity statistic. Both quantities are taken as reported for each study and are not recomputed here. No zero-shot-only pooled estimate and no sensitivity analysis is computed. The pooled value includes the few-shot estimate of the Dedrola 2021 study, and it summarises estimates that span three benchmarks and two model sizes.

The pooled interval is an inverse-variance interval, and it is read here as a summary of these five estimates. It is not a range within which the gain of a new setting would fall. Because I² is high, the interval may understate the uncertainty that a model allowing for between-study variance would show. Each study interval reflects variation within one study and does not capture differences in benchmark, model size, setting or seed count between studies.

A confidence interval that includes zero is read as compatible with no gain.

The paper runs no new experiment. All values are taken from the reported study results.

## Results

### Study setup

Table 2 lists the benchmark, setting, maximum context and number of random seeds for each study. Four studies are zero-shot and one, the Dedrola 2021 study, is few-shot. The few-shot study has a maximum context of 2048 tokens, against 16384 or 32768 tokens for the zero-shot studies. The Tilutron 2020 study on Mupadem-QA is the only study that uses a single seed. The studies therefore differ in evaluation conditions as well as in model and benchmark, and the effect of these differences on the reported gains is not analysed here.

Table 2: Benchmark, setting, maximum context and random seeds of each pooled study

| Study | Benchmark | Setting | Maximum context (tokens) | Random seeds (n) |
|---|---|---|---|---|
| Bitor 2026 | Donar-Code | zero-shot | 32768 | 5 |
| Dedrola 2021 | Donar-Code | few-shot | 2048 | 3 |
| Tilutron 2020 | Mupadem-QA | zero-shot | 16384 | 1 |
| Sitafur 2020 | Vofal-Math | zero-shot | 32768 | 3 |
| Rokrar 2025 | Vofal-Math | zero-shot | 16384 | 3 |

Among the Vofal-Math studies, the Sitafur 2020 study uses Nimel-13B, while the Rokrar 2025 study uses the smaller Thipom-7B model. The Rokrar 2025 study reports a gain from Kabaso prompting on Vofal-Math, shown in Table 3, against a baseline given in the same table.

### Reported effects and pooled estimate

Table 3 gives the baseline accuracy, the accuracy with each method, the accuracy gain with its 95% confidence interval and, for the pooled row, the heterogeneity statistic I².

Table 3: Accuracy of each method against its baseline with 95% confidence intervals, and the pooled inverse-variance estimate for Kabaso prompting

| Study and method | Baseline accuracy (%) | Accuracy with method (%) | Accuracy gain, estimate (95% CI) (%) | Heterogeneity I² (%) |
|---|---|---|---|---|
| Bitor 2026, Kabaso prompting | 40.1 | 42.3 | 2.2 (0.8 to 3.5) | not reported |
| Dedrola 2021, Kabaso prompting | 69.7 | 76.4 | 6.7 (5.7 to 7.7) | not reported |
| Tilutron 2020, Kabaso prompting | 48.5 | 55.1 | 6.6 (4.9 to 8.3) | not reported |
| Sitafur 2020, Kabaso prompting | 81.6 | 89.2 | 7.6 (6.6 to 8.6) | not reported |
| Rokrar 2025, Kabaso prompting | 57.0 | 60.6 | 3.6 (2.1 to 5.0) | not reported |
| The Tilutron 2020 study reported no gain from Thetran prompting. | 46.5 | 46.7 | 0.2 (-1.5 to 1.9) | not reported |
| Pooled, Kabaso prompting (five studies) | not reported | not reported | 5.8 (5.2 to 6.3) | 92.4 |

All five Kabaso rows have confidence intervals that lie above zero. The rows agree in sign but not in size. The smallest Kabaso gain and the largest both appear in Table 3, and they come with the lowest and the highest baseline accuracy in the table. With five estimates, this pattern is descriptive only. No baseline analysis is performed in this paper, and such an analysis would be tentative in any case.

The Thetran row is the only row for a method other than Kabaso, and its interval includes zero. The interval is centred near zero and is compatible with no gain, so it cannot separate a Thetran effect from none at this scale.

The pooled inverse-variance mean gain for Kabaso across the five studies is 5.8% (5.2 to 6.3). Its I² of 92.4% is high, which means the single pooled value summarises estimates that differ strongly and hides the differences between the settings it combines. No subgroup split and no zero-shot-only pooled value is computed here, so the pooled value cannot be decomposed.

## Discussion

This paper asked how consistently prompting methods perform across model scales in zero-shot settings. The pooled evidence spans two model sizes and three benchmarks, and every Kabaso estimate in it is positive. The pooled mean gain is 5.8% (5.2 to 6.3). Its I² of 92.4% shows that the five estimates are strongly heterogeneous, so the pooled value summarises spread effects rather than a single effect that holds at every scale. The pooled figure should therefore be read as a description of the pool, not as an estimate of how gains change with model size.

The Mupadem-QA benchmark carries the central claim, and it appears in one study. That study is a mid-sized, Nimel-13B evaluation. The only small-model study in the set, the Rokrar 2025 study, uses Vofal-Math, so no small-model result exists on Mupadem-QA. The evidence supports a Kabaso gain on Mupadem-QA for a mid-sized model. It does not establish consistent Mupadem-QA gains for both small and mid-sized models, and we do not claim that it does.

The variability of Thetran prompting rests on one Mupadem-QA test. A single test is compatible with results that vary across scale, but it cannot show that they do. We therefore keep variability as a hypothesis that the pooled evidence is consistent with and that needs a direct test, not as a finding.

The pool mixes a few-shot estimate with zero-shot estimates and draws on three benchmarks, two model sizes, different maximum context lengths and different seed counts. Scale is therefore confounded with benchmark, few-shot status, context length and seed count, and the analysis cannot isolate an effect of scale. No zero-shot-only value is computed here, and no sensitivity analysis is run, so the pooled figure should be read as a summary of heterogeneous evidence rather than as a precise estimate of an average effect.

The conclusions are also limited by the design. The evidence rests on five study-level summaries, one Mupadem-QA study with one seed and one Thetran study. The set was not drawn from a systematic search, so the pooled estimates may not represent the wider literature and may be affected by selection or publication bias. Each interval reflects variation within one study and does not capture variation between benchmarks, model sizes or seed counts, so the pooled interval may understate the uncertainty in the pool. Baseline accuracies differ widely across the rows, and this paper does not analyse whether gains depend on baseline accuracy. The small-model evidence comes from a different benchmark and cannot be combined with the Mupadem-QA comparison.

A test that could settle the cross-scale question would need matched conditions. It would require the same benchmark, the same evaluation protocol, and comparable context and seed counts across a small and a mid-sized model. Without these conditions, a difference between scales would remain confounded in the same way as in the present pool. The comparison that would settle the question is therefore a matched zero-shot test of Kabaso and Thetran prompting on Mupadem-QA with Thipom-7B and Nimel-13B. The present evidence cannot settle that question, and this paper reports no such test. Its conclusions remain scoped to the five study settings described above.
