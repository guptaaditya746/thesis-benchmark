# Disagreement in zero-shot and few-shot evaluations of Thetran prompting on Mupadem-QA

## Abstract

Prompting can raise the accuracy of large language models without retraining, yet its reported effects come from separate evaluation studies that differ in design. For Nodrana-70B on the Mupadem-QA benchmark, the reported effects of Thetran prompting disagree between a zero-shot study and a few-shot study, and no single report settles which reading is correct. We re-analyze five reported studies: three that evaluate Thetran prompting (the Mitra 2023 study, the Bramos 2024 study and the Rakes 2023 study) and three that evaluate Kabaso prompting as a reference (the Bramos 2024 study, the Dedrola 2021 study and the Brastom 2021 study). The Bramos 2024 study reports a gain from Thetran prompting on Mupadem-QA and also reports a gain from Kabaso prompting on the same model and benchmark. We tabulate the setup and the 95% confidence interval of each reported estimate and pool the estimates by inverse variance within each method, without running a new experiment. The pooled mean gain is 1.2% for Thetran prompting (95% CI 0.1 to 2.3, I² 83.8%) and 6.6% for Kabaso prompting (95% CI 5.8 to 7.5, I² 68.7%). The Kabaso value serves only as a reference scale. Because the Thetran estimates are highly heterogeneous, the pooled value does not resolve the disagreement. Our conclusions are limited to the reported models, benchmarks, run counts of one to five and test set sizes of 1800 to 8850.

## Introduction

Prompting is a low-cost way to change how a large language model answers questions on a benchmark. It alters what the model is given rather than its weights, so no retraining is needed. A reported prompting gain therefore bears on the choice of method for a given model and benchmark, and a difference of a few points can change that choice. The size, sign and interval of a reported effect deserve careful reading before they inform such a choice.

This study poses one precise question: does Thetran prompting raise the accuracy of Nodrana-70B on the Mupadem-QA benchmark, and do zero-shot and few-shot evaluations agree on the answer? Zero-shot evaluation gives the model no worked examples, while few-shot evaluation places a small number of them in the prompt. The two settings probe the same model and benchmark, yet they differ in how much context the model receives, so their results could in principle diverge.

Prompting effects are read across separate evaluation studies, and those studies differ in design. Each one chooses its own shot setting, number of repeated runs and test set, and each reports its effect in its own terms. A reader who compares two such reports has to check whether they measure the same thing before comparing their results, since a mismatch in design can look like a mismatch in outcome. A point estimate and its interval say little on their own about the conditions that produced them.

The disagreement is direct. For the same model and benchmark, the reported effects of Thetran prompting differ between a zero-shot evaluation and a few-shot evaluation. Each study gives a single estimate with a 95% confidence interval, and neither report on its own settles which reading is correct. The question is therefore scoped to these models, this benchmark, these shot settings, and the run counts and test set sizes that the reports state.

We re-analyze five reported studies. Three evaluate Thetran prompting, three evaluate Kabaso prompting as a reference point, and one study covers both methods. For each study we tabulate its setup and its reported interval, then pool the reported estimates by inverse variance within each method. Kabaso prompting serves only as a common scale, since its studies use different models and benchmarks. The analysis involves no new experiment, and its conclusions are limited to the reported models and benchmarks, to run counts from one to five, and to test set sizes from 1800 to 8850. They make no general claim about prompting.

The paper makes two contributions. First, it locates the point at which the reported studies part on Mupadem-QA and sets out the design differences that separate them. Second, it tests what the reported estimates and intervals allow for the Thetran question, without a fresh evaluation. The question is tested against those numbers and is not settled by them.

## Related Work

Prior evaluations of these two prompting methods fall into three clusters by design: zero-shot evaluation of Thetran prompting, few-shot evaluation of Thetran prompting, and evaluations of Kabaso prompting that serve as a reference point. Each cluster is described here by its design only, so that the reader can see which comparisons are like for like.

### 2.1 Zero-shot evaluation of Thetran prompting

The Mitra 2023 study reported no gain from Thetran prompting on the target benchmark. It ran Nodrana-70B on Mupadem-QA with no worked examples in the prompt, repeated the setting over five runs, and gave a single estimate with a 95% confidence interval over a test set of 1800 items. Its design is close to the setting of interest, which makes it the natural anchor for the zero-shot side of the question.

