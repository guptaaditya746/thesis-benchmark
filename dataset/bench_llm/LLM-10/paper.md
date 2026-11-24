# Retrieval and Prompting in Zero-shot: A Study on Nodrana-70B and Nimel-13B

## Abstract

Training-free prompting and retrieval add-ons are often offered as ways to raise the scores of large language models, but it is unclear whether their effects carry across model sizes when no worked examples are supplied at test time. We re-analyze five published studies: the Sitafur 2020 study, the Graso 2021 study, the Totin 2025 study, the Brastom 2021 study and the Dedrola 2021 study. Together they give six study-method comparisons on three models (Thipom-7B, Nimel-13B and Nodrana-70B) and two benchmarks (Vofal-Math and Donar-Code), spanning zero-shot and few-shot settings. No new experiment is run. In the zero-shot Sitafur 2020 study, carried out on Nimel-13B and Vofal-Math, the study reported a gain from Kabaso prompting and reported no gain from Thetran prompting. Inverse-variance pooling of the reported comparisons gives a mean gain of 7.3% for Kabaso prompting (95% CI 6.6 to 8.0; I² 41.7%) across three studies, and a mean gain of -0.2% for Thetran prompting (95% CI -1.1 to 0.7; I² 0.0%) across two studies. Both pooled figures mix settings and models, and each method has only one zero-shot comparison. The evidence therefore does not settle how these methods generalize across model sizes in zero-shot use.

## Introduction

Prompting and retrieval add-ons are a common way to raise the scores of large language models without retraining them. A prompt can be reworded, exemplars can be added to it, or external passages can be placed in the context before the model answers, and none of these steps changes the model's weights. Their appeal is practical, since they are inexpensive to try and can be applied to a model that is already deployed. Reported gains from such add-ons, however, are usually tied to one model and one setting at a time, which makes it hard to judge whether a method that helps in one place will help in another.

The practical question is whether these training-free effects carry across model sizes when no worked examples are supplied at test time. A method that appears useful in a few-shot setting may behave differently in zero-shot use, and its effect on a small model need not match its effect on a large one. We take a method's zero-shot behaviour to bear on generalization only when the same method is compared zero-shot at more than one model size. A zero-shot comparison at one size shows what happens at that size and nothing more.

The evidence available for three methods, Kabaso prompting, Thetran prompting and Thoradram retrieval, is spread over five published studies. These studies cover two benchmarks, one on arithmetic and one on code generation, and three models of different sizes. The settings are mixed, since some studies supply few-shot exemplars and others are zero-shot. The methods also do not map cleanly onto the models. Kabaso prompting appears only with a 13B-scale model, Thetran prompting appears with a 7B-scale model and a 13B-scale model, and Thoradram retrieval appears only with a 70B-scale model. Because each method is paired with different models, model size cannot be read directly from the results of any single method.

This paper re-analyzes the six study-method comparisons contained in these five studies. Where a method has several comparisons, we report the inverse-variance pooled estimate as the underlying analysis gives it, together with its interval and heterogeneity. The models and settings of every comparison remain visible throughout, so that a pooled figure is never read as a single effect that holds for all model sizes.

The scope is deliberately narrow. The paper runs no new experiment and trains or modifies no model. Its conclusions apply only to the models, benchmarks and settings present in the published studies. Where a conclusion rests on a single study, we say so explicitly, and we keep few-shot comparisons as context rather than counting them as zero-shot evidence.

The contribution is a careful assessment of one question: how well retrieval and prompting methods generalize across model sizes in zero-shot settings. It gathers the scattered comparisons for three methods, pools them where the models and settings allow, and states what the combined evidence supports for zero-shot use and what it leaves unresolved. Related Work describes the earlier evaluations and gives Table 1. The two method sections then summarize what the studies show for Kabaso and Thetran prompting, followed by the experimental results, the Discussion and the Conclusion.

## Related Work

Earlier evaluations of training-free add-ons for language models fall into three groups by approach. The studies in each group differ in how examples are supplied, which model they use and which benchmark they target, so each group is described below by its approach and setup. Table 1 gives the setup and effect of every comparison in the pooled evidence, so that the groups can be read against one another.

Table 1: Setup and effect of each study-method comparison in the pooled evidence

