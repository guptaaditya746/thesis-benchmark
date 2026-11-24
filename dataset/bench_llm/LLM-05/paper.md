# Zero-Shot Prompting in Code and Math: A Replication Analysis

## Abstract

Zero-shot prompting is often reported to improve language model performance on code generation and arithmetic reasoning, but such reports usually cover one model, one benchmark and one setting. We ask how reproducible zero-shot prompting results are in these tasks, using Kabaso prompting as the test method. We pool six reported studies of Kabaso prompting that use three models (Nimel-13B, Nodrana-70B and Thipom-7B) and three benchmarks (Donar-Code, Mupadem-QA and Vofal-Math), without running any new experiment. The Dedrola 2021 study re-ran the setup of the Netras 2020 study and did not obtain the result that the Netras 2020 study reports, and the Grodrokris 2021 study is also reported as a failed replication of the Netras 2020 study. Across the four studies with effect values, the inverse-variance mean gain is 5.3% (95% CI 4.5 to 6.1), with heterogeneity I² of 94.8%. This mean combines two few-shot studies, which report gains, with two zero-shot studies, which report no clear difference from baseline. It is therefore a descriptive summary and not a zero-shot estimate. We present the pattern as an observation and not as a cause. Sensitivity to model size and task complexity is a hypothesis that these six studies cannot test.

## Introduction

Reports of zero-shot prompting gains are common in code generation and arithmetic reasoning, yet most of them rest on one model, one benchmark and one setting. Zero-shot prompting asks a language model to carry out a task without worked examples. Whether a reported zero-shot gain holds in these tasks is an open question. This paper examines six studies of one prompting method, Kabaso prompting. The six studies cover three models, Nimel-13B, Nodrana-70B and Thipom-7B, and three benchmarks, Donar-Code, Mupadem-QA and Vofal-Math. The evidence on zero-shot gains therefore rests on a small number of model-benchmark pairs.

Each of the six studies reports one model, one benchmark and one setting. A report of this kind shows that a gain occurred under one set of conditions. It does not show whether the gain would appear for a model of a different size or for a benchmark with different task demands. Replication is also sparse. Two studies in the pool re-run an earlier study's setup, and both are reported as failing to obtain the earlier result. With single-condition reports and so few re-runs, it is hard to judge how far reported gains carry over to other model-benchmark pairs.

The Dedrola 2021 study is the most direct point of comparison in the pool. It reports a gain from Kabaso prompting with Nimel-13B on Donar-Code, in a few-shot setting, and it also re-runs an earlier zero-shot setup. Other studies in the pool report no clear difference from the baseline score, a gain in a few-shot setting, or a failure to replicate. A single positive report therefore sits beside null and differently framed results, and the comparison is hard to read unless they are set together.

This paper therefore asks one question: how reproducible are zero-shot prompting results in code generation and arithmetic reasoning for Kabaso prompting? We address it by pooling the reported results of the six studies, with no new experiment. The scope is deliberately narrow. We do not run the models ourselves, and our conclusions apply only to the model-benchmark pairs and settings that the studies cover.

We pool the reported outcomes with inverse-variance weights. The four studies with effect values differ in setting, so the pooled mean is treated as a descriptive summary, and its heterogeneity is reported alongside it. Table 1 sets out each study's setup beside its effect. The Evidence section describes the replication outcomes, the Method section defines the setup and the pooling, the Results section gives the individual outcomes, and the Discussion and limitations section considers how far the pooled estimate and the replication evidence can be relied on.

The contribution is a narrow synthesis. It sets the reported zero-shot and few-shot results for Kabaso prompting side by side, shows how setup differences line up with those results, and states what these six studies cannot establish.

## Related Work

Prior work on zero-shot prompting for code and arithmetic can be grouped into three approaches. Each group is described here by its method only; the outcomes of the individual studies are stated in the Evidence and Results sections.

### Single-study reports of zero-shot gains

The first group consists of original reports that a zero-shot prompting method raises a model's score on one benchmark over its baseline. These reports compare the method against an unprompted baseline under a fixed evaluation protocol, and they are the usual basis for claims that a prompting technique helps on a given task. Each such report tests one model on one benchmark under one setup, and it has no independent check built into the same report. A reported gain may therefore not transfer to other model-benchmark pairs. We treat these reports as the units of our pool. For each one we record the model, benchmark, setting, number of raters, context window, number of examples, number of random seeds, and outcome, and we place these side by side so that differences in setup can be read against differences in outcome.

