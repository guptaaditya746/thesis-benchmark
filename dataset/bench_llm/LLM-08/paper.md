# Conflicting Evidence on Prompting Methods in Fine-tuned and Few-shot Settings

## Abstract

Prompting methods are often presented as lightweight ways to improve a model without retraining it, yet reported results for the same method do not always agree. This paper asks whether the reported effect of a prompting method depends on the evaluation setting. We compare the reported results of five studies of Kabaso prompting, which cover two models, three benchmarks and three settings (zero-shot, few-shot and fine-tuned), and of one study of Ragrer decoding. We run no new experiment. The reported verdicts on Kabaso prompting conflict. The Stosa 2022 study reported a gain for Kabaso prompting in fine-tuned QA, on Thipom-7B and the Mupadem-QA benchmark, while other reports in the few-shot setting do not agree with it. We pool the five Kabaso estimates by inverse-variance weighting, which gives a descriptive mean gain of 5.9% (95% CI 5.3 to 6.6), with heterogeneity I² 94.9%. The interval is likely too narrow to represent the spread between studies, and the pooled mean mixes settings, so it does not settle reliability. The Ragrer decoding estimate is considered separately. Our reading is that the reported gain varies with setting, but the few-shot reports are split, so setting dependence is a hypothesis for controlled tests rather than an established finding.

## Introduction

The Stosa 2022 study reported a gain from Kabaso prompting on a question-answering benchmark in the fine-tuned setting. The Kretather 2023 study, which ran a few-shot evaluation on a math benchmark, reported no clear gain from Kabaso prompting. A method that helps in one evaluation setting may be adopted on the strength of that report and then fail to deliver the same benefit elsewhere.

The wider record is similarly mixed. A zero-shot study, the Lomakra 2023 study, reported no gain from Kabaso prompting. In the few-shot setting, the Kretather 2023 study reported no gain from the method. Separately, the Dedrola 2021 study, which ran a few-shot evaluation on the Donar-Code benchmark, reported a gain from Kabaso prompting.

This pattern raises a question about the reliability of prompting methods across evaluation settings. The question is narrower than whether prompting methods work in general; it asks whether a reported effect carries over from one setting to another. If the reported effect of a method changes with the setting, a single reported gain is a weak guide to how the method behaves elsewhere. We scope the question tightly. It concerns Kabaso prompting, for which five studies are available, covering two models, three benchmarks and three settings, and Ragrer decoding, for which a single study is available.

We address the question through an empirical comparison of the reported results rather than through new experiments. For Kabaso prompting we pool the five reported estimates by inverse-variance weighting. Weights follow each estimate's interval width, so the pooled figure reflects how precisely each report was stated rather than a simple count of studies. Because the five reports differ in setting, model and benchmark, we read the pooled value as a descriptive summary and report the heterogeneity alongside it. The single Ragrer decoding estimate is considered separately, since one study can neither be pooled nor checked for spread. Every quantity we use comes from the reported studies.

The paper proceeds as follows. Related Work groups earlier evaluations of prompting methods by approach. The case of Kabaso prompting sets out the five studies, and Evidence on Ragrer decoding does the same for the decoding study, together with the accuracy estimates. The Experiments section describes the models, benchmarks and settings. Limitations discusses what a comparison of reports drawn from different designs can and cannot support, and the closing section assesses the verdict on setting dependence.

The contribution of this study is an assessed answer to one question: the reliability of prompting methods across different evaluation settings. Concretely, it offers a pooled and heterogeneity-aware reading of the five Kabaso prompting reports, a separate reading of the single Ragrer decoding report, and an account of how far the reported evidence can support a claim of setting-dependent performance.

## Related Work

Prior evaluations of prompting methods can be grouped by approach into three clusters: few-shot evaluations of add-on prompting methods, zero-shot and fine-tuned evaluations of such methods, and decoding-level methods. Each cluster is described here by its approach and setup.

### 2.1 Few-shot evaluations of add-on prompting methods

Few-shot evaluations form the largest group of reports on add-on prompting methods. The Kretather 2023 study ran a few-shot evaluation of Kabaso prompting with the 13B model Nimel-13B on the Vofal-Math benchmark, and it reported no clear gain from the method over its baseline. Other few-shot studies use the same model but differ in benchmark: the Brastom 2021 study ran a few-shot evaluation with Nimel-13B on the same math benchmark, and the Dedrola 2021 study used Nimel-13B on the Donar-Code benchmark instead. Each of these studies fixes one model and one benchmark and reports its own baseline, so their verdicts cannot be read side by side without a common frame. The comparison in this paper keeps the design of each study visible, so that every verdict can be set against the benchmark and the design it came from.