| Study | Method | Model | Benchmark | Setting | GPU time (GPU-h) | Random seeds (n) | Systems compared (models) | Human raters (annotators) | Test set size (n) | Baseline accuracy (%) | Accuracy with method (%) | Accuracy difference (%) | 95% CI lower bound (%) | 95% CI upper bound (%) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sitafur 2020 | Kabaso prompting | Nimel-13B | Vofal-Math | Zero-shot | 104 | 3 | 2 | 5 | 7400 | 81.6 | 89.2 | 7.6 | 6.6 | 8.6 |
| Sitafur 2020 | Thetran prompting | Nimel-13B | Vofal-Math | Zero-shot | 104 | 3 | 2 | 5 | 7400 | 36.7 | 36.4 | -0.3 | -1.3 | 0.7 |
| Graso 2021 | Thetran prompting | Thipom-7B | Vofal-Math | Few-shot | 458 | 1 | 7 | 4 | 2850 | 61.7 | 62.2 | 0.5 | -2.0 | 3.0 |
| Brastom 2021 | Kabaso prompting | Nimel-13B | Vofal-Math | Few-shot | 852 | 1 | 4 | 7 | 2350 | 45.2 | 54.2 | 9.0 | 6.5 | 11.6 |
| Dedrola 2021 | Kabaso prompting | Nimel-13B | Donar-Code | Few-shot | 560 | 3 | 3 | 3 | 8850 | 69.7 | 76.4 | 6.7 | 5.7 | 7.7 |
| Totin 2025 | Thoradram retrieval | Nodrana-70B | Donar-Code | Zero-shot | 276 | 5 | 8 | 6 | 5150 | 38.4 | 38.4 | 0.0 | -1.6 | 1.6 |

### Few-shot evaluations of prompting methods

A first group of earlier work tests prompting methods with few-shot examples included in the input at test time. These studies compare a prompting method against a baseline on an arithmetic benchmark or on a code generation benchmark. Each study in this group uses a single model, and the exemplars are part of the prompt, so the comparisons show how a method behaves when demonstrations are present. Their setup differs from zero-shot use, and this difference shapes how they can be read. In the present work they are kept under a separate setting label and serve as context for the pooled prompting estimates rather than as zero-shot evidence.

Three studies belong to this group. The Brastom 2021 study evaluated Kabaso prompting with Nimel-13B on the Vofal-Math benchmark in a few-shot setting. The Graso 2021 study evaluated Thetran prompting with Thipom-7B on the same arithmetic benchmark, also few-shot. The Dedrola 2021 study evaluated Kabaso prompting with Nimel-13B on the Donar-Code benchmark, again few-shot. Each is described here by its setup only, and its findings are stated later in this paper.

### Zero-shot evaluation of prompting methods on an arithmetic benchmark

A second group contains a zero-shot comparison of two prompting methods. The study uses one model of 13B scale and one arithmetic benchmark, and it reports a baseline accuracy and an accuracy with each method. This design makes it a useful reference point, but it also limits what it can show. A single model at a single size on a single benchmark cannot establish whether differences between two prompting methods hold at other model sizes or on other tasks. We therefore treat it as the only zero-shot evidence for both prompting methods at this scale. It is pooled with the few-shot comparisons under its own setting label, and its intervals are reported alongside the pooled estimates.

The Sitafur 2020 study is the zero-shot comparison in this group. It evaluated Kabaso prompting and Thetran prompting on Nimel-13B and the Vofal-Math benchmark, in the zero-shot setting. Its two method rows are listed in Table 1 with their own baselines, which are discussed in the Experimental Setup section. On the Thetran comparison, the Sitafur 2020 study reported no gain from Thetran prompting.

### Zero-shot evaluation of retrieval on code generation

A third group consists of a single zero-shot study of retrieval added to the prompt for code generation. Retrieved material is placed in the context before the model generates code, and the comparison is made against the same model without retrieval. The study uses one large model of about 70B scale and one code benchmark. Since only one such study exists, no comparison across model sizes is possible for retrieval in this setting, and the study cannot indicate whether retrieval would act differently on a smaller model. A single comparison of this kind also cannot by itself exclude effects of a size the study was not designed to detect, so any conclusion drawn from it must be stated with its scope attached. In the present work we keep this study as the only zero-shot retrieval evidence and report its conclusion together with the model, benchmark and setting it covers.

The Totin 2025 study is the study in this group. It evaluated Thoradram retrieval with Nodrana-70B on the Donar-Code benchmark in a zero-shot setting, and its setup and effect are given in Table 1.

