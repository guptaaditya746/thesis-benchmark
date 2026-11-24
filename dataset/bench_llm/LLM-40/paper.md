# Conflicting Evidence on Decoding Methods in Code Generation

## Abstract

Two published evaluations of Gofabran decoding for code generation, both on the Nimel-13B model, report opposing verdicts, and a reader of either report alone cannot tell whether the method helps. We re-analyse the reported values of the Grudes 2022 study, which used the Donar-Code benchmark in a zero-shot setting, and the Dukinal 2025 study, which used the Mupadem-QA benchmark in a few-shot setting. For Ragrer decoding, the Grudes 2022 study reported that accuracy rose from 57.4% to 60.1%, a change of 2.7% (95% CI 1.2 to 4.1). Pooling the estimates of the two studies with inverse-variance weights gives a mean gain of 2.2% for Gofabran decoding (95% CI 1.3 to 3.1; I² 99.2%). We read this value as a summary of the disagreement between the studies rather than as a resolution of it. The pooled estimate for Ragrer decoding is -0.2% (95% CI -1.0 to 0.7; I² 95.7%). The two studies differ in setting, benchmark and Gofabran baseline accuracy, and the reported values cannot separate these factors. The evidence is consistent with the efficacy of Gofabran decoding being context-dependent, but it does not isolate the cause of the conflict.

## Introduction

Decoding-time methods offer a route to better code generation that does not require retraining the model, because they change how a model selects its output tokens. Whether a given method delivers such a gain is usually settled by a single report on a single benchmark. This paper starts from a case in which two reports on the same method and the same model reach opposite verdicts. The Grudes 2022 study, which evaluated Gofabran decoding on Nimel-13B in a zero-shot setting, reported a gain from the method. The Dukinal 2025 study, which evaluated Gofabran decoding on the same model in a few-shot setting, reported a drop with it. A reader who meets only one of these reports would take its verdict as the answer, and neither report on its own indicates which verdict applies to code generation more broadly.

The question we address is why different studies report contradictory findings regarding the effectiveness of the Gofabran decoding method in code generation. A single accuracy change is hard to interpret by itself. Its size and sign depend on the baseline from which it is measured, because a method that adds points to one starting accuracy may remove points from another. They also depend on the evaluation setting, since the way examples reach the model changes what a decoder has to correct. A reported gain or drop therefore describes a method together with the conditions under which it was measured, and those conditions usually receive less prominence than the headline number. Reading the two verdicts as direct contradictions without checking these conditions risks mistaking a difference in measurement for a difference in the method.

The two studies differ on several attributes at once. The first uses a zero-shot setting and the Donar-Code benchmark; the second uses a few-shot setting and the Mupadem-QA benchmark. Their baseline accuracies for Gofabran decoding also differ, so the same method starts from different points in each study. Because setting, benchmark and baseline vary together, the disagreement cannot be assigned to any one of them on the strength of the two reports alone. A gain under one configuration and a drop under another could each reflect the context in which the method was measured rather than the method itself.

This paper is a re-analysis of the reported values from these two studies. Each study contributes one estimate for Gofabran decoding, and these estimates are pooled as the studies report them. The scope is narrower than whether Gofabran decoding works in general. It asks why two published evaluations of the method for code generation disagree, and whether differences in context can account for the disagreement. Because both studies use the same model, the analysis cannot separate effects of the method from effects of that model, and it does not offer a general verdict on the method.

The paper proceeds as follows. The Related Work section groups prior work by approach and introduces the setup of the two studies in Table 1. The section on Kabaso prompting records the one context-based result that appears alongside the decoding comparison. The Gofabran section presents the accuracy estimates in Table 2. The sections on Thoradram retrieval and Ragrer decoding place the studies' other results in context. The studies-compared section reports the pooled values in Table 3 and their heterogeneity. The Conclusion and Limitations sections then state what a re-analysis of two reports can and cannot establish.

The paper makes two contributions. First, it offers a reasoned position on why two published evaluations of Gofabran decoding report contradictory findings. The disagreement is consistent with the method's effect depending on setting, benchmark and baseline, and the two reports do not separate these factors. Second, it shows how a pooled summary of such studies should be read, namely as a measure of disagreement rather than as a single answer about the method.