### 2.2 Zero-shot and fine-tuned evaluations of prompting methods

Zero-shot and fine-tuned evaluations are represented more thinly. The Lomakra 2023 study evaluated Kabaso prompting in the zero-shot setting with the 7B model Thipom-7B on the Vofal-Math benchmark. The Stosa 2022 study evaluated the same method on fine-tuned Thipom-7B using the Mupadem-QA question-answering benchmark. Each of these settings rests on one study, so an effect of setting cannot be separated from effects of model and benchmark, which also differ between the two reports. The pooled Kabaso row covers all five studies, regardless of setting, and we label every setting that rests on a single study as such. Within this cluster the fine-tuned evidence is a single report: the Stosa 2022 study reported a gain from Kabaso prompting on the question-answering benchmark.

### 2.3 Decoding-level methods

Ragrer decoding belongs to the decoding family, which is distinct from the prompting family to which Kabaso prompting belongs. Ragrer decoding appears in one study only. A single study cannot supply a replication or a second evaluation setting, so no spread of results can be checked, and its estimate cannot be compared with a second report of the same method. For these reasons we do not pool the Ragrer estimate with the Kabaso prompting estimates. Pooling across the two families would mix a decoding effect with a prompting effect. The Ragrer evidence is therefore assessed on its own, alongside the prompting evidence rather than merged into it.

## The case of Kabaso prompting

### Runs per setting and study design

Five studies report results for Kabaso prompting, and they differ in how many runs they report per setting. Table 1 gives the count for each study. The Lomakra 2023 study reports 5 runs per setting, the Kretather 2023 study and the Dedrola 2021 study each report 3, and the Brastom 2021 and Stosa 2022 studies each report 1.

Table 1: Runs per setting in each study compared

| Item (unit) | Lomakra 2023 | Kretather 2023 | Brastom 2021 | Stosa 2022 | Dedrola 2021 |
|---|---|---|---|---|---|
| Runs per setting (n) | 5 | 3 | 1 | 1 | 3 |

The single-run designs have a direct consequence for interpretation. The Brastom 2021 and Stosa 2022 estimates have no repeat run, so neither report contains a within-study check on its own result. The Lomakra 2023 study is the only report in the set with 5 runs per setting. Differences in design go beyond run counts, and the next section sets out the remaining items. Estimates and intervals for each study are reported later in the Evidence section.

### The few-shot split on Vofal-Math

Kabaso prompting was evaluated in the few-shot setting on the Vofal-Math benchmark by two studies, and their verdicts differ. The Brastom 2021 study, which ran a few-shot evaluation with Nimel-13B on this benchmark, reported a gain for Kabaso prompting over its baseline. The Kretather 2023 study tested the same model, benchmark and setting and reported no clear gain, so the two verdicts conflict directly. On Vofal-Math, then, the few-shot evidence is split.

We treat the shared benchmark name as the only link between the three Vofal-Math reports. Whether prompt format and answer extraction matched across them is outside what this comparison can establish. The intervals reported for the two few-shot studies show the same split (see the accuracy estimates below). The Kretather 2023 interval includes zero, while the Brastom 2021 interval lies entirely above zero. This pattern fits setting dependence, but two studies on one benchmark cannot establish it. The two reports also differ in runs per setting (Table 1), in maximum context and in compute budget (Table 2, in the next section). The difference between their verdicts therefore cannot be attributed to the setting alone.

## Evidence on Ragrer decoding

### Study design

Table 2 sets out the design of the five studies in four respects: maximum context, compute budget, test set size and number of annotators. The designs differ widely across the five studies on all four items, so a verdict from one study cannot be matched to a verdict from another on design. We therefore read the verdicts as reports from different conditions rather than as repeated measurements of one condition. The annotator count is listed because each study reports one; we do not treat it as a driver of the verdicts.

Table 2: Design of the five studies compared (context, compute, test set and annotators)

| Design item (unit) | Lomakra 2023 | Kretather 2023 | Brastom 2021 | Stosa 2022 | Dedrola 2021 |
|---|---|---|---|---|---|
| Maximum context (tokens) | 32768 | 32768 | 2048 | 32768 | 2048 |
| Compute budget (GPU-h) | 190 | 762 | 852 | 724 | 560 |
| Test set size (n) | 750 | 6400 | 2350 | 6200 | 8850 |
| Annotators (annotators) | 2 | 6 | 7 | 6 | 3 |

