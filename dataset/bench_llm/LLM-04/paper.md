# Conflicting Evidence on Retrieval-Augmented Decoding

## Abstract

Retrieval and decoding methods are reported to change the accuracy of language models, and one method can be reported both with a gain and with no clear difference on the same benchmark. We pool five studies of one model, Thipom-7B, on three benchmarks: the Rokrar 2025 study, the Tekos 2025 study, the Grugofel 2025 study, the Vomobral 2025 study and the Mopel 2025 study. Three of these studies use zero-shot evaluation and two use few-shot evaluation. The Tekos 2025 study reports a gain from Thoradram retrieval on Mupadem-QA and a drop with Ragrer decoding. The Grugofel 2025 study reports no clear difference from baseline for Thoradram retrieval on Donar-Code under few-shot evaluation. Pooled inverse-variance estimates, as reported, are 2.1% (95% CI 1.5 to 2.7; I² 97.0%) for Thoradram retrieval across four studies and -3.7% (95% CI -4.9 to -2.5; I² 93.2%) for Ragrer decoding across two studies. Heterogeneity is very high in both pools, and the Thoradram average combines reports that range from no clear difference to clear gains, so neither pooled value describes a stable effect. Our claim is limited to these five studies on one model. Within them, the reported impact of Thoradram retrieval differs between zero-shot and few-shot runs on both benchmarks, a pattern that we describe but do not test.

## Thoradram retrieval: what the studies show

Two families of add-on methods are commonly examined as ways to improve the accuracy of language models. A retrieval method supplies additional material to the model at inference time. A decoding method leaves the input unchanged and changes how the model selects its output. The reports examined here each compare a method with a baseline score on one benchmark under one evaluation setting. Such a comparison is informative on its own, but a reader who asks whether a method reliably helps must combine several reports, each with its own design. A single reported gain is one measurement under one set of conditions, and it is easy to read more into it than it supports.

This paper examines five studies of one model, Thipom-7B, on three benchmarks: Vofal-Math, Mupadem-QA and Donar-Code. Three of the studies use zero-shot evaluation and two use few-shot evaluation, so the set covers both settings. Thoradram retrieval is assessed in four of the studies and Ragrer decoding in two. Each method is compared with a baseline score on the benchmark it is run on, which makes the reports directly comparable in form, even where their designs differ.

The clearest disagreement concerns Thoradram retrieval. The Tekos 2025 study, which uses zero-shot evaluation, reports a gain from Thoradram retrieval on Mupadem-QA, while the Mopel 2025 study reports no clear difference from baseline for the same method on that benchmark under few-shot evaluation. The Grugofel 2025 study evaluates Thipom-7B under few-shot evaluation on Donar-Code and reports no clear difference from the baseline score for Thoradram retrieval. Donar-Code shows a similar split, which we return to below.

The word conflict needs a precise sense here. A reported gain has an interval that lies above zero. A report of no clear difference has an interval that includes zero, so it does not show a gain at its own level of evidence. On Mupadem-QA, the Tekos interval lies above zero and the Mopel interval includes zero. The two reports therefore reach different conclusions about the same method on the same benchmark, and the difference lies in what each report can establish. We do not read a no-clear-difference report as evidence of a drop.

Pooled estimates are reported for both methods. For Thoradram retrieval, the inverse-variance estimate combines four studies whose reported changes run from no clear difference to clear gains. For Ragrer decoding, it combines two studies. In both pools the heterogeneity is very high. We therefore present the pooled values as summaries of the reports rather than as settled effects, and we give the study-level values the main weight in the discussion. A pooled estimate carries no information beyond the studies it combines, and it should be read with that limit in mind.

This paper therefore reads the five studies side by side and pools their reported values. It runs no new experiment, and its claims are limited to these studies, one model and three benchmarks. It makes no claim that the methods behave in the same way on other models or tasks. Keeping the scope narrow is deliberate: the argument depends on the same model and benchmarks being compared across studies, not on any claim about the methods in general. The aim is to show where the reported effects conflict and to ask whether evaluation setting may account for the difference.