### Independent re-runs of earlier setups

The second group re-runs the setup of an earlier study and checks whether the originally reported result is obtained. Such re-runs are the most direct test of reproducibility, but they are few. A re-run may change the model, the benchmark, the evaluation setting or the protocol, so it does not always match the original study exactly. In one such case, the Grodrokris 2021 study used Nodrana-70B on Mupadem-QA. The Netras 2020 study used Nimel-13B on Donar-Code, so the two differ in both model and benchmark, and the Grodrokris study is reported as failing to replicate the Netras 2020 result for this reason among others. When a re-run changes several factors together, a failure cannot be attributed to a single one of them. We report the replication outcomes in our pool together with the setup differences shown in Table 1, and we do not treat them as causal tests of why a result failed to carry over.

### Zero-shot evaluations on smaller models

The third group evaluates zero-shot prompting on a single smaller model over fixed benchmarks. These evaluations are informative about one model size, but they usually do not compare against larger models or against few-shot settings. An outcome with little or no difference from baseline in such an evaluation cannot be separated from the choice of model or setting, since the same method might behave differently with a larger model or with examples included. Our pool places these evaluations beside few-shot results and beside a re-run on a larger model, so that the roles of model size and setting can be considered together. The Discussion states which factors are confounded with one another.

## Evidence on Kabaso prompting

### Source studies and the replication outcome

Kabaso prompting is a method of the prompting family. We use the name as the six studies apply it and add no mechanism beyond what they report. This paper does not give a prompt template, so the labels zero-shot and few-shot are those assigned by each study and are taken as stated. Each study is referred to by its name and year, and its model, benchmark and setting are taken as the study states them.

The Netras 2020 study evaluates Nimel-13B in a zero-shot setting on the Donar-Code benchmark. It used 3 human raters (annotators), a context window of 8192 tokens, 3550 evaluation examples and 5 random seeds.

The Dedrola 2021 study uses Nimel-13B on Donar-Code with 3 human raters (annotators), a context window of 2048 tokens, 8850 evaluation examples and 3 random seeds. It re-runs the setup of the Netras 2020 study and did not obtain the result that the Netras 2020 study reports. Table 1 classifies the Dedrola 2021 study as few-shot, although its re-run is of a zero-shot setup. We keep both labels as reported and do not reconcile them here. The two studies also differ in context window, 2048 tokens against 8192 tokens, and in evaluation examples and seeds. Each of these differences is a candidate factor in the replication outcome, and the Discussion returns to them.

## Method

### Experimental setup

This study is an empirical comparison of reported results. It pools earlier studies of one prompting method and runs no new experiment, so no model was prompted, scored or re-run by us. The analysis covers six studies of Kabaso prompting. Each study is identified by its name and year, and its model, benchmark and evaluation setting are taken as the study reports them.

The six studies are the Netras 2020 study (Nimel-13B, Donar-Code, zero-shot), the Dedrola 2021 study (Nimel-13B, Donar-Code, few-shot), the Grodrokris 2021 study (Nodrana-70B, Mupadem-QA, zero-shot), the Brastom 2021 study (Nimel-13B, Vofal-Math, few-shot), the Lomakra 2023 study (Thipom-7B, Vofal-Math, zero-shot) and the Braliram 2023 study (Thipom-7B, Mupadem-QA, zero-shot). Together they use three models and three benchmarks. Mupadem-QA is used by the Grodrokris 2021 and Braliram 2023 studies, and Vofal-Math by the Brastom 2021 and Lomakra 2023 studies. Donar-Code is used by the Netras 2020 and Dedrola 2021 studies.

For each study we extracted the number of human raters (annotators), the context window in tokens, the number of evaluation examples and the number of random seeds. The outcome measures are baseline accuracy, accuracy with the method, the accuracy change and its 95% confidence interval, all in percent. The role of the human raters in scoring is not described in this paper, so the rater counts are reported as setup attributes only. The derivation of each per-study interval is likewise not described here, and the intervals are taken as reported. Studies that used one seed and studies that used five may therefore differ in what their intervals capture.

