# Replicability and Retrieval Gains in Multi-Hop QA and Code Generation

## Abstract

Prompting and retrieval methods for language models are often adopted on the strength of a single reported gain, yet such gains are measured on particular benchmarks, in particular settings, and with varying numbers of runs and raters. This position paper asks how reliable reported gains are across benchmarks, and how difficult it is to replicate early findings. It reads four studies side by side: the Brastom 2021 study, the Vomobral 2025 study, the Bruke 2019 study and the Rokrar 2025 study. Their setups are tabulated together, and the two studies that report Kabaso prompting are pooled with inverse-variance weighting. The pooled mean gain for Kabaso prompting is 6.1%, with a 95% confidence interval of 4.7% to 7.6% and heterogeneity I² of 85.9%. The Vomobral 2025 study also reports a gain over baseline from Thoradram retrieval on the Donar-Code benchmark, and this is the only Thoradram estimate considered. The Vomobral 2025 study and the Rokrar 2025 study both re-ran the setup of the Bruke 2019 study and did not get its reported result. The paper takes the position that reported gains should be read per study and per named benchmark, that pooled support for each method is thin, and that claims about decoding methods remain untested here, because no decoding-method study is part of the evidence.

## Introduction

A team that has to choose a prompting or retrieval method for a language model usually starts from a single reported gain. The practical question is whether that gain will carry over to its own benchmark, its own model and its own evaluation budget. A gain measured on one benchmark, in one setting and in one study is a weak basis for that choice. The benchmark, the setting and the number of runs all affect how large a measured effect looks, and a reader rarely sees all three laid out together. This paper takes up that problem. It asks how reliable reported gains are for prompting and retrieval methods across different benchmarks, and how difficult it is to replicate early findings.

Few-shot prompting illustrates the problem in a small case. The Brastom 2021 study reports a gain from Thetran prompting on the Vofal-Math benchmark, using the Nimel-13B model in a few-shot setting. Thetran is a different method from Kabaso prompting, which is the method at the centre of the pooled analysis later in this paper. The Thetran result is useful here as a contrast. It shows what a single few-shot gain on one benchmark looks like, and it is the kind of evidence a practitioner might be tempted to generalise.

Retrieval is a second case. The Vomobral 2025 study evaluates Thoradram retrieval in a zero-shot setting, using the Thipom-7B model on the Donar-Code benchmark with 3700 evaluation examples. It reports a gain from Thoradram retrieval over its baseline. Retrieval for code generation is a separate setting from the prompting studies above, and one study of it is too little to show how stable the effect is across benchmarks and setups. The paper therefore treats that single estimate with its limits in view.

The paper makes a position claim with three parts. First, reported gains should be read per study and per named benchmark, with the setup stated alongside the result. Second, pooled support for a method is only as strong as the number and similarity of the studies pooled, and for Kabaso prompting that support is thin. Third, replication outcomes should be judged finding by finding, because a method can gain in one study while an earlier finding fails to reproduce in that same study. A narrower hypothesis follows from the first two parts: that the effectiveness of Thoradram retrieval in code generation is less stable than that of Kabaso prompting. The paper states this hypothesis as untested, since the evidence it reads cannot test it.

The scope is deliberately limited. The paper reads four studies: the Rokrar 2025, Brastom 2021, Bruke 2019 and Vomobral 2025 studies. Three methods appear, Kabaso, Thetran and Thoradram, and two benchmarks, Vofal-Math and Donar-Code. The position treats Donar-Code as a code generation benchmark, because that is the framing of the hypothesis, and the evidence here does not check that framing. The position also uses the wording few-shot multi-hop QA for the Kabaso result. No multi-hop QA benchmark is among those evaluated, so the wording is a framing of the main claim and is examined in the Kabaso section. The paper does not survey the wider literature.

The question also extends to decoding methods, for which early findings are often reported as not replicated in later studies. None of the studies read here evaluates a decoding method, so that part of the question is stated as untested and is not supported by the pooled evidence.

