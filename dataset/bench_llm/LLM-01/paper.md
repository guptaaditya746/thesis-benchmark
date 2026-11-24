# Divergent Outcomes for Decoding Strategies across Model Scale and Benchmark

## Abstract

Whether a reported gain from a decoding method survives a change of model size or benchmark is an open reliability question. We examine it for two decoding methods, Ragrer decoding and Gofabran decoding, using five studies: the Braliram 2023 study, the Lomakra 2023 study, the Lofam 2025 study, the Femem 2023 study and the Dukinal 2025 study. Kabaso prompting, reported in two of these studies, serves as a reference arm. The Braliram 2023 study reported a gain from Ragrer decoding on Thipom-7B with the Mupadem-QA benchmark under zero-shot evaluation, with a difference of 9.0 % (95% CI 7.3 to 10.8). Without rerunning any study, we summarise the reports for each method by inverse-variance pooling and read each pooled interval against zero. The pooled values are 8.5 % (6.9 to 10.1) for Ragrer decoding, -1.8 % (-2.7 to -0.9) for Gofabran decoding and -0.1 % (-1.8 to 1.5) for Kabaso prompting. Each pool combines two reports that differ in model, benchmark or setting, so the pooled values summarise those reports rather than a single effect. The opposite signs of the two decoding methods fit the thesis that Ragrer improves smaller models and degrades larger ones. Scale, setting and method are confounded across the reports, however, and we conclude that the scale claim is not established by them.

## Introduction

Do the reported accuracy effects of two decoding methods hold when the model scale or the benchmark changes? This is the question the paper answers, using only the results that earlier studies report. Decoding methods are offered as a way to raise a language model's benchmark score without retraining the model. They act on the procedure that turns output probabilities into generated text, so they can be attached to an existing system at low cost. That appeal makes their reliability a practical concern, because a gain observed on one model and one benchmark says little about whether it persists on a larger model or on a different test.

We address the question by pooling six method-level reports from five studies. Two report on Ragrer decoding, two on Gofabran decoding and two on Kabaso prompting, which serves as a reference arm rather than a decoding method. The reports cover two models, Thipom-7B and Nimel-13B, and three benchmarks, Mupadem-QA, Vofal-Math and Donar-Code, under zero-shot or few-shot prompting. We read them side by side and ask whether the sign and size of each method's reported effect are stable, or whether they shift with the model and setting in which they were measured.

The pooled values point in opposite directions, with a positive value for Ragrer decoding and a negative value for Gofabran decoding. Read naively, this suggests a scale effect, in which a method helps a smaller model and hurts a larger one. The design does not support that reading. Scale, setting and method are confounded across these reports. Every Ragrer report uses the smaller model under zero-shot prompting, and every Gofabran report uses the larger model under few-shot prompting. A sign difference between the methods could therefore come from scale, from the prompting setting or from the method itself, and the reports cannot separate these explanations.

To read the evidence as far as it goes, we summarise the reports for each method by inverse-variance pooling and examine each pooled interval against zero. No study is rerun. Each pooled value is reported with the heterogeneity measure I² that accompanies it, so that a pooled estimate is not read as more consistent than its inputs. We also state, for each method, how many models and benchmarks its reports cover, because these counts set the limits of any generalisation.

The scope of the conclusions is narrow. They hold for these five studies only. No decoding method is reported at both model sizes under a shared setting, so whether scale governs the sign of a method's effect remains open. Ragrer decoding is covered by one model and two benchmarks, and Gofabran decoding by one model and two benchmarks. The pooled comparison is therefore a reading of the available reports rather than a general verdict on either method.

The contribution is a bounded reliability position. It states where the reported evidence points in one direction, where it conflicts, and where the design cannot decide between scale and setting. It does not claim a general ranking of decoding methods, and it does not rerun any experiment.

## Related Work

Earlier work on this question falls into three groups, distinguished by where the intervention acts. Prompting-level add-ons change the input the model receives, while decoding-time methods change how output is generated. The decoding-time group divides further by the direction in which its reports describe the effect.

### 2.1 Prompting-level add-ons