The limitation of such a design is that one zero-shot setting cannot show whether a small effect or no effect is the better reading when the interval covers zero. The interval of the Mitra 2023 study runs from below zero to above it, so its small point estimate is compatible with both readings. A point estimate near zero reads differently depending on how far its interval extends in each direction. We therefore read this study beside the few-shot report on the same model and benchmark, and we read each interval rather than only its point estimate.

### 2.2 Few-shot evaluation of Thetran prompting

Two few-shot evaluations of Thetran prompting were run, each with worked examples placed in the prompt. The Bramos 2024 study evaluates Nodrana-70B on Mupadem-QA with a single run and a test set of 3400 items. The Rakes 2023 study evaluates a different model, Nimel-13B, on a different benchmark, Vofal-Math, with three runs and a test set of 6000 items. Both share the few-shot setting, which differs from the zero-shot design.

That shared setting still leaves the comparison fragile. A single-run report offers no direct view of run-to-run variation, and a different model and benchmark change the questions being answered, so direct comparison of the two few-shot reports is unreliable. We record the model, benchmark and run count for each study side by side in Table 1, and we pool only as far as the reported numbers allow.

### 2.3 Kabaso prompting as a reference

Evaluations of Kabaso prompting span three benchmarks and two models, and one of them, the Bramos 2024 study, is run on the target benchmark. Each of the three studies gives an estimate with a 95% confidence interval. Their intervals are therefore comparable in form to the Thetran intervals, if not in content.

These studies use different benchmarks from one another, and two of them use Nimel-13B, so they cannot serve as a like-for-like control for Thetran. Any comparison with a Thetran estimate confounds the method with the setting. Their value lies in providing a reference scale for a different prompting method, not a benchmark for Thetran on the target setup. We use the Kabaso pooled estimate only as that reference scale, and we report its heterogeneity alongside it, so that readers can see how far the Kabaso reports themselves disagree.

Table 1 places the setup and accuracy change of every study and method side by side, so that the Thetran reports can be read against the Kabaso reports on their own terms.

Table 1: Setup and accuracy change of each study and method, with 95% confidence intervals (one row per study and method)

| Study | Method | Model | Benchmark | Setting | Runs per setting (n) | Test set size (n) | Baseline accuracy (%) | Accuracy with method (%) | Accuracy change (%) | 95% CI lower bound (%) | 95% CI upper bound (%) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mitra 2023 study | Thetran prompting | Nodrana-70B | Mupadem-QA | zero-shot | 5 | 1800 | 53.6 | 54.0 | 0.4 | -2.0 | 2.8 |
| Bramos 2024 study | Thetran prompting | Nodrana-70B | Mupadem-QA | few-shot | 1 | 3400 | 39.8 | 44.1 | 4.3 | 2.3 | 6.4 |
| Rakes 2023 study | Thetran prompting | Nimel-13B | Vofal-Math | few-shot | 3 | 6000 | 45.0 | 44.8 | -0.2 | -1.8 | 1.3 |
| Bramos 2024 study | Kabaso prompting | Nodrana-70B | Mupadem-QA | few-shot | 1 | 3400 | 77.5 | 82.3 | 4.8 | 2.7 | 6.8 |
| Dedrola 2021 study | Kabaso prompting | Nimel-13B | Donar-Code | few-shot | 3 | 8850 | 69.7 | 76.4 | 6.7 | 5.7 | 7.7 |
| Brastom 2021 study | Kabaso prompting | Nimel-13B | Vofal-Math | few-shot | 1 | 2350 | 45.2 | 54.2 | 9.0 | 6.5 | 11.6 |

Table 2 gives the pooled values for each method. Each pooled row combines the three studies of that method by inverse variance. The pooled values are reported as given and are not recomputed in this paper.

Table 2: Inverse-variance mean gain for Thetran prompting and Kabaso prompting, each pooled over three studies

| Pooled method (number of studies) | Mean gain (%) | 95% CI lower bound (%) | 95% CI upper bound (%) | Heterogeneity I² (%) |
|---|---|---|---|---|
| Thetran prompting (3 studies) | 1.2 | 0.1 | 2.3 | 83.8 |
| Kabaso prompting (3 studies) | 6.6 | 5.8 | 7.5 | 68.7 |

The heterogeneity statistic is 83.8% for Thetran prompting and 68.7% for Kabaso prompting. Both values are high, so the three estimates within each method differ more than the width of a single interval would suggest. A pooled interval summarises these estimates, but it does not remove the disagreement among them. The pooled Thetran interval is therefore read as a summary of conflicting studies, not as evidence of a settled gain.