Ragrer decoding appears in one study only, the Kretather 2023 study. A single study gives one estimate, so no pooling of Ragrer estimates is possible, and no spread can be estimated for it. The Ragrer estimate is therefore kept apart from the five Kabaso estimates.

### Accuracy estimates

Table 3 gives, for each study and method, the baseline accuracy, the accuracy with the method, and the accuracy difference with its 95% CI, written as estimate (lower to upper). The heterogeneity I² is given only for the pooled Kabaso row. The Ragrer decoding row is the single estimate for that method, and its finding is discussed in the Limitations section.

Table 3: Accuracy with and without each method in each study, the difference with its 95% CI, and the pooled Kabaso prompting estimate

| Method | Study | Baseline accuracy (%) | Accuracy with method (%) | Accuracy difference (%): estimate (lower to upper) | Heterogeneity I² (%) |
|---|---|---|---|---|---|
| Kabaso prompting | Lomakra 2023 | 31.7 | 31.5 | -0.2 (-5.0 to 4.5) | not reported |
| Ragrer decoding | Kretather 2023 | 62.7 | 68.6 | 5.9 (4.4 to 7.5) | not reported |
| Kabaso prompting | Brastom 2021 | 45.2 | 54.2 | 9.0 (6.5 to 11.6) | not reported |
| Kabaso prompting | Kretather 2023 | 77.6 | 78.0 | 0.4 (-1.1 to 1.9) | not reported |
| Kabaso prompting | Stosa 2022 | 32.5 | 40.7 | 8.2 (6.9 to 9.4) | not reported |
| Kabaso prompting | Dedrola 2021 | 69.7 | 76.4 | 6.7 (5.7 to 7.7) | not reported |
| Kabaso prompting | Pooled, five studies (inverse-variance) | not reported | not reported | 5.9 (5.3 to 6.6) | 94.9 |

The Kretather 2023 study appears in two rows of Table 3, one for the Ragrer decoding method and one for Kabaso prompting, and the baseline accuracies in those rows differ. Each row is read against its own accuracy with the method. The two rows are not merged, and their baselines are not compared with each other.

The Kabaso rows show two patterns. The intervals for the Lomakra 2023 study and the Kretather 2023 study include zero. The intervals for the Brastom 2021, Stosa 2022 and Dedrola 2021 studies lie above zero.

The pooled row gives a mean gain of 5.9% for Kabaso prompting, with a 95% CI of 5.3 to 6.6 and a heterogeneity I² of 94.9%. An I² of this size means that most of the variation among the five estimates reflects differences between the studies rather than sampling error alone. The pooled mean is therefore a summary of a wide spread, not a single effect. It also mixes the zero-shot, few-shot and fine-tuned settings, so it is not a setting-specific estimate and should not be read as the effect of Kabaso prompting in any one setting.

The pooled row is also descriptive in a further sense. Its five estimates come from different benchmarks, and their baselines differ widely, so the pooled mean has no single target quantity. The interval rests on inverse-variance weights alone, and we do not report a random-effects alternative. Given the heterogeneity, the interval is likely narrower than the spread among the studies would justify. It should be read as the reported value rather than as a precise bound.

## Experiments

### Baseline Models

We compare two method families. Ragrer decoding belongs to the decoding family, and Kabaso prompting belongs to the prompting family. Kabaso prompting is the method reported in five studies, and Ragrer decoding is reported in one. Beyond their families, this paper does not describe either method's mechanics; the comparison concerns the reported results only.

Two models appear across the studies. Nimel-13B appears in the Kretather 2023, Brastom 2021 and Dedrola 2021 studies, and Thipom-7B appears in the Lomakra 2023 and Stosa 2022 studies. Each model is therefore tied to a particular set of settings and benchmarks, and the model cannot be separated from the setting in the reported results.

In this paper the baseline is the model's score without the method, as each study reported it. Each study reports its own baseline, so baseline accuracies are read against the method score of the same study and are not compared across studies. No baseline details beyond those the studies report are used here.

### Experimental Setup

The five Kabaso studies span three settings. The zero-shot setting is represented by the Lomakra 2023 study. The few-shot setting is represented by the Kretather 2023, Brastom 2021 and Dedrola 2021 studies. The fine-tuned setting is represented by the Stosa 2022 study.