Table 1 sets these attributes out with one row per study. The effect cells of the Netras 2020 and Grodrokris 2021 studies are marked as not reported, so these two studies contribute setup and replication information only.

Table 1: Overview of the studies and their results: setup, baseline and method accuracy, and the estimated change in accuracy with its 95% confidence interval for Kabaso prompting

| Study | Model | Benchmark | Setting | Human raters (annotators) | Context window (tokens) | Evaluation examples (n) | Random seeds (n) | Baseline accuracy (%) | Accuracy with method (%) | Accuracy change (%) | 95% CI lower bound (%) | 95% CI upper bound (%) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Netras 2020 | Nimel-13B | Donar-Code | zero-shot | 3 | 8192 | 3550 | 5 | not reported | not reported | not reported | not reported | not reported |
| Dedrola 2021 | Nimel-13B | Donar-Code | few-shot | 3 | 2048 | 8850 | 3 | 69.7 | 76.4 | 6.7 | 5.7 | 7.7 |
| Grodrokris 2021 | Nodrana-70B | Mupadem-QA | zero-shot | 3 | 16384 | 750 | 1 | not reported | not reported | not reported | not reported | not reported |
| Brastom 2021 | Nimel-13B | Vofal-Math | few-shot | 7 | 2048 | 2350 | 1 | 45.2 | 54.2 | 9.0 | 6.5 | 11.6 |
| Lomakra 2023 | Thipom-7B | Vofal-Math | zero-shot | 2 | 32768 | 750 | 5 | 31.7 | 31.5 | -0.2 | -5.0 | 4.5 |
| Braliram 2023 | Thipom-7B | Mupadem-QA | zero-shot | 6 | 8192 | 3050 | 1 | 42.5 | 42.4 | -0.1 | -1.9 | 1.6 |

The mean gain for Kabaso prompting is an inverse-variance pooled estimate over the four studies that report an effect, and its heterogeneity is reported as I². The pooled values are taken as reported and are not recomputed here. The pool mixes zero-shot and few-shot studies, and no pooled estimate by setting is reported, so none is given. This paper does not describe a systematic search or an explicit inclusion rule for the six studies. The consequences for representativeness are taken up in the Discussion.

## Results

### Study-level effects

Table 1 gives the setup and effect of each study, and we refer to it rather than repeating every value in the text. Four studies report effect values for Kabaso prompting. The two few-shot studies with effect values report gains, and the two zero-shot studies with effect values report no clear difference from baseline.

The Lomakra 2023 study, a zero-shot evaluation with Thipom-7B on Vofal-Math, reports no clear difference from the baseline for Kabaso prompting, with an accuracy change of -0.2% and a 95% confidence interval of -5.0 to 4.5%. The Braliram 2023 study also evaluates Thipom-7B in a zero-shot setting, on Mupadem-QA, and it reports no clear difference from baseline, with an accuracy change of -0.1% and a 95% confidence interval of -1.9 to 1.6%.

The Dedrola 2021 study, introduced above, reports a gain from Kabaso prompting of 6.7% with a 95% confidence interval of 5.7 to 7.7%. Among the zero-shot studies with effect values, the changes are close to zero and their intervals include zero, while the few-shot Dedrola result lies clearly above zero.

### Pooled effect

The pooled estimate rests on four studies with effect values, two few-shot and two zero-shot. The pooled mean gain, its confidence interval and its heterogeneity are given in Table 2 in the Discussion and are not repeated here. The two zero-shot studies sit at the null, and the gains appear only in the two few-shot studies. This pattern is an observation about these six studies and not a demonstrated cause. The data do not separate the gain from setting, model or benchmark, because these three factors vary together across the four studies with effect values. The pooled mean therefore describes an average across these differences and not a single effect that any one study measured.

## Discussion and limitations

### Pooled estimate and heterogeneity

Table 2 gives the inverse-variance mean gain for Kabaso prompting across the four studies with effect values, with its 95% confidence interval and heterogeneity.

Table 2: Inverse-variance mean gain for Kabaso prompting across four studies, with its 95% confidence interval and heterogeneity

| Pooled object | Mean gain estimate (%) | 95% CI lower bound (%) | 95% CI upper bound (%) | Heterogeneity I² (%) |
|---|---|---|---|---|
| Kabaso prompting, four studies | 5.3 | 4.5 | 6.1 | 94.8 |