This paper makes three points. First, the set contains a direct conflict on the impact of a retrieval method: one study reports a gain and another reports no clear difference for the same method on the same benchmark. Second, in both benchmark pairs the disagreeing reports were run under different evaluation settings, so setting is a candidate explanation. Third, the design features that differ across the studies are confounded with setting in this set, so reporting them alongside results is useful for any comparison.

The question we address is how stable the impact of retrieval and decoding methods is across evaluation settings. Thoradram retrieval has the most reports in this set, and its reports disagree. Each of these results is a single measurement under one set of conditions, which is why we read the studies together rather than one at a time.

## Ragrer decoding

This section describes the design of the studies on which the two methods are assessed. It sets out what each method's family implies for the comparison and presents the design features that differ across the five studies.

### 2.1 Thoradram retrieval within the set

Thoradram retrieval belongs to the retrieval family, which adds material to the model's input before it answers. Four studies assess it: the Tekos 2025, Vomobral 2025, Mopel 2025 and Grugofel 2025 studies. Each benchmark among these appears once under each setting. Mupadem-QA is covered by a zero-shot run in the Tekos study and a few-shot run in the Mopel study. Donar-Code is covered by a zero-shot run in the Vomobral study and a few-shot run in the Grugofel study. This arrangement holds the method and benchmark fixed within each pair and lets only the setting change, which is why these pairs are useful. The setting split is two against two, however, so the contrast rests on two pairs and cannot be separated from the other design features discussed in section 2.3. A report on one benchmark and one setting cannot show whether a change in sign belongs to the setting or to the benchmark.

### 2.2 Ragrer decoding within the set

Ragrer decoding belongs to the decoding family, which leaves the input unchanged and alters how the model selects its output. Two studies assess it: the Rokrar 2025 study on Vofal-Math and the Tekos 2025 study on Mupadem-QA. Both use zero-shot evaluation, so the role of evaluation setting cannot be examined for this method. Two studies on different benchmarks also cannot separate benchmark from design. The pooled estimate for Ragrer decoding combines these two reports. With two studies, an I² value is a weak summary of heterogeneity, and we give the two study-level estimates in Table 2 as the primary evidence. The pooled value is reported for completeness and is not interpreted further.

### 2.3 Design features of the studies

These studies differ in their design beyond evaluation setting. Each reports its own number of random seeds, its own number of human raters (annotators), its own maximum context length and its own number of test items. Table 1 lists these features for the five studies, in ascending order of test items, before any reported result is compared.

Table 1: Characteristics of the studies

| Study | Benchmark | Setting | Seeds (n) | Human raters (annotators) | Maximum context (tokens) | Test items (n) |
|---|---|---|---|---|---|---|
| the Tekos 2025 study | Mupadem-QA | zero-shot | 3 | 2 | 16384 | 2000 |
| the Vomobral 2025 study | Donar-Code | zero-shot | 3 | 7 | 2048 | 3700 |
| the Mopel 2025 study | Mupadem-QA | few-shot | 3 | 4 | 4096 | 7000 |
| the Rokrar 2025 study | Vofal-Math | zero-shot | 3 | 2 | 16384 | 8600 |
| the Grugofel 2025 study | Donar-Code | few-shot | 5 | 4 | 16384 | 8800 |

Seeds, human raters, maximum context and test items differ across the five studies. Seeds are three in four studies and five in the Grugofel study. Because the number of seeds differs, the interval reported for the Grugofel run may not be directly comparable with the others. This paper does not separate test-item sampling from seed variation in any of the intervals. The number of human raters is recorded here as a design feature, and this paper does not analyse what the raters contributed to each study.

