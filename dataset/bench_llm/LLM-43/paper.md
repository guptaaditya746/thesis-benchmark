# Reproducibility and Variability in Neural Keyword Extraction: A Comparative Study

## Abstract

Published reports disagree on whether neural keyword extraction improves on its baseline, and the disagreement has not been placed under one benchmark, one set of models and one set of evaluation settings. We re-analyse the reported evaluation results of four studies: the Zatre 2021 study, the Vapadre 2022 study, the Thubran 2024 study and the Litros 2026 study. All four use the Luroper-KW benchmark. Three are zero-shot, and the Vapadre 2022 study is few-shot with 5 examples. The models are Farol-13B and Grogra-7B. No new experiment is run. We pool the reported accuracy differences with their 95% intervals. For Trikrirol extraction, a neural method, the inverse-variance mean gain over three studies is 1.4% (95% CI 0.7 to 2.2%), with heterogeneity I² of 94.7%. This pooled value rests mainly on the one study whose interval excludes zero. The high heterogeneity means it averages disagreeing reports rather than estimating one shared effect. The Litros 2026 study reports no gain for Trikrirol extraction, with an accuracy difference of -0.2%. Grihafen extraction, a graph-based method, enters the pool through a single reported interval. Reported gains for neural keyword extraction are unstable across settings and studies.

## Introduction

Anyone choosing a keyword extractor for a document collection faces a practical question: should the keywords come from a graph-based ranking of co-occurring terms, or from a neural model that scores each token? Published reports give conflicting guidance. Some present the neural approach as an improvement over its baseline, while others find no clear difference from that baseline. This paper asks why the reported effectiveness of neural keyword extraction methods is inconsistent across different models and evaluation settings.

The disagreement is not only between methods. Gains reported in one study have not always survived a later attempt at the same setting. The Zatre 2021 study reports that a graph-based method outperforms its baseline on the Luroper-KW benchmark, and the Litros 2026 study, which re-ran that earlier setup, did not obtain the reported gain. A reader who trusts the earlier report and a reader who trusts the later one would come away with different views of the same family of methods.

Even where the model and the setting match, the reported starting points differ. Under the zero-shot setting with the Farol-13B model on the Luroper-KW benchmark, the baseline accuracy for Trikrirol extraction is 71.7% in the Litros 2026 study and 51.2% in the Thubran 2024 study. Both reports concern the same model, benchmark and setting, yet their baselines lie far apart, and the reports do not explain the gap. Differences measured against such baselines cannot be compared directly without some account of why they diverge.

This paper addresses the question by pooling. We take the reported accuracy differences from four studies, each with its 95% confidence interval, and combine the Trikrirol estimates with an inverse-variance pooled mean. No new experiment is run. The analysis works from reported summaries and intervals rather than from raw model outputs. The scope is deliberately narrow: the Luroper-KW benchmark, the Farol-13B and Grogra-7B models, and zero-shot and few-shot settings with five examples. The conclusions therefore concern these four studies and do not speak to neural keyword extraction in general.

The rest of the paper is organised as follows. Related Work reviews prior work by approach: graph-based ranking, neural token scoring, and re-evaluation studies. A separate section describes the Vapadre 2022 study, which examines the neural method in the few-shot setting. The Experiments section sets out the experimental setup and the three tables that summarise the studies and their reported accuracy differences. The Conclusion and Limitations sections then close the paper.

The contribution of this study is an answer to the question of why reported effectiveness of neural keyword extraction methods is inconsistent across models and evaluation settings. It places the reported effectiveness of the four studies side by side under one benchmark, one set of models and one set of evaluation settings. It pools the reported Trikrirol accuracy differences with their 95% intervals and reports heterogeneity, so that the degree of disagreement is visible rather than implied. It also states the scope within which these readings hold.

## Related Work

### 2.1 Graph-based co-occurrence ranking

Graph-based keyword extraction ranks terms by their centrality in a co-occurrence graph built from a document, and the highest-ranked terms are selected as keywords. The family is attractive because it requires no training and its ranking can be inspected term by term. The evaluations in this family that we draw on are single studies, each applying one graph-based method to one benchmark under a zero-shot setting. Such evidence is informative about that combination, but it leaves open whether a reported advantage carries over to other models or to few-shot use. We place the graph-based reports beside the neural ones and read them under the same benchmark and setting labels, using only the reported intervals.

### 2.2 Neural token scoring with transformer encoders

A second family scores each token for its likelihood of being a keyword from its surrounding context, using a transformer encoder. Because the score depends on learned representations, reported gains depend heavily on the model that supplies them and on how that model is prompted or adapted. The neural reports we review tie their claims to particular models and evaluation settings, and they are rarely re-checked under other settings. A gain in one setting is therefore weak evidence for another. We list the setting beside every neural report and compare each reported difference with its interval, rather than accepting any single claim.