The remainder of the paper is organised as follows. The Thoradram retrieval section sets out the four study setups side by side and places the single Thoradram estimate in context. The section on the Bruke 2019 study examines the replication outcomes and the Kabaso gain reported in the Vomobral 2025 study. The Kabaso section pools the two Kabaso estimates, and the Conclusion states the position and its limits.

The contribution is a reasoned position on how reliable reported gains for prompting and retrieval methods are across different benchmarks, and how difficult it is to replicate early findings. The position rests on a side-by-side reading of four studies, with each study's setup stated alongside its results.

## Thoradram retrieval

This section describes Thoradram retrieval and the studies that evaluate it, and sets out what those studies can support. Table 1 places the setup of each study beside the others, so that differences in model, benchmark, setting and evaluation budget are visible before any effect is compared. Each row gives the effect that the study reports for one method, with its 95% confidence interval.

Table 1: Setup and results of each study and method, with the change over baseline and its 95% confidence interval

| Study | Method | Model | Benchmark | Setting | Runs per setting (n) | Human raters (annotators) | Evaluation examples (n) | Baseline accuracy (%) | Accuracy with method (%) | Accuracy change over baseline (%) | 95% CI lower bound (%) | 95% CI upper bound (%) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Brastom 2021 | Thetran prompting | Nimel-13B | Vofal-Math | few-shot | 1 | 7 | 2350 | 70.7 | 79.3 | 8.6 | 6.0 | 11.2 |
| Brastom 2021 | Kabaso prompting | Nimel-13B | Vofal-Math | few-shot | 1 | 7 | 2350 | 45.2 | 54.2 | 9.0 | 6.5 | 11.6 |
| Vomobral 2025 | Kabaso prompting | Thipom-7B | Donar-Code | zero-shot | 3 | 7 | 3700 | 37.7 | 42.5 | 4.8 | 3.0 | 6.5 |
| Vomobral 2025 | Thoradram retrieval | Thipom-7B | Donar-Code | zero-shot | 3 | 7 | 3700 | 35.3 | 44.5 | 9.2 | 7.4 | 11.0 |
| Bruke 2019 | not reported | Thipom-7B | Donar-Code | zero-shot | 3 | 7 | 2800 | not reported | not reported | not reported | not reported | not reported |
| Rokrar 2025 | not reported | Thipom-7B | Vofal-Math | zero-shot | 3 | 2 | 8600 | not reported | not reported | not reported | not reported | not reported |

Each row is one study and one method. Where a study reports two methods, its setup is repeated in both rows, so the Brastom 2021 study appears twice with the same model, benchmark, setting, run count, rater count and example count. The Bruke 2019 study and the Rokrar 2025 study have no method or effect entries in the table, and they appear only for their setups.

Every effect in Table 1 is a positive change over baseline. In each row, the change column equals the accuracy with the method minus the baseline. The two Kabaso rows come from different studies, and the Thoradram row comes from the Vomobral 2025 study, which also reports the Kabaso row in the table.

Design differences limit how far the rows can be compared. The Brastom 2021 study uses one run per setting, while the Vomobral 2025, Bruke 2019 and Rokrar 2025 studies use three. The Rokrar 2025 study uses two human raters, while the Brastom 2021, Vomobral 2025 and Bruke 2019 studies use seven. The Brastom 2021 study is also the only few-shot study in the table, and it uses a different model and benchmark from the Donar-Code studies, so its effects cannot be set directly against theirs.

### Prompting methods evaluated study by study

Prompting methods are usually evaluated study by study. Each study tests a method on its own benchmark and setting, and reports the gain as a difference from a baseline. This gives a clear effect for each setup, but it leaves open whether the same difference would hold on another benchmark, with another model, or with more runs. Studies of a given method rarely share a design that allows direct comparison, which makes a reported gain hard to carry over to a new benchmark. This paper takes each interval as reported. Intervals from studies with different run counts and rater counts are not treated as interchangeable, and Table 1 shows those differences side by side. The pooled reading of the Kabaso evidence is taken up in its own section.

### Retrieval-augmented methods for code benchmarks