Prompting-level add-ons leave the decoding procedure and the model weights untouched and alter the instruction or framing the model receives. They require no change to how the model generates text. Our pool includes one method of this kind, Kabaso prompting, covered by two reports. Both are zero-shot, so this group says nothing about how such add-ons behave under few-shot prompting or on other model sizes. The two reports also use different benchmarks. The Braliram 2023 study uses Mupadem-QA, which is also the benchmark of one Ragrer report, while the Lomakra 2023 study uses Vofal-Math, which no decoding report uses. Kabaso prompting is therefore only a partial match to the decoding reports. We keep this family as a reference arm. It shows what a method that does not touch decoding looks like under the same pooling procedure, and it gives a rough no-effect comparison for the two decoding methods rather than a like-for-like baseline.

### 2.2 Decoding-time methods reported to gain

A first group of decoding-time procedures acts during generation without changing the model weights. Ragrer decoding belongs to this family. Its two reports use Thipom-7B under zero-shot prompting, so the pool draws on a single model and a single setting. The reports cover two benchmarks, Mupadem-QA and Donar-Code, and they differ in seed count, with one seed in one report and five in the other. Those differences bear on how the pool should be read, and the Studies section below returns to them. Scale cannot be examined in this group, because neither report uses the larger model.

### 2.3 Decoding-time methods reported to lose accuracy

A second group of decoding-time procedures is represented here by Gofabran decoding. Both of its reports use Nimel-13B under few-shot prompting, so they share one model and one setting, and their agreement is partly a product of that shared design. The reports use two benchmarks, Donar-Code and Mupadem-QA, and the pool treats their agreement as consistency rather than as independent confirmation. Because this group sits on the larger model while the Ragrer group sits on the smaller one, any contrast between the two groups is confounded with scale and setting at once. The design cannot separate these factors, and the study overview and the Ablation Study section below set out the individual reports.

### 2.4 Study overview and setup

Table 1 summarises the five studies, with one row for each study and method. It gives the model, benchmark and setting, the setup counts, the baseline and method accuracies, and the accuracy difference with its 95% interval.

Table 1: Overview of the five studies and their reported results, one row per study and method, with setup columns and each accuracy difference written as estimate (lower to upper)

| Study | Model | Benchmark | Setting | Models compared (models) | Seeds (n) | Evaluation examples (n) | Method | Baseline accuracy (%) | Accuracy with method (%) | Accuracy difference (%), estimate (lower to upper) |
|---|---|---|---|---|---|---|---|---|---|---|
| Braliram 2023 | Thipom-7B | Mupadem-QA | zero-shot | 3 | 1 | 3050 | Ragrer decoding | 34.4 | 43.4 | 9.0 (7.3 to 10.8) |
| Braliram 2023 | Thipom-7B | Mupadem-QA | zero-shot | 3 | 1 | 3050 | Kabaso prompting | 42.5 | 42.4 | -0.1 (-1.9 to 1.6) |
| Lomakra 2023 | Thipom-7B | Vofal-Math | zero-shot | 5 | 5 | 750 | Kabaso prompting | 31.7 | 31.5 | -0.2 (-5.0 to 4.5) |
| Lofam 2025 | Nimel-13B | Donar-Code | few-shot | 8 | 3 | 3750 | Gofabran decoding | 46.6 | 44.5 | -2.1 (-3.7 to -0.5) |
| Femem 2023 | Thipom-7B | Donar-Code | zero-shot | 3 | 5 | 750 | Ragrer decoding | 55.9 | 62.2 | 6.3 (2.7 to 10.0) |
| Dukinal 2025 | Nimel-13B | Mupadem-QA | few-shot | 3 | 5 | 7400 | Gofabran decoding | 65.2 | 63.5 | -1.7 (-2.8 to -0.6) |

The Braliram 2023 study tested Kabaso prompting on Thipom-7B with the Mupadem-QA benchmark under zero-shot prompting, the same model, benchmark and setting as its Ragrer report. It reported no clear gain from Kabaso prompting. The Lofam 2025 study tested Gofabran decoding on Nimel-13B with the Donar-Code benchmark under few-shot prompting, using 3 seeds. It reported a drop with Gofabran decoding, from 46.6 % to 44.5 %, a difference of -2.1 % (95% CI -3.7 to -0.5).