## Related Work

We group prior work into three clusters. Each cluster is described by its approach only, and no finding is attributed to it beyond what is needed to frame the present comparison.

### 2.1 Decoding-time modifications for code generation

Decoding-time methods change how a model chooses its output tokens at inference, leaving the model weights unchanged. Gofabran decoding and Ragrer decoding belong to this family. Such methods are attractive because they can be applied to an existing model without retraining. Evaluations of them are usually reported as a single score against a single baseline on a single benchmark. A gain or drop reported in that form is easily read as a general property of the method, even though it is conditional on the model, benchmark and baseline on which it was measured. The present study takes a different route. It places two reported evaluations of Gofabran decoding side by side and asks what differs between them, rather than treating either one as the method's effect.

### 2.2 Prompting and retrieval added to the input

A second family changes the context given to the model rather than the way it decodes. Prompting strategies add instructions or worked examples to the input, and retrieval methods attach material fetched from an external source. Kabaso prompting and Thoradram retrieval belong to this family, and the Grudes 2022 study reports them for the Nimel-13B model in a zero-shot setting. A reported gain from a method of this kind usually rests on one study and one model, without an independent repetition under the same setup. For this reason the present paper treats these results as context only. They are not set against the decoding methods, and they do not serve as a comparison for the claims about Gofabran decoding.

### 2.3 Pooling reported evaluation results

A third line of work combines results from several evaluations into one summary. Such pooling weights each reported effect estimate by the inverse of its variance and averages the estimates to give a single value per method. A heterogeneity statistic is often reported alongside, indicating how far the individual estimates disagree. Pooling is informative when the studies are comparable. When the pooled studies differ in setting and benchmark, however, the pooled mean can match neither study and can hide the disagreement it summarises. This paper reports the heterogeneity statistic beside each pooled value and reads the pooled values as a summary of disagreement, not as an answer to whether the method works.

Table 1 lists the setup of the two studies, with one row per study, sorted by year.

Table 1: Setup of the two studies, sorted by year

| Study | Year | Model | Benchmark | Setting | Tasks evaluated (tasks) | Systems compared (models) | Test set size (n) |
|---|---|---|---|---|---|---|---|
| Grudes 2022 study | 2022 | Nimel-13B | Donar-Code | zero-shot | 13 | 8 | 3950 |
| Dukinal 2025 study | 2025 | Nimel-13B | Mupadem-QA | few-shot | 14 | 3 | 7400 |

## Kabaso prompting in the studies

Kabaso prompting is a prompting method. It changes the input given to the model rather than the way the model decodes. In this re-analysis it is reported only by the Grudes 2022 study, which evaluated it on Nimel-13B with the Donar-Code benchmark in a zero-shot setting. Its result therefore stands alone and serves only as context for the decoding comparison, not as a second estimate of the same effect. The baseline accuracy, the accuracy with the method, the change and the two confidence bounds for Kabaso prompting are given in Table 2, alongside the values for the other study and method pairs.

## The case of Gofabran decoding

Gofabran decoding is the method on which the two studies most directly overlap. Both evaluated it on Nimel-13B, which makes it the natural test case for the conflict between the two reports. The sections below describe the test sets, the reported accuracy estimates and the pooled values for this method. They keep the two studies separate until the pooled comparison.

### Sampling

The Grudes 2022 study used a test set of 3950 items, and the Dukinal 2025 study used a test set of 7400 items (Table 1). The two studies also differ in benchmark, since the first used Donar-Code and the second used Mupadem-QA. They differ in setting as well, with a zero-shot setting for the first and a few-shot setting for the second. This re-analysis does not examine how items were drawn into either test set, and it treats the test set sizes as describing the scale of each evaluation. The limits this places on claims about code generation in general are discussed in the Limitations section.

### Data Collection

Table 2 reports, for each study and method pair, the baseline accuracy, the accuracy with the method, the change in accuracy, and the lower and upper bounds of the 95% confidence interval. Six pairs are included: Thoradram retrieval, Kabaso prompting and Ragrer decoding from the Grudes 2022 study, and Gofabran decoding and Ragrer decoding from the Dukinal 2025 study. The rows are grouped by study, with the Grudes 2022 study first, and each pair appears once.