## Background

### Accuracy, shot settings and pooling

Accuracy is the percentage of test items that a model answers correctly. Each study compares accuracy with a method against a baseline, which is the score of the same model on the same benchmark without the method. The accuracy change is the difference between these two scores, so a positive value means that the method raised the score and a negative value means that it lowered it. All values in this paper are given in percent.

Zero-shot evaluation places no worked examples in the prompt, and the model answers from the question alone. Few-shot evaluation places a small number of worked examples in the prompt before the question. The two settings therefore differ in the context the model sees, and a method can behave differently across them.

A 95% confidence interval gives the range of values that is compatible with the reported estimate at that confidence level. When the interval includes zero, the estimate alone does not settle the direction of the effect. When the interval excludes zero, the estimate is distinguishable from no change at that level.

Inverse-variance pooling combines study estimates by weighting each one by the inverse of its variance, so that more precise estimates carry more weight. The pooled value is a weighted average and carries a single interval. That interval describes the average, not the spread among the individual studies, and it should be read together with the heterogeneity statistic. The heterogeneity statistic I² describes the share of the variation among study estimates that exceeds what sampling error alone would produce. High values mean that the estimates disagree more than their intervals suggest, and a single pooled value then averages over that disagreement rather than resolving it.

### Reference method in the reported studies

The Dedrola 2021 study reported a gain from Kabaso prompting. It is one of the three Kabaso reports in Table 1, and it enters the Kabaso pool together with the Bramos 2024 and Brastom 2021 studies. Its benchmark, Donar-Code, is not used by any Thetran study, so it lies outside the Thetran comparison altogether. Its estimate is read only as part of the reference scale described above.

## Kabaso prompting: what the studies show

### Kabaso Results Across Studies

The pooled mean gain for Kabaso prompting is 6.6% (95% CI 5.8 to 7.5), with heterogeneity I² of 68.7% (Table 2). The three Kabaso studies in Table 1 report individual accuracy changes of 4.8%, 6.7% and 9.0%. Each of their intervals lies entirely above zero, so all three place the change on the same side of zero. The spread among these three estimates is what the heterogeneity value summarises.

The three Kabaso studies use three different benchmarks, Mupadem-QA, Donar-Code and Vofal-Math, and two models, Nodrana-70B and Nimel-13B. The pooled value therefore places studies from different settings on one scale. Its role is to show how a reported gain for a different method looks under the same pooling procedure. It does not bear on the Thetran effect, and it cannot indicate how Kabaso would perform on the Thetran setup. We do not use it to judge Thetran prompting.

The Rakes 2023 study reported no gain from Thetran prompting on the Vofal-Math benchmark. Its accuracy change is -0.2% with a 95% confidence interval of -1.8 to 1.3, and that interval spans zero. The study is a Thetran report and is included in the Thetran pool. Because its model and benchmark both differ from the target setting, its result bears on the Thetran question on Mupadem-QA only indirectly.

## Thetran prompting in the studies

### Thetran Results Compared

Two Thetran rows on Mupadem-QA appear in Table 1: the Mitra 2023 study and the Bramos 2024 study. Their setups differ in shot setting and run count, so the two rows are compared with that difference in mind rather than as a matched pair. Table 1 gives their baselines, accuracies and intervals in full, and this section refers to them only where the comparison requires it.

The Bramos 2024 study also reports a gain from Kabaso prompting on the same model and benchmark, with an accuracy change of 4.8% (95% CI 2.7 to 6.8). Set against the Kabaso changes of the Dedrola 2021 study (6.7%) and the Brastom 2021 study (9.0%), this change lies below both. Those two studies use different models and benchmarks, so the comparison is descriptive only.

The Kabaso baseline of 77.5% and the Thetran baseline of 39.8% in the Bramos 2024 study differ widely. Both rows are reported for the same model, benchmark and test set size of 3400 items, and we take each row as reported. We do not infer a cause for the difference in baselines. A change measured from a higher baseline is not directly comparable with a change measured from a lower one, so the two gains within that study are not a like-for-like comparison. The Thetran-versus-baseline comparison from that study should be read with this caveat.

The two studies also differ in shot setting, zero-shot against few-shot, and in run count, five against one. These differences mean that the two intervals cannot be read as a direct test of a single question.