Retrieval-augmented methods add retrieved material to the model's input before generation, and for code they are assessed on code benchmarks. Thoradram retrieval belongs to this group. The studies considered here contain one evaluation of it, the Vomobral 2025 study, which reports a gain over baseline in a zero-shot setting on Donar-Code. A single estimate says little about stability, and any claim about how consistent the effect is across studies rests on that one study. The position is that the effect may be less stable than the Kabaso evidence suggests. This is a hypothesis drawn from design differences and limited data, and it is not presented as a finding.

### What one Thoradram estimate can support

The table holds one estimate for Thoradram retrieval, from the Vomobral 2025 study, together with its 95% confidence interval. The interval describes the uncertainty around that one estimate under that study's setup, with three runs per setting, seven human raters and 3700 evaluation examples. It does not describe how the effect would vary across other studies.

A single estimate can show that one reported gain exists on the Donar-Code benchmark, in a zero-shot setting, with the Thipom-7B model. It cannot show that the gain holds on other benchmarks, in other settings, with other models, or in other research groups. Pooling does not help here either, because no second Thoradram study is available. The claim that the effect is less stable in code generation therefore remains a hypothesis for later work, and the evidence read here neither confirms nor rules it out.

The position also treats Donar-Code as a code generation benchmark, which is how the hypothesis frames the effect. The benchmark name alone does not establish that task type, and the evidence here does not check the framing. Any retrieval claim specific to code is conditional on that framing.

Taken together, the setups show why a gain for Thoradram retrieval should be read with its benchmark and setting attached, and why replication outcomes need the same attachments.

## Studies on the Bruke 2019 study

### The original setup and the re-runs

The Bruke 2019 study uses the Thipom-7B model on the Donar-Code benchmark in a zero-shot setting. Each setting is run three times, with seven human raters, over 2800 evaluation examples. These attributes form the basis of the comparison that follows. The Vomobral 2025 study shares the model, benchmark, setting, run count and rater count of the Bruke 2019 study, and it differs in its number of evaluation examples, 3700 against 2800.

A replication study re-runs an earlier study's setup and compares the outcome with its reported result. A re-run can fail for reasons inside the method, or for reasons in the setup, such as a different benchmark, rater count or model. Comparing setup attributes shows which of these explanations a given comparison can address. The two studies do not share an example count, so their comparison is not one on identical items, and any difference in outcome is read with that in mind.

Because the Vomobral 2025 study keeps every setup attribute of the Bruke 2019 study except its example count, it is the closest comparison available here. The Vomobral 2025 study re-ran the setup of the Bruke 2019 study and did not get its reported result.

### A Kabaso gain in the Vomobral 2025 study

The Vomobral 2025 study also reports a gain for Kabaso prompting on the same model, benchmark and setting as its re-run of the Bruke 2019 study. The baseline accuracy is 37.7%, the accuracy with the method is 42.5%, the change is 4.8%, and the 95% confidence interval runs from 3.0% to 6.5%. This result sits alongside the replication outcome in the same study. It is a contrast with that outcome, not a continuation of it.

A method can gain in one study while an earlier finding is judged separately in that same study. Reliability therefore has to be judged method by method and finding by finding, rather than study by study. A study that reports a gain for one method does not thereby settle whether an earlier finding will reproduce.

The Kabaso gain in the Vomobral 2025 study is a separate result from the replication outcome. It is pooled with the Brastom 2021 study in the next section, where the pooled estimate is read against the single-study values.

## Kabaso prompting: what the studies show

Two studies in the set report Kabaso prompting: the Brastom 2021 study and the Vomobral 2025 study. Their results are pooled in Table 2 using inverse-variance weighting.

Table 2: Pooled mean gain for Kabaso prompting from two studies, inverse-variance weighting

| Pooled object | Pooling method | Mean gain (%) | 95% CI lower bound (%) | 95% CI upper bound (%) | Heterogeneity I² (%) |
|---|---|---|---|---|---|
| Kabaso prompting, 2 studies | Inverse-variance weighting | 6.1 | 4.7 | 7.6 | 85.9 |