## Kabaso prompting: what the studies show

### Kabaso prompting across three comparisons

The pooled Kabaso estimate in Table 2 is a mean gain of 7.3%, with a 95% CI of 6.6 to 8.0 and an I² of 41.7%. It is an inverse-variance pooling of three comparisons, all on Nimel-13B. Two are on the Vofal-Math benchmark, the Sitafur 2020 study and the Brastom 2021 study, and one is on the Donar-Code benchmark, the Dedrola 2021 study. One of the three is zero-shot, the Sitafur 2020 study, and the other two are few-shot. The I² value of 41.7% indicates some variation among the three comparisons, although with three comparisons the statistic is imprecise. Individual results are given in Table 1 and in the sections that follow.

The Graso 2021 study, a few-shot study on Thipom-7B, reported no clear difference from the baseline for Thetran prompting.

This section describes the evidence base for Kabaso prompting. It makes no claim about a size trend, because all three Kabaso comparisons use one model size. The pooled figure is therefore an average over comparisons on one model, spanning two settings and two benchmarks.

## Experimental results

### Experimental Setup

This paper is a re-analysis of published evaluation results, and no new runs are performed. The design covers five published studies that together give six study-method comparisons. The comparisons involve three models, Thipom-7B, Nimel-13B and Nodrana-70B, and two benchmarks, Vofal-Math and Donar-Code. Each comparison carries the zero-shot or few-shot setting label that its published study gives.

The setup columns of Table 1 (GPU time, random seeds, systems compared, human raters and test set size) describe the scale of each study and are reported for context. They are not used in the pooled estimates. The two Sitafur 2020 rows repeat the same setup values, because both come from one study.

Each comparison is read against its own baseline. For the two Sitafur 2020 rows, the baseline accuracies differ: 81.6% for the Kabaso row and 36.7% for the Thetran row. The two rows therefore cannot be placed on a common baseline, and each is interpreted only as the contrast in its own row. Because both rows are zero-shot and share their model, benchmark and test set size, this difference bears directly on how far the two zero-shot results can be compared.

Table 2 gives the pooled estimates for the two methods that have more than one comparison. Pooling is inverse-variance, and the pooled values are taken as reported in the underlying analysis. We copy these values and do not recompute them. Kabaso prompting is pooled over three comparisons and Thetran prompting over two. Thoradram retrieval has only one comparison, so it has no pooled row. Heterogeneity is reported as I², the share of the total variation among comparisons that is not due to sampling error.

The Kabaso pooled set mixes zero-shot and few-shot comparisons, and it spans two benchmarks. The Thetran pooled set mixes one few-shot comparison, from the Graso 2021 study on Thipom-7B, with one zero-shot comparison, from the Sitafur 2020 study on Nimel-13B. Both pooled figures are therefore reported with their mix attached. The zero-shot rows of Table 1 are the only zero-shot comparisons in the paper, and they are not pooled.

Table 2: Inverse-variance pooled mean gains and heterogeneity for each prompting method

| Pooled method (number of studies) | Mean gain estimate (%) | 95% CI lower bound (%) | 95% CI upper bound (%) | Heterogeneity I² (%) |
|---|---|---|---|---|
| Kabaso prompting (3 studies) | 7.3 | 6.6 | 8.0 | 41.7 |
| Thetran prompting (2 studies) | -0.2 | -1.1 | 0.7 | 0.0 |

## Discussion

### What the pooled estimates show

The Kabaso pooled estimate of 7.3% (95% CI 6.6 to 8.0) is a positive mean across three comparisons, and its interval lies entirely above zero. The I² of 41.7% indicates that the comparisons do not agree exactly. The single mean should therefore be read as an average over comparisons that differ in benchmark and setting, not as a value that holds in every case.

The Thetran pooled estimate of -0.2% (95% CI -1.1 to 0.7, I² 0.0%) is close to zero. Its interval contains zero, so the pooled comparisons are compatible with no gain as well as with a small effect in either direction. An I² of 0.0% based on two comparisons is a weak statement, and it does not show that the two comparisons agree in size.

A few-shot comparison on the code benchmark, the Dedrola 2021 study, also reported a gain from Kabaso prompting, so the Kabaso result is not confined to the arithmetic benchmark in this set of studies.

### The question and the evidence needed to answer it