## What the studies show

### Main Findings and Contrast

The Bramos 2024 study reported a gain from Thetran prompting on Mupadem-QA. Its 95% confidence interval runs from 2.3 to 6.4, and the estimate rests on a single run over a test set of 3400 items. It is the only Thetran interval in Table 1 that excludes zero, so it carries much of the weight in the disagreement. Its single run offers no direct view of run-to-run variation, which is one reason to weigh it against the five-run zero-shot study.

The Brastom 2021 study reported a gain from Kabaso prompting, and its result serves as a contrast with the Thetran findings. Its accuracy change of 9.0% (95% CI 6.5 to 11.6) is the largest in Table 1 and lies well above the Thetran pooled mean of 1.2%. The contrast is descriptive. The Brastom 2021 study uses Nimel-13B and Vofal-Math, which match neither Mupadem-QA setting for Thetran, so it does not show that Kabaso prompting is generally superior to Thetran prompting. It shows only the size of a reported gain under a different method, model and benchmark.

## Conclusion

The re-analysis supports three points. First, the pooled mean gain for Thetran prompting is 1.2% with a 95% confidence interval of 0.1 to 2.3, but its heterogeneity is high at I² 83.8%. The pooled value therefore summarises conflicting estimates rather than resolving them. Second, the disagreement on Mupadem-QA remains open on the reported evidence. Third, the Kabaso pooled value of 6.6% (95% CI 5.8 to 7.5) serves only as a reference scale and does not measure the Thetran effect.

The question posed in the introduction is tested against the reported numbers but is not settled by them. What the paper contributes is the location of the conflict and the design differences that separate the studies reporting it.

Settling the Thetran question would require repeated runs in both shot settings on the same model and benchmark, with the test set reported for each run. Such a design would allow the shot setting to be separated from the run count and the test set size, which the reported studies, differing in all three respects at once, cannot separate.

## Limitations

The analysis depends entirely on five published summary results. We have no access to run-level, item-level or prompt-level records, so the pooled values can be read only at the level of the reported summaries.

Each interval is used as its source study reports it, and this paper does not recompute any of them. The construction of each interval therefore follows its source study. Single-run estimates offer no direct view of run-to-run variation, so their intervals cannot be checked for that source of variation.

The run counts differ across the reported studies. The Mitra 2023 study has 5 runs per setting. The Rakes 2023 study has 3 runs. The Dedrola 2021 study has 3 runs. The Bramos 2024 study has 1 run. The Brastom 2021 study has 1 run. Single runs give no within-study variability, so the single-run estimates carry less information about run-to-run stability than the multi-run estimates.

Test set sizes range from 1800 to 8850 items. Intervals are therefore not comparable across studies by size alone, because a wider interval can come from a smaller test set as readily as from a noisier method.

The pooled Thetran estimate combines a zero-shot study with two few-shot studies, and it draws on two benchmarks, Mupadem-QA and Vofal-Math. The pooled Kabaso estimate combines three benchmarks and two models. Both pooled values therefore mix shot settings, models and benchmarks, and neither describes a single setting.

Heterogeneity is high, with I² of 83.8% for Thetran prompting and 68.7% for Kabaso prompting. A single pooled interval does not convey how far apart the studies are, so the pooled values should not be read as settled effect sizes. This paper does not report alternative pooling choices or the effect of dropping individual studies, so the robustness of the pooled values to those choices is not assessed here.

The conclusions are bounded by the reported models, benchmarks, run counts and test set sizes. They make no claim about prompting in general.

## Where the studies part

The studies part on one question. There is a direct conflict in the reported effectiveness of Thetran prompting on Mupadem-QA, with one study reporting no gain and another reporting a gain. The Mitra 2023 study reported no gain from Thetran prompting, with an accuracy change of 0.4% and a 95% confidence interval of -2.0 to 2.8. The Bramos 2024 study, the few-shot report on the same model and benchmark, has an accuracy change of 4.3% and a 95% confidence interval of 2.3 to 6.4.

Both studies evaluate Nodrana-70B on Mupadem-QA.

The two Mupadem-QA rows are the only Thetran results that match the model and benchmark of the question, so the conflict is read from them. The pooled Thetran value of 1.2% combines all three Thetran studies and is reported as a summary, to be read against those two rows rather than in place of them. The conflict is therefore left open rather than resolved. The pooled value does not settle it, and the Kabaso reference scale does not bear on it directly.