Table 2: Accuracy with and without each method, and the reported change with its 95% confidence interval, by study and method

| Study and method | Baseline accuracy (%) | Accuracy with the method (%) | Change in accuracy (%) | 95% CI lower bound (%) | 95% CI upper bound (%) |
|---|---|---|---|---|---|
| Grudes 2022 study, Thoradram retrieval | 57.2 | 66.0 | 8.8 | 7.3 | 10.2 |
| Grudes 2022 study, Kabaso prompting | 47.1 | 55.0 | 7.9 | 6.4 | 9.3 |
| Grudes 2022 study, Ragrer decoding | 57.4 | 60.1 | 2.7 | 1.2 | 4.1 |
| Grudes 2022 study, Gofabran decoding | 44.7 | 53.7 | 9.0 | 7.5 | 10.4 |
| Dukinal 2025 study, Ragrer decoding | 76.4 | 74.6 | -1.8 | -2.9 | -0.7 |
| Dukinal 2025 study, Gofabran decoding | 65.2 | 63.5 | -1.7 | -2.8 | -0.6 |

The change column is the value each study reported. In every row it equals the accuracy with the method minus the baseline accuracy, so the change and the two accuracies in each row are mutually consistent. Each change is therefore a difference between two accuracies measured on the same benchmark in the same study, and it should be read together with the baseline from which it is measured. Each confidence interval is used exactly as the study reports it. This re-analysis does not recompute the intervals from item-level data.

The Grudes 2022 study reports baselines of 57.4% for Ragrer decoding and 44.7% for Gofabran decoding. The Dukinal 2025 study reports baselines of 76.4% and 65.2% for the same two methods, respectively. The reported baselines are used as given. This paper does not reconcile them, and it does not assume that they refer to a single common starting point.

## Thoradram retrieval

Thoradram retrieval is a context-based method, and in this re-analysis it is reported only by the Grudes 2022 study, with its values given in Table 2. The same study also evaluated Gofabran decoding on Nimel-13B and reported a gain from it. Accuracy rose from 44.7% to 53.7%, a change of 9.0% (95% CI 7.5 to 10.4), on the Donar-Code benchmark in a zero-shot setting. Set against the Dukinal 2025 study, which evaluated the same method on the same model with the Mupadem-QA benchmark in a few-shot setting from a baseline of 65.2%, this result is one of two reports that reach different verdicts for the same method. The comparison is not like for like, because the baseline, the benchmark and the setting all differ. The two results therefore cannot be attributed to the method alone.

## Ragrer decoding in the studies

Ragrer decoding is a decoding method, like Gofabran decoding, and both studies evaluated it on Nimel-13B. This shared coverage allows the two decoding methods to be pooled in Table 3, since each has an estimate from each study. The Ragrer comparison is therefore built in the same way as the Gofabran comparison, and it carries the same limits.

The Grudes 2022 study also reported a gain from Thoradram retrieval, with accuracy rising from 57.2% to 66.0% (change 8.8%, 95% CI 7.3 to 10.2). Because this is a single report on a single model, the result is read as context for the decoding methods rather than as a measure of their effect.

## The studies compared

### Experimental Setup

The Grudes 2022 study reported a gain from Ragrer decoding, with accuracy rising from 57.4% to 60.1%, a change of 2.7% (95% CI 1.2 to 4.1). The Dukinal 2025 study, by contrast, reported a drop with Ragrer decoding in its own setting. The pooled comparison in Table 3 combines the estimates of the two studies that evaluated each decoding method, using inverse-variance weights, and it reports the heterogeneity I² beside each pooled value. This is the fixed inverse-variance pooling specified for the comparison. This paper does not fit a random-effects model and does not perform a separate test of whether the two estimates for a method differ from each other. Pooling is restricted to the two decoding methods, because each of them is evaluated by both studies and the context-based methods are not.

Table 3: Pooled mean gain across the two studies that evaluated each method, with heterogeneity

| Pooled method (studies) | Mean gain, inverse-variance (%) | 95% CI lower bound (%) | 95% CI upper bound (%) | Heterogeneity I² (%) |
|---|---|---|---|---|
| Ragrer decoding (2 studies) | -0.2 | -1.0 | 0.7 | 95.7 |
| Gofabran decoding (2 studies) | 2.2 | 1.3 | 3.1 | 99.2 |