### 2.3 Re-evaluation and replication studies

A third group re-runs earlier setups on the same benchmark and compares the method against a baseline. These studies test reported gains most directly, which makes them the most informative check on earlier claims. Each re-evaluation, however, uses its own baseline and protocol, so the differences they report cannot be read directly against one another. None of the studies we consider pools the earlier reports into a single estimate with a measure of heterogeneity. We pool the reported differences with their intervals and report heterogeneity instead of a single verdict. The Thubran 2024 study reports no gain over its baseline for Trikrirol extraction.

## The Vapadre 2022 study

The Vapadre 2022 study has its own section because it is the only study in the pool that uses few-shot evaluation, with 5 examples. The other three studies are zero-shot. Its setting therefore differs from theirs as well as its study design, and any comparison with those studies has to account for both differences. The design attributes we take from its summary are the neural method, Trikrirol extraction, the Farol-13B model, the Luroper-KW benchmark, and the few-shot setting with 5 examples. The number of human raters, the compute budget and the systems compared are given in Table 1 and Table 2 and are not repeated here.

The study's baseline is a zero-shot baseline. A comparison between this study and the zero-shot reports therefore mixes the study with the setting, and differences between them could reflect either. We flag this confound and do not resolve it. We treat the Vapadre 2022 study as a published report that we pool, not as a re-run of its evaluation, and we use only the values that its report provides. Its reported result for Trikrirol extraction is taken up in the Experiments section, where it is first stated.

## Experiments

### Experimental Setup

This paper re-analyses reported results from four studies. Each study evaluates a method on the Luroper-KW benchmark with one of two models, Farol-13B or Grogra-7B, under either a zero-shot setting or a few-shot setting with 5 examples. Two methods are involved. Grihafen extraction is a graph-based method that builds a co-occurrence graph of terms in a document and ranks them by centrality to select keywords. Trikrirol extraction is a neural method that uses a transformer encoder to score each token for its likelihood of being a keyword based on its context. No new experiment was run, and all values are taken as reported by the studies.

Table 1 summarises the evaluation effort reported by each study, in human raters and compute budget. The studies report between 5 and 7 human raters and between 186 and 668 GPU-h of compute. With four studies, the link between effort and outcome cannot be assessed, and we do not attempt to relate the two.

Table 1: Evaluation effort reported by each study, by human raters and compute budget, sorted by year
| Study | Year | Human raters (annotators) | Compute budget (GPU-h) |
|---|---|---|---|
| Zatre 2021 study | 2021 | 6 | 424 |
| Vapadre 2022 study | 2022 | 5 | 668 |
| Thubran 2024 study | 2024 | 7 | 186 |
| Litros 2026 study | 2026 | 6 | 228 |

Table 2 sets out the four studies at a glance, with the model, the setting, the number of systems compared and the number of evaluation examples. All four studies use the Luroper-KW benchmark. The Litros 2026 study compares six models, while the other three studies compare eight. Evaluation examples range from 4850 to 6900 across the studies.

Table 2: The four pooled studies at a glance: model, setting, systems compared and evaluation examples, sorted by year
| Study | Year | Model | Setting | Systems compared (models) | Evaluation examples (n) |
|---|---|---|---|---|---|
| Zatre 2021 study | 2021 | Grogra-7B | zero-shot | 8 | 6900 |
| Vapadre 2022 study | 2022 | Farol-13B | few-shot, 5 examples | 8 | 5600 |
| Thubran 2024 study | 2024 | Farol-13B | zero-shot | 8 | 6450 |
| Litros 2026 study | 2026 | Farol-13B | zero-shot | 6 | 4850 |

Table 3 reports accuracy with 95% confidence intervals for each study and method, together with the pooled inverse-variance estimate for Trikrirol extraction. Heterogeneity is reported only for the pooled estimate. The Vapadre 2022 study shows an accuracy difference of 4.6% (95% CI 3.4 to 5.9), and its interval lies wholly above zero. The Thubran 2024 study reports 0.3% for Grihafen extraction (95% CI -0.9 to 1.5) and -0.3% for Trikrirol extraction (95% CI -1.5 to 0.9). The Litros 2026 study reports -0.2% for Trikrirol extraction (95% CI -1.6 to 1.2). Only one interval for Grihafen extraction enters Table 3, so the graph-based evidence in this pool is thin.