Maximum context does not explain the pattern on its own. The 16384-token limit appears in both zero-shot and few-shot studies in this set, so context length by itself does not separate the two settings. It cannot be ruled out as a contributor to differences between individual studies. These design differences are not controlled for in the comparison made in this paper, so they remain candidate explanations for differing reports that this paper cannot rule out.

## The studies compared

All five studies evaluate Thipom-7B. Three use zero-shot evaluation: the Rokrar 2025 study, the Tekos 2025 study and the Vomobral 2025 study. The Grugofel 2025 study and the Mopel 2025 study use few-shot evaluation. Across the set the studies cover three benchmarks, Vofal-Math, Mupadem-QA and Donar-Code. We organise the comparison by benchmark, since that is the unit on which the same method can be compared across studies.

### Datasets

Vofal-Math is covered by one study. On this benchmark, the Rokrar 2025 study reports a drop with Ragrer decoding.

Mupadem-QA is covered by two studies. The Mopel 2025 study uses few-shot evaluation on this benchmark and, for Thoradram retrieval, reports no clear difference from baseline. The Tekos 2025 study uses zero-shot evaluation on the same benchmark. The Tekos 2025 study reports a drop with Ragrer decoding on this benchmark. On this benchmark, the Tekos 2025 study also reports a gain from Thoradram retrieval, a result that differs from the few-shot report on the same benchmark.

Donar-Code is covered by two studies. The Vomobral 2025 study and the Grugofel 2025 study both evaluate Thoradram retrieval on this benchmark, under zero-shot and few-shot evaluation respectively. Together with the Mupadem-QA pair, this makes the two benchmark pairs in the set the only places where the same method and benchmark are compared across evaluation settings. Holding the benchmark fixed in this way is what gives the pairs their value, even though the pairs are few.

## Where the studies part

On Donar-Code, the Grugofel 2025 study uses few-shot evaluation, while the Vomobral 2025 study reports a gain from Thoradram retrieval on the same benchmark under zero-shot evaluation. This pair differs in setting and, as Table 1 shows, in design features as well.

Taken together, the Thoradram studies line up with evaluation setting in both benchmark pairs, since in each pair the zero-shot and few-shot runs do not agree. We describe this pattern across four studies only. It is not a tested relationship, and four studies cannot establish one. This paper carries out no direct statistical test of the zero-shot and few-shot contrast on either benchmark, so the setting claim is descriptive.

Several limits follow from this set. Evaluation setting cannot be separated from the design features in Table 1, because the zero-shot and few-shot runs also differ in seeds, human raters, maximum context and test items. Each benchmark among the Thoradram studies appears once under each setting, so the benchmark alone does not account for the split, but this does not isolate the setting itself. For Ragrer decoding, both studies are zero-shot, so no contrast by setting can be drawn for this method at all.

Read against the central thesis, the set shows a direct conflict: one method on one benchmark has been reported both with a gain and with no clear difference from baseline. The conflict is established by the reports themselves. The explanation offered, that evaluation setting drives it, is a candidate that these reports allow us to raise but not to test. The pooled values in the next section do not settle this either, because they combine studies across settings and benchmarks.

## Experiments

Table 2 reports, for each study, the baseline accuracy, the accuracy with the method and the accuracy change, given as an estimate with its 95% confidence interval in parentheses. The accuracy change is the accuracy with the method minus the baseline accuracy, so it is expressed in percentage points. Pooled rows give the inverse-variance estimate for each method, with its heterogeneity I². Heterogeneity is reported for pooled rows only. The pooled rows carry no baseline or method accuracies.

Table 2: Results by study: accuracy