The pooled mean gain is 6.1%, with a 95% confidence interval of 4.7% to 7.6%, and the heterogeneity I² is 85.9%. The two studies differ in setting, few-shot and zero-shot, and in benchmark, Vofal-Math and Donar-Code, and the pooled value summarises both. It is a summary of two results, not a settled effect size. The pooling is used descriptively. It shows how far the Kabaso estimates spread across settings and benchmarks, rather than claiming one common effect.

The Brastom 2021 study reports a gain for Kabaso prompting in a few-shot setting on Vofal-Math, with a baseline accuracy of 45.2%, an accuracy with the method of 54.2%, a change of 9.0% and a 95% confidence interval of 6.5% to 11.6%.

The heterogeneity value of 85.9% indicates that the two estimates differ substantially. The position describes the Kabaso gains as positive in both available studies, which is a narrower statement than consistency across benchmarks. A pooled estimate from two studies cannot establish consistency across benchmarks, and the interval around it should be read with the heterogeneity value beside it. Because heterogeneity is this high, the pooled interval may understate how far the estimate could vary across benchmarks and settings.

The position also frames the Kabaso result as few-shot multi-hop QA. Only one of the two studies is few-shot, and the benchmark names alone do not establish a multi-hop task. The multi-hop wording therefore rests on a single few-shot study, and it is treated here as a framing to be tested rather than as a result.

### A replication failure read against the gains

The Rokrar 2025 study re-ran the setup of the Bruke 2019 study and did not get its reported result.

The Rokrar 2025 study runs on Vofal-Math in a zero-shot setting with the Thipom-7B model, with three runs per setting, two human raters and 8600 evaluation examples. Its benchmark and rater count differ from those of the Bruke 2019 study, which uses Donar-Code with seven raters. The re-run is therefore not a same-benchmark, same-rater replication. It is reported with those differences attached, and they are kept in view when its outcome is read. A failure under a different benchmark and rater count cannot be attributed to the method alone, and it cannot be attributed to the setup alone either.

The Vomobral 2025 study keeps the benchmark and rater count of the Bruke 2019 study and differs only in example count. The Rokrar 2025 study differs on both benchmark and rater count. The two studies therefore test the Bruke 2019 setup under different conditions, and they are not direct repeats of each other. Their results should be read together with that difference in mind.

The evidence base for this section is small. It consists of two studies for Kabaso prompting, one study for Thoradram retrieval and two re-runs of the Bruke 2019 study. Each reading in this section depends on that base. No decoding-method study is part of this paper's evidence.

## Conclusion

The position has three parts. Reported gains should be read per study and per named benchmark, with the setup stated alongside. Pooled support for a method is thin where few studies are pooled. Replication outcomes should be judged finding by finding rather than study by study.

For Kabaso prompting, both available studies report a gain. The pooled mean gain is 6.1%, with a 95% confidence interval of 4.7% to 7.6% and heterogeneity I² of 85.9%. The two estimates differ substantially, and they differ in setting and benchmark, so the pooled value is a summary rather than a settled effect. The main conclusion is therefore supported in a narrower form. Kabaso prompting shows gains in both studies available, and whether that holds consistently in few-shot multi-hop QA is a question for further studies.

For Thoradram retrieval, the position rests on one study on the Donar-Code benchmark. Pooling cannot test whether its effect is less stable in code generation, so that claim remains a hypothesis, to be examined in later work with more studies of the method.

Two later studies, Vomobral 2025 and Rokrar 2025, did not reproduce the result of the Bruke 2019 study. The Kabaso gain in the Vomobral 2025 study holds in its own setting, which shows that a method's gain and an earlier finding's reproduction can diverge within one study.

The claim that early findings on decoding methods are often not replicated is part of the main conclusion, but no decoding-method study is part of this paper's evidence. It is therefore stated as untested here.

Three conditions would make the position firmer. The first is more than one study per method. The second is the same benchmark and rater count across studies that compare a method. The third is full reporting of the original result whenever a re-run is made. Until these conditions are met, reported gains should be read per study, on the named benchmark, with pooled support for each method treated as thin and uneven.