The Ragrer reports and the Gofabran reports share no model-setting pair. Table 1 therefore cannot separate method from scale, and each row should be read as one study's result under its own conditions.

## Studies on Ragrer decoding

### Two reports of a Ragrer gain

The Femem 2023 study evaluates Ragrer decoding on Thipom-7B with the Donar-Code benchmark under zero-shot prompting. It compares 3 models over 5 seeds and scores 750 evaluation examples. The study reported a gain from Ragrer decoding, a difference of 6.3 % (95% CI 2.7 to 10.0), and its interval lies above zero.

The Braliram 2023 study evaluates the same method on Thipom-7B with the Mupadem-QA benchmark under zero-shot prompting. It compares 3 models and runs a single seed over 3050 evaluation examples. The study reported a gain from Ragrer decoding, with accuracy rising from 34.4 % to 43.4 %, a difference of 9.0 % (95% CI 7.3 to 10.8). Because it runs one seed, this report shows no seed-to-seed spread, and its interval should not be read as a measure of run-to-run variation. It is also the only study in the pool that reports Ragrer decoding and Kabaso prompting on the same model, benchmark and setting, which makes it the most direct comparison between the method and the reference arm.

Both gains come from the same 7B model under zero-shot prompting, so neither report shows how the gain behaves on the larger model. The two reports also differ in size: the Braliram estimate is 9.0 % and the Femem estimate is 6.3 %, so the magnitude of the Ragrer gain is not fixed across reports. The gain appears on both Mupadem-QA and Donar-Code, which is the only form of cross-benchmark replication these two reports offer.

### A prompting contrast

The Lomakra 2023 study evaluates Kabaso prompting on Thipom-7B with the Vofal-Math benchmark under zero-shot prompting. It compares 5 models over 5 seeds and 750 evaluation examples. The study reported no clear gain from Kabaso prompting, with accuracy moving from 31.7 % to 31.5 %, a difference of -0.2 % (95% CI -5.0 to 4.5). This result stands in contrast to the main Ragrer findings. The Ragrer reports show gains on Mupadem-QA and Donar-Code, while this reference arm shows no clear change on Vofal-Math, so the contrast involves both the method and the benchmark. The interval is wide and includes zero, so the study neither confirms nor rules out a small effect of prompting.

## Experiments

### Pooling reported differences

The experiments in this section summarise reported results. We rerun no study, and each pooled object combines two studies: the two Ragrer reports, the two Gofabran reports and the two Kabaso reports. For each method we apply inverse-variance pooling to the reported accuracy differences, so that each report contributes in proportion to its precision. The pooled values in Table 2 are the outputs of that summary, and we report them as they stand rather than deriving them again from the individual reports. Table 2 gives one row per method, with the pooled estimate, its interval and the heterogeneity measure I².

Table 2: Pooled mean gain by method from inverse-variance pooling of the reported accuracy differences, with heterogeneity

| Method (studies pooled) | Pooled mean gain (%), estimate (lower to upper) | Heterogeneity I² (%) |
|---|---|---|
| Ragrer decoding (2 studies) | 8.5 (6.9 to 10.1) | 41.5 |
| Gofabran decoding (2 studies) | -1.8 (-2.7 to -0.9) | 0.0 |
| Kabaso prompting (2 studies) | -0.1 (-1.8 to 1.5) | 0.0 |

The weighting uses each report's precision alone. It adds no term for differences in model, benchmark or setting, so the intervals in Table 2 describe these reports and should not be read as intervals for a general effect of either method. The pooled intervals therefore inherit whatever construction each study used, and the evaluation example counts range from 750 to 7400 across the studies.

### Pooled estimates by method

Ragrer decoding has a pooled mean gain of 8.5 % (6.9 to 10.1), with I² of 41.5 %. Its interval lies entirely above zero. The moderate I² shows that the two reports disagree in size. The two reports differ in benchmark and in seed count, one seed against five, and either difference could contribute to the disagreement; this paper cannot attribute it. The pooled estimate sits nearer to the 9.0 % of the single-seed Braliram report than to the 6.3 % of the Femem report, because the Braliram interval is narrower and so receives more weight. The pooled value therefore depends heavily on a report whose interval omits seed variation, and it should be read with that in mind.