| Study | Method | Baseline accuracy (%) | Accuracy with method (%) | Accuracy change (%), estimate (95% CI) | Heterogeneity I² (%) |
|---|---|---|---|---|---|
| the Mopel 2025 study | Thoradram retrieval | 71.4 | 71.9 | 0.5 (-0.8 to 1.7) | not reported |
| the Rokrar 2025 study | Ragrer decoding | 35.4 | 33.3 | -2.1 (-3.6 to -0.7) | not reported |
| the Tekos 2025 study | Thoradram retrieval | 73.3 | 80.0 | 6.7 (4.6 to 8.8) | not reported |
| the Tekos 2025 study | Ragrer decoding | 38.1 | 31.0 | -7.1 (-9.2 to -5.0) | not reported |
| the Vomobral 2025 study | Thoradram retrieval | 35.3 | 44.5 | 9.2 (7.4 to 11.0) | not reported |
| the Grugofel 2025 study | Thoradram retrieval | 41.3 | 41.6 | 0.3 (-0.6 to 1.2) | not reported |
| Pooled, inverse-variance (4 studies) | Thoradram retrieval | not reported | not reported | 2.1 (1.5 to 2.7) | 97.0 |
| Pooled, inverse-variance (2 studies) | Ragrer decoding | not reported | not reported | -3.7 (-4.9 to -2.5) | 93.2 |

All four change estimates for Thoradram retrieval are positive, and both change estimates for Ragrer decoding are negative. Two of the four Thoradram intervals include zero. The other two Thoradram intervals, and both Ragrer intervals, lie entirely on one side of zero. Within each study row, the accuracy with the method is higher than the baseline for Thoradram retrieval and lower for Ragrer decoding, consistent with the sign of the change estimate.

The pooled estimate for Thoradram retrieval is 2.1% (95% CI 1.5 to 2.7) across four studies, with heterogeneity I² of 97.0%. The pooled estimate for Ragrer decoding is -3.7% (95% CI -4.9 to -2.5) across two studies, with heterogeneity I² of 93.2%. These are the inverse-variance values as reported here. They are not re-estimated with a different pooling model. An I² this high means that most of the variation between reports reflects differences between the studies rather than sampling error alone. For Thoradram retrieval, the pooled value averages reports that range from no clear difference to clear gains, so it describes an average and not a stable effect. For Ragrer decoding, both study-level estimates lie on the same side of zero, and the pooled value summarises two reports of different size. Because the heterogeneity is large, the pooled intervals describe the pooled reports only and should not be read as a complete account of uncertainty across studies.

The pooled values combine studies across evaluation settings and benchmarks, and in this paper they are not split by setting. They therefore cannot show whether the setting changes the effect. The table is read as a description of the five reported results, and the pooled values are reported only as the averages they are.

## Conclusion

The core conflict in this body of evidence is that one retrieval method, on one benchmark, has been reported both with a gain and with no clear difference from baseline. The question we asked is how stable the impact of retrieval and decoding methods is across evaluation settings. Within the five studies, the reported impact of Thoradram retrieval differs between zero-shot and few-shot runs on both benchmarks. Because the disagreeing reports were run under different settings, the conflict lies across settings rather than under matched conditions. Whether setting accounts for it is not tested here. Setting varies together with the design features in Table 1, and this paper carries out no direct test of the zero-shot and few-shot contrast.

The conclusions are limited. The evidence covers one model, Thipom-7B, three benchmarks and two evaluation settings. Four studies of Thoradram retrieval and two studies of Ragrer decoding make a small body of evidence. The pooled values carry heterogeneity of 97.0% and 93.2%, and the pooled Thoradram estimate spans reports from no clear difference to clear gains. The pooled values are reported as inverse-variance estimates and are not re-estimated with other pooling models. This paper is a position paper backed by pooled evidence. It runs no new experiment, and its claims are limited to these five studies.

We recommend that future reports of these methods state the design features listed in Table 1 and the evaluation setting, so that reported effects can be compared directly. Without those details, a reader cannot tell whether two reports of one method disagree or differ only in how they were run. We also suggest that a report of no clear difference state its interval alongside its estimate, so that readers can separate it from a report of a drop.