The question is whether a training-free add-on that raises, or fails to raise, zero-shot scores at one model size does the same at other sizes. We treat evidence as bearing on this only when the same method is compared zero-shot at more than one model size, with its own baseline. A zero-shot comparison at one size shows what happens at that size and nothing more. Against this standard, the Kabaso pooled figure reflects a positive mean at one model size. It combines zero-shot and few-shot comparisons, so it does not on its own support a zero-shot generalization claim.

### Model size and setting

Kabaso prompting appears only with Nimel-13B, Thetran prompting appears with Thipom-7B and Nimel-13B, and Thoradram retrieval appears only with Nodrana-70B. Nimel-13B is the only model shared by more than one method. Because the methods do not share models in a consistent way, no size trend for a single method can be read from these comparisons.

The zero-shot evidence for each method is a single comparison. Zero-shot conclusions for Kabaso prompting, Thetran prompting and Thoradram retrieval therefore each rest on one comparison.

### Limits of the design

Several limits follow from the design. First, the analysis uses published comparisons, so baselines, benchmarks and scoring are those of each study and cannot be harmonized here. Second, the comparisons cover two benchmarks and three models, which is too few to separate model size from benchmark and setting. Third, only the Sitafur 2020 study and the Totin 2025 study are zero-shot, so the zero-shot conclusions in this paper depend on these two studies alone. Fourth, the I² values are computed from two or three comparisons and are imprecise.

### Retrieval in zero-shot code generation

The Totin 2025 study reports an accuracy difference of 0.0% for Thoradram retrieval, with a 95% CI of -1.6 to 1.6. The interval is compatible with differences of up to 1.6% in either direction, so it does not establish the absence of effects of that size. It covers one 70B-scale model, one code benchmark and one zero-shot comparison, and a null interval of this width cannot rule out small effects. This study is the only zero-shot retrieval evidence in the paper, so any conclusion about retrieval must carry its scope. The Totin 2025 study reported no gain from Thoradram retrieval on the zero-shot code benchmark with the 70B-scale model.

## Thetran prompting: what the studies show

### Thetran prompting across two comparisons

The Sitafur 2020 study reported a gain from Kabaso prompting in its zero-shot comparison, on the same model, benchmark and test set size as its Thetran comparison. The two zero-shot results from that study therefore differ in outcome, even though their setup is shared.

The pooled Thetran estimate in Table 2 is -0.2% (95% CI -1.1 to 0.7, I² 0.0%). It combines one few-shot comparison on Thipom-7B with one zero-shot comparison on Nimel-13B. The pooled figure is therefore not a zero-shot estimate, and it is reported here with that mix attached.

The zero-shot evidence for Thetran prompting comes from the Sitafur 2020 study alone. That study reported no gain from Thetran prompting, with an accuracy difference of -0.3% and a 95% CI of -1.3 to 0.7.

The zero-shot claim about Thetran prompting therefore rests on this one comparison at 13B scale. The evidence does not show whether the same result holds on a 7B-scale or a 70B-scale model, because no zero-shot Thetran comparison is available at those sizes.

## Conclusion

In the studies we re-analyze, Thoradram retrieval is ineffective in zero-shot code generation, while Thetran prompting shows no gain in zero-shot arithmetic. Each statement rests on one zero-shot comparison and should be read with that scope. The retrieval statement comes from the Totin 2025 study, which used Nodrana-70B on the Donar-Code benchmark, and its interval runs from -1.6 to 1.6%. The Thetran statement comes from the Sitafur 2020 study, which used Nimel-13B on the Vofal-Math benchmark, and its interval runs from -1.3 to 0.7%. Each interval is compatible with effects in both directions, so the statements describe what the single comparison reported rather than a proven absence of effect.

The identity of the method and the setting also matter. The Brastom 2021 study reported a gain from Kabaso prompting in a few-shot setting on the Vofal-Math benchmark. This is a contrast with the zero-shot findings above, since a training-free add-on can show a gain on the arithmetic benchmark in one setting while Thetran prompting does not in the zero-shot setting. Because the settings differ, the contrast is a reason to keep methods and settings separate in any general claim. It is a few-shot result and does not alter the zero-shot conclusions above.

The question of how these methods generalize across model sizes in zero-shot settings is not settled by these studies. Answering it would require the same method to be evaluated zero-shot on several model sizes, on comparable benchmarks, with the method and its baseline compared in each case. Until such comparisons exist, the zero-shot evidence for these three methods should be read as limited to the models and benchmarks reported here.