Gofabran decoding has a pooled mean gain of -1.8 % (-2.7 to -0.9), with I² of 0.0 %. Its interval lies entirely below zero. An I² of 0.0 % indicates that the two reports are consistent with one another within this pool. Both reports share one model and one setting, so this consistency says little about generality.

Kabaso prompting has a pooled mean gain of -0.1 % (-1.8 to 1.5), with I² of 0.0 %. Its interval includes zero, so the pooled data show no clear change from baseline for this reference arm. Because its reports cover Mupadem-QA and Vofal-Math, the pool is only partly matched to the decoding reports, and it serves as a rough reference rather than a like-for-like control.

In the pooled data the two decoding methods move in opposite directions, with Ragrer decoding above zero and Gofabran decoding below it. Each pooled value rests on two reports, however, and the intervals describe those reports only. The opposite signs are confounded with model and setting, as the Related Work section shows, and the pooling cannot separate those factors.

## Ablation Study

### Sign agreement across the Gofabran reports

This section is not an ablation, because no component of either method is varied. It re-reads the two Gofabran reports in sequence and asks whether their signs agree across the benchmarks they cover.

The Dukinal 2025 study evaluates Gofabran decoding on Nimel-13B with the Mupadem-QA benchmark under few-shot prompting, using 5 seeds and 7400 evaluation examples. It reported a drop with Gofabran decoding, from 65.2 % to 63.5 %, a difference of -1.7 % (95% CI -2.8 to -0.6). The Lofam 2025 study, described above, follows on Nimel-13B with the Donar-Code benchmark under few-shot prompting, with 3 seeds and 3750 evaluation examples, and it likewise reported a drop with Gofabran decoding.

Read in sequence, the two reports agree in sign across Mupadem-QA and Donar-Code. This is a reading of existing reports rather than a new analysis. Two reports on two benchmarks cannot show that a decline is robust, so the agreement is consistent with a benchmark-independent effect but does not establish one.

### Limits of the check

The check holds model scale and setting fixed, because both Gofabran reports use Nimel-13B under few-shot prompting. It therefore cannot test whether the Gofabran result depends on model size, and it cannot show whether a similar result would appear on the smaller model.

The Ragrer reports hold the setting fixed at zero-shot on Thipom-7B. The sign difference between the two methods is therefore confounded with scale and setting at once. Separating these factors would require reports that pair each method with both model sizes under matched benchmarks and settings, and the five studies here do not provide that pairing.

## Conclusion

### Answer to the question

We asked whether the reported effects of Ragrer and Gofabran decoding hold across model scale and benchmark. For the five studies we pool, the answer is only partly. The pooled values are 8.5 % (6.9 to 10.1) for Ragrer decoding, -1.8 % (-2.7 to -0.9) for Gofabran decoding and -0.1 % (-1.8 to 1.5) for Kabaso prompting. Within each decoding method, the two reports agree in sign across the two benchmarks that method covers. Both Ragrer reports show gains, and both Gofabran reports show declines. This is consistent with benchmark robustness, but two reports per method is too few to establish it. Across model scale the question remains open, because neither decoding method is reported at both model sizes under a shared setting.

### Scope of the thesis

The thesis under test is that decoding methods show inconsistent effects, with Ragrer improving performance on smaller models but degrading it on larger ones. The first half fits the reports on Thipom-7B, where both Ragrer reports show gains. The second half is untested for Ragrer, because no Ragrer report uses Nimel-13B. The Gofabran reports pair the method only with the larger model, so they cannot show that Gofabran helps smaller models.

Our reliability position can be stated as a test. A scale-dependent sign claim for a method needs at least one report of that method at each model size, under a shared benchmark and setting. Neither method meets this test in the five studies, so the sign pattern cannot be attributed to scale. Matched reports of Ragrer decoding on Nimel-13B, or of Gofabran decoding on Thipom-7B, would test the claim directly. The conclusions are therefore limited to these five studies, and the scale claim remains unestablished.