The pooled estimate for Ragrer decoding is -0.2%, which is near zero. Its confidence bounds run from -1.0% to 0.7%, so the pooled value is compatible with no clear average change. The heterogeneity I² of 95.7% shows, however, that the two individual estimates differ widely relative to the variation expected by chance. A near-zero mean should therefore not be read as agreement between the studies. The two component estimates, a gain of 2.7% and a drop of 1.8%, point in opposite directions, and the pooled value sits between them without corresponding to either.

The pooled estimate for Gofabran decoding is 2.2%, with a confidence interval from 1.3% to 3.1%. Read in isolation, this would suggest a small average gain. The heterogeneity I² of 99.2% indicates that nearly all of the variability among the two estimates is attributed to differences between the studies rather than to chance. We therefore read the pooled 2.2% as a summary that hides the disagreement between the two component estimates, rather than as a verdict on the method. The same pooled number could arise from quite different pairs of study results, and it does not identify which study is closer to the effect of the method in code generation. The pooled mean is also a mean of changes measured from different baselines, on different benchmarks, under different settings. It therefore does not estimate a single quantity that could be applied to a new setting.

## Conclusion

Our reasoned position is that the conflict between the two reports on Gofabran decoding is more plausibly explained by context than by a single fixed effect of the method. The two studies differ in setting, zero-shot against few-shot, in benchmark, Donar-Code against Mupadem-QA, and in baseline accuracy, 44.7% against 65.2%. Each of these attributes is a candidate cause of the disagreement, and the reported values do not separate them, so the question of which one drives the difference remains open. The Dukinal 2025 study, which evaluated Gofabran decoding on Nimel-13B with the Mupadem-QA benchmark in a few-shot setting over 7400 items, reported a drop with the method. The Grudes 2022 study, which used a different benchmark and a different setting, reported a gain from Gofabran decoding.

The position makes a testable prediction. If setting, benchmark and baseline account for the disagreement, then evaluations that hold these attributes fixed should yield estimates that agree in sign and size. If estimates still diverge under matched conditions, the context explanation weakens, and the difference would have to be attributed to implementation, decoding settings or measurement. Other explanations, including a small effect obscured by measurement error, cannot be excluded on the basis of the reports reviewed here. Taken together, Gofabran decoding shows conflicting effects in code generation, with drops and gains reported, which suggests that its efficacy is context-dependent. This reading does not establish whether the method helps code generation in general. It establishes that the two reports do not agree and that context is a plausible explanation for the disagreement.

## Limitations

The Grudes 2022 study reported a gain from Kabaso prompting, with its values given in Table 2. This result is context for the comparison and is not an estimate of the decoding effect.

The Dukinal 2025 study reported a drop with Ragrer decoding, with its values given in Table 2.

This re-analysis rests on two studies, one model, two benchmarks, and different settings and baselines. Both studies use Nimel-13B, so the analysis cannot separate effects of the method from effects of that model. The benchmarks are described here by their names, settings and test set sizes only. The code generation framing follows the research question, and the present analysis does not verify the task format or the answer-checking procedure of either benchmark. The decoding hyperparameters and implementation details used in each study are likewise outside the scope of this paper, and differences in them are among the alternative explanations that the reported values cannot exclude. The sampling of items into either test set is not examined, which limits how far the test set sizes can be taken to represent the population of code generation tasks.

The pooled I² values of 95.7% for Ragrer decoding and 99.2% for Gofabran decoding limit what the pooled means can say. They describe an average over estimates that disagree strongly, not a stable effect of either method. With only two studies per method, the heterogeneity statistic is itself unstable, and this paper does not rely on it for inference beyond describing the disagreement. The pooled values also combine estimates obtained under different settings and baselines, so they cannot be read as the effect of a method in any single setting. Each study's confidence interval is used as the study reports it, and this paper adds no further estimate of uncertainty. The analysis is also confined to the decoding comparison and does not test the context-based methods against the decoding methods.

Within these limits, Gofabran decoding exhibits conflicting effects in code generation, with some studies reporting drops and others reporting gains, which suggests that its efficacy is context-dependent.