The confidence interval around the pooled mean is narrow. A narrow interval around a pooled mean does not show that the studies agree. The heterogeneity of 94.8% indicates that most of the variation among the study estimates lies between studies, and it is large relative to the precision of each individual interval. Inverse-variance weights give more influence to studies with narrower reported intervals, so the pooled value leans toward the most precise estimates in the pool. The mean therefore summarises two groups with different outcomes. It should not be read as a typical effect of Kabaso prompting in zero-shot use, and no zero-shot pooled estimate is reported in this paper.

### Contrast between few-shot gains and zero-shot null results

The Brastom 2021 study reports a gain from Kabaso prompting of 9.0% with a 95% confidence interval of 6.5 to 11.6%. This is a few-shot gain with Nimel-13B on Vofal-Math, and it is set against one of the main findings of the pool. The Lomakra 2023 study uses the same benchmark, Vofal-Math, in a zero-shot setting with Thipom-7B, and it reports no clear difference from baseline. The contrast is the sharpest pattern in the pool. It compares different models, different settings, different numbers of human raters and different context windows, so it does not isolate any one factor.

### Confounding of model size, benchmark and setting

The gains come from Nimel-13B in few-shot settings, while the zero-shot results with effect values come from Thipom-7B. Model size and evaluation setting are therefore confounded in these six studies, and their separate contributions cannot be estimated. The one study that uses the larger model, Nodrana-70B, is a zero-shot study that reports no effect value, so it adds no comparison of model size within a fixed setting.

Benchmark is also confounded. The null results come from Vofal-Math and Mupadem-QA, while the few-shot gains come from Donar-Code and Vofal-Math. Vofal-Math therefore appears on both sides of the pattern, and the benchmark alone does not explain it.

The Netras 2020 and Dedrola 2021 studies share a model and benchmark but differ in context window, in evaluation examples and in seeds, and in their labelled setting. The replication outcome therefore cannot be attributed to any one of these differences. The context window is one candidate, and the data do not allow it to be tested against the others.

The hypothesis that the reproducibility of zero-shot prompting depends on model size and task complexity is consistent with these data. It cannot be tested with them, because the required comparisons, namely the same model across settings and the same setting across model sizes and benchmarks, do not occur within the six studies.

### Limitations of the pool

The studies differ widely in setup. They use between 2 and 7 human raters (annotators), context windows from 2048 to 32768 tokens, between 750 and 8850 evaluation examples, and between 1 and 5 random seeds. Three of the studies use a single random seed and therefore give no within-study variance estimate.

The six studies were not selected through a systematic search, and this paper does not describe an explicit inclusion rule. The pool may therefore not be representative of other studies of Kabaso prompting, and selection bias cannot be excluded. Only four studies report effect values, so the pooled estimate rests on a small number of estimates. The Grodrokris 2021 study differs from the Netras 2020 study in both model and benchmark, which limits how directly its outcome bears on that study.

The two zero-shot studies with effect values are null results on different model-benchmark pairs, and neither is presented as a re-run of an earlier zero-shot result. The evidence therefore cannot separate a zero-shot gain that does not reproduce from a gain that is absent for these pairs. This paper does not claim to distinguish the two readings. The Dedrola 2021 study is classified as few-shot although it re-runs a zero-shot setup, and this labelling is kept as reported. Finally, the pooled values are taken as reported and were not recomputed or checked here. Our claims apply only to the three models, three benchmarks and settings covered by the six studies.

## Conclusion

This paper asked how reproducible zero-shot prompting results are in code generation and arithmetic reasoning, using Kabaso prompting as the test method. Pooling six studies that use three models and three benchmarks, we obtain an inverse-variance mean gain of 5.3% with a 95% confidence interval of 4.5 to 6.1% and a heterogeneity I² of 94.8%. This mean combines few-shot gains with zero-shot null results and hides marked disagreement between studies. The Dedrola 2021 study did not obtain the result reported by the Netras 2020 study, and the Grodrokris 2021 study is also reported as a failed replication of it. Across these studies, zero-shot prompting results show marked variability, and the pattern suggests high sensitivity to model size and task complexity. These six studies cannot test that suggestion directly. Controlled comparisons that hold setting and benchmark fixed while varying model size would be needed to test it, and our conclusions apply only to the model-benchmark pairs and settings covered here.