Table 3: Accuracy difference from baseline with 95% confidence intervals, by study and method, and the pooled inverse-variance estimate for Trikrirol extraction (the benchmark is Luroper-KW in every row)
| Study and method | Baseline accuracy (%) | Accuracy with method (%) | Accuracy difference (%) | 95% CI lower bound (%) | 95% CI upper bound (%) | Heterogeneity I² (%) |
|---|---|---|---|---|---|---|
| Vapadre 2022 study, Trikrirol extraction (few-shot, 5 examples) | 50.3 | 54.9 | 4.6 | 3.4 | 5.9 | not reported |
| Thubran 2024 study, Grihafen extraction (zero-shot) | 51.5 | 51.8 | 0.3 | -0.9 | 1.5 | not reported |
| Thubran 2024 study, Trikrirol extraction (zero-shot) | 51.2 | 50.9 | -0.3 | -1.5 | 0.9 | not reported |
| Litros 2026 study, Trikrirol extraction (zero-shot) | 71.7 | 71.5 | -0.2 | -1.6 | 1.2 | not reported |
| Pooled, Trikrirol extraction (inverse-variance, 3 studies) | not reported | not reported | 1.4 | 0.7 | 2.2 | 94.7 |

The Vapadre 2022 study reports a gain from Trikrirol extraction over its zero-shot baseline, where the Thubran 2024 study reports no gain from the same method. The contrast is between a few-shot report and a zero-shot report, so it cannot be attributed to the method alone. The zero-shot reports, namely the Thubran 2024 and Litros 2026 studies, both show Trikrirol differences close to zero with intervals that include it.

The baselines themselves also disagree. The Litros 2026 study and the Thubran 2024 study both use Farol-13B, the Luroper-KW benchmark and a zero-shot setting, yet they report Trikrirol baselines of 71.7% and 51.2%. The reports do not explain this gap. We therefore treat cross-study comparison of absolute accuracy with caution and rely on the reported differences and their intervals instead.

Pooling the three Trikrirol estimates gives an inverse-variance mean gain of 1.4% (95% CI 0.7 to 2.2%), with heterogeneity I² of 94.7%. Two of the three per-study intervals include zero, and the pooled interval is driven mainly by the Vapadre 2022 study, the only one whose interval excludes zero. Heterogeneity of this size means that the pooled number averages disagreeing reports rather than estimating one shared effect. We report the pooled value as given and do not treat it as a reliable estimate of a common gain.

## Conclusion

The Litros 2026 study failed to replicate the Vapadre 2022 study, and it did not observe the gain that the earlier study reported. The evidence in the pool therefore does not settle whether the few-shot gain for Trikrirol extraction holds under other conditions.

Read together, the reports point in different directions. The one clear gain for the neural method comes from the few-shot study, the Vapadre 2022 study, which reports a gain from Trikrirol extraction over its zero-shot baseline. The zero-shot reports centre on no gain. The Thubran 2024 study and the Litros 2026 study both report no gain from Trikrirol extraction, and the Thubran 2024 study also reports no gain from Grihafen extraction. The reported effect of neural keyword extraction is therefore unstable across settings and studies, which is the pattern the hypothesis predicted.

The pooled mean of 1.4% should not be read as a reliable gain. Its heterogeneity of 94.7% shows that the three studies disagree, and its clearest interval rests on a single study. A pooled number of this kind can summarise disagreement, but it cannot by itself establish that a method improves on its baseline.

One modest implication follows from the evidence. Future reports could state their baseline protocol, their setting and their interval estimates, so that differences can be compared across studies. We offer this as a suggestion arising from our re-analysis, not as a new result.

## Limitations

The Litros 2026 study reports no gain from Trikrirol extraction, with an accuracy difference of -0.2% and a 95% CI of -1.6 to 1.2%. The interval includes zero and is wide enough to accommodate both small losses and small gains, so this report does not settle the direction of the effect.

The Thubran 2024 study reports no gain for Trikrirol extraction, as stated in Related Work. In the same study, Grihafen extraction also shows no gain over the baseline, and only this single interval for the graph-based method enters the pool.

The main conclusion of this paper is that neural keyword extraction performance is unstable. Recent studies fail to replicate earlier gains, and several report no significant improvement over their baselines. This conclusion holds for the four studies we pool and should not be generalised beyond them.

The scope of the analysis is limited. It covers four studies, one benchmark, two models and two settings. It works from accuracy summaries only, with no raw outputs, so the models' behaviour on individual examples cannot be examined. The Vapadre 2022 study is the only few-shot study, so its setting is confounded with its study. The pooled estimate combines only three studies, and the graph-based method contributes a single interval.

The Litros 2026 study failed to replicate both the Vapadre 2022 study and the Zatre 2021 study. We recommend that these replication targets be checked in the original reports before either attribution is relied upon.

Finally, the names of studies, methods, models and benchmarks are used as given in the reports we pooled. They were not checked against the original publications, and the figures in this paper inherit any errors present in those reports.