Three benchmarks are used. The Vofal-Math benchmark is used by the Lomakra 2023, Kretather 2023 and Brastom 2021 studies, the Donar-Code benchmark by the Dedrola 2021 study, and the Mupadem-QA benchmark by the Stosa 2022 study. We refer to Vofal-Math as a math benchmark, and the conclusion's arithmetic label refers to the same benchmark. We add no further detail on its content. Because the benchmark and model vary alongside the setting, the setup mixes model, benchmark and setting in one comparison.

For Kabaso prompting, the five reported differences are pooled by inverse-variance weighting, regardless of setting, model or benchmark. The pooled mean gain, its 95% CI and the heterogeneity I² are taken from the pooled row of Table 3 and are copied without recomputation. The Ragrer decoding estimate is not pooled.

The paper runs no experiment. All values come from the reported studies, and the comparison uses them as reported.

## Conclusion

We assessed the reported evidence on whether the reliability of prompting methods holds across evaluation settings. The comparison covers five reported estimates for Kabaso prompting, spanning zero-shot, few-shot and fine-tuned settings, and one reported estimate for Ragrer decoding, which we kept separate. The pooled Kabaso gain is positive, but its heterogeneity is large and its interval is descriptive, so the pooled mean alone does not settle reliability. A mean taken across settings says little about how the method behaves in any one of them. Settling the setting question would need repeated runs in each setting on a shared model and benchmark, with intervals reported for each run, so that setting can be separated from model and benchmark effects. Until such evidence exists, the reliability of Kabaso prompting across settings remains open.

## Limitations

The Kretather 2023 study reported a gain from Ragrer decoding. This is the only study of that method in our set, so the Ragrer result rests on a single report with no replication and no second setting. The result runs in the same direction as the gains reported for three of the Kabaso studies. If a second study reproduced it under a different setting, it would bear on the setting question for a method outside the prompting family, which this paper cannot test.

Our comparison draws on five studies of Kabaso prompting and one study of Ragrer decoding. All of them are reported results, and we re-ran none of them. Conclusions about the role of setting therefore depend on the reports as they stand. The set is not the output of a systematic search, and we cannot exclude further reports on either method.

The Brastom 2021 and Stosa 2022 studies each report one run per setting (Table 1), so their estimates carry no repeat-run check. Their intervals describe the reported comparisons but cannot show how stable a single run is.

The pooled heterogeneity is large. An I² of 94.9% means that the pooled mean of 5.9% hides a substantial disagreement among the five studies. The pooled figure should be read together with that spread, not as a stable effect that holds across settings. A random-effects analysis and a leave-one-study-out analysis are outside the reported values and are not offered here. They are the natural next checks on the pooled row.

The few-shot verdicts on Vofal-Math rest on two studies. The Dedrola 2021 study adds a third few-shot evaluation, on a different benchmark, Donar-Code, which does not bear directly on the Vofal-Math split. Settings are also represented unevenly, with one zero-shot study, one fine-tuned study and three few-shot studies, and each setting is paired with different models and benchmarks. Setting effects therefore cannot be separated from model and benchmark effects.

We describe Vofal-Math as a math benchmark in the Introduction and as arithmetic in the verdict. Beyond its name, we add no further detail on its content.

The 95% CIs are as each study reported them. We cannot check how the intervals were constructed, and the pooled interval inherits any limits of the individual intervals.

## Where the studies part

On the reported evidence, Kabaso prompting shows a gain in the fine-tuned QA setting but no gain in the few-shot arithmetic setting on Vofal-Math, which points to setting-dependent performance. The few-shot picture is split, however. Another few-shot report on the same model and benchmark reports a gain, so the arithmetic verdict is not uniform even within one setting. Setting dependence is therefore a hypothesis for controlled tests, not a settled finding.

The pooled gain across all five Kabaso estimates is positive but heterogeneous, so it cannot decide the matter on its own. A method's reported gain may depend on where it is tested, and a pooled mean across settings does not show which settings those are. The single Ragrer decoding estimate is assessed separately. It has no second setting against which to test the pattern, so it bears on the setting question only indirectly.

The reliability question is therefore open. The reported evidence points to setting as the next variable to test. A controlled comparison of Kabaso prompting across zero-shot, few-shot and fine-tuned settings, on a shared model and benchmark, with intervals reported for each run, would be the natural test of that variable.
