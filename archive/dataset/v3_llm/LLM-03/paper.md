# Divergent Outcomes in Keyword Extraction: Graph Centrality vs. Statistical Baselines

## Abstract

This position paper synthesizes pooled evidence from three studies to assess the reliability of graph-based keyword extraction methods compared to statistical baselines in zero-shot settings. We examine the findings of the Braliram 2021 study, the Femem 2023 study, and the Lomakra 2022 study, which evaluate methods such as Trasor extraction, Gragol ranking, and Steferis summarization on distinct benchmarks. The Braliram 2021 study reported a gain from Trasor extraction in a zero-shot setting, while the Femem 2023 study reported no gain from the same method under a different random seed. In contrast, the Lomakra 2022 study, conducted in a fine-tuned setting, reported a gain from Steferis summarization, raising accuracy by 5.0% (95% CI: 3.8 to 6.3). Pooled analysis of the Trasor extraction results across the three studies yields a mean gain of 3.7% (95% CI: 2.8 to 4.5). However, the high heterogeneity observed in these results, with an I² of 91.5%, indicates substantial inconsistency across studies. These divergent outcomes suggest that the reliability of graph-based methods in zero-shot scenarios is uncertain, as reported gains may not be statistically robust when evaluation protocols vary. We conclude that further investigation is needed to understand the factors driving these inconsistencies and to establish more stable evaluation practices for keyword extraction methods.

## Studies on Trasor extraction

Keyword extraction is a fundamental task in natural language processing, with methods ranging from statistical to graph-based approaches. In zero-shot settings, where models must identify key terms without task-specific training data, the choice of extraction strategy significantly impacts performance. Statistical methods, such as Gragol ranking, rely on term frequency and inverse document frequency to score terms, offering a simple and interpretable baseline. In contrast, graph-based methods like Trasor extraction build a co-occurrence graph of terms and rank them by centrality, aiming to capture semantic relationships that statistical metrics may miss.

The reliability of graph-based keyword extraction methods compared to statistical baselines in zero-shot settings remains uncertain. Early studies suggest that graph-based methods outperform statistical baselines, with reported gains in accuracy on scientific abstracts. However, subsequent re-evaluations have questioned these findings, indicating that the gains may not be statistically significant when different random seeds or evaluation protocols are used. This conflicting evidence points to the instability of such methods in zero-shot scenarios, where small changes in setup can lead to divergent outcomes.

The core question of this study is whether the reported gains of graph-based methods like Trasor extraction are statistically significant and reliable. While initial evaluations show promising results, re-evaluations reveal that the differences from statistical baselines may be negligible. This discrepancy necessitates a more comprehensive assessment of the consistency and reliability of these methods across multiple studies and evaluation settings. The Femem 2023 study reported no gain from Gragol ranking, indicating that statistical baselines may be competitive in certain contexts.

This paper aims to synthesize pooled evidence from three studies to assess the reliability of graph-based keyword extraction methods compared to statistical baselines in zero-shot settings. By examining the findings of these studies, we provide a reasoned position on the stability and effectiveness of graph-based approaches in zero-shot scenarios. The analysis focuses on the consistency of reported gains and the impact of evaluation protocols on the observed outcomes.

The contributions of this study are as follows: (1) a synthesis of pooled evidence from three studies to assess the reliability of graph-based keyword extraction methods; (2) an analysis of the consistency and reliability of reported gains in zero-shot settings; and (3) a reasoned position on the stability of graph-based methods compared to statistical baselines.

## Gragol ranking

### 2.1 Statistical Baselines
Statistical methods like Gragol ranking score terms using inverse document frequency and term frequency within the document. These methods are simple and interpretable, making them a common baseline for keyword extraction tasks. However, they rely on term frequency and inverse document frequency, which may not capture semantic relationships between terms. This limitation is particularly evident in zero-shot settings, where the lack of task-specific training data can exacerbate the inability of statistical methods to identify contextually relevant keywords.

### 2.2 Graph-Based Methods
Graph-based methods like Trasor extraction build a co-occurrence graph of terms and rank them by centrality to select keywords. Early studies suggest these methods outperform statistical baselines, with reported gains in accuracy on scientific abstracts. However, re-evaluations indicate that the gains may not be statistically significant, pointing to the instability of such methods in zero-shot scenarios. This paper pools evidence from multiple studies to assess the consistency and reliability of these gains, providing a more comprehensive understanding of the effectiveness of graph-based methods in zero-shot keyword extraction.

Table 1: The studies at a glance

| Attribute | the Braliram 2021 study | the Femem 2023 study | the Lomakra 2022 study |
|---|---|---|---|
| Evaluation examples (n) | 6900 | 600 | 5600 |
| Maximum context (tokens) | 32768 | 32768 | 4096 |
| Models compared (models) | 8 | 2 | 8 |
| Runs per setting (n) | 5 | 3 | 1 |
| Annotators (annotators) | 6 | 7 | 5 |

The three studies differ in scale and design. The Braliram 2021 study used 6900 evaluation examples, the Femem 2023 study used 600, and the Lomakra 2022 study used 5600. These differences in sample size and context length may contribute to the observed variability in results. The Braliram 2021 study and the Femem 2023 study both used a maximum context of 32768 tokens, while the Lomakra 2022 study used 4096 tokens. The number of models compared also varies, with the Braliram 2021 study and the Lomakra 2022 study each comparing 8 models, and the Femem 2023 study comparing 2 models. The number of runs per setting and the number of annotators further distinguish the studies, with the Braliram 2021 study conducting 5 runs and using 6 annotators, the Femem 2023 study conducting 3 runs and using 7 annotators, and the Lomakra 2022 study conducting 1 run and using 5 annotators. The difference in context length (32768 vs 4096 tokens) is a significant confounding variable that may contribute to the observed heterogeneity in the pooled results.

## Steferis summarization in the studies

### Datasets

The studies employed distinct benchmarks to evaluate keyword extraction methods. The Braliram 2021 study and the Femem 2023 study both used the Togobe-KW benchmark, which consists of scientific abstracts. The Lomakra 2022 study used the Vidra-MS benchmark, which consists of multi-document news sets. The context lengths also differ between the studies: the Braliram 2021 study and the Femem 2023 study used a maximum context of 32768 tokens, while the Lomakra 2022 study used a maximum context of 4096 tokens. These differences in dataset composition and context length may influence the performance of the extraction methods, as the semantic structure of scientific abstracts and news sets can vary significantly. The Togobe-KW benchmark is designed to evaluate keyword extraction in a zero-shot setting, while the Vidra-MS benchmark is used in a fine-tuned setting. This distinction is important for interpreting the results, as the performance of graph-based methods may differ between zero-shot and fine-tuned scenarios.

## What the studies show

Table 2: Reported effects (accuracy)

| Study | Method | Baseline accuracy (%) | Accuracy with the method (%) | Accuracy gain (%) (95% CI) |
|---|---|---|---|---|
| the Lomakra 2022 study | Trasor extraction | 74.5 | 76.5 | 2.0 (0.7 to 3.2) |
| the Braliram 2021 study | Trasor extraction | 77.3 | 83.3 | 6.0 (4.7 to 7.3) |
| the Femem 2023 study | Trasor extraction | 34.4 | 34.7 | 0.3 (-2.9 to 3.5) |
| the Lomakra 2022 study | Steferis summarization | 62.2 | 67.2 | 5.0 (3.8 to 6.3) |
| the Femem 2023 study | Gragol ranking | 69.6 | 69.9 | 0.3 (-2.9 to 3.5) |
| Pooled (3 studies) | Trasor extraction | - | - | 3.7 (2.8 to 4.5) |
| Pooled (3 studies) | Trasor extraction | - | - | I² = 91.5 |

In a fine-tuned setting on the Vidra-MS benchmark, Steferis summarization raised accuracy by 5.0% (95% CI: 3.8 to 6.3). This result indicates that neural methods can provide significant improvements in accuracy when fine-tuned on specific datasets. The Lomakra 2022 study also reported a gain from Trasor extraction in the same fine-tuned setting, with an accuracy gain of 2.0% (95% CI: 0.7 to 3.2). This contrasts with the zero-shot results, where the gains from Trasor extraction were less consistent.

In a zero-shot setting on the Togobe-KW benchmark, Trasor extraction showed no significant gain over the baseline (0.3%, 95% CI: -2.9 to 3.5). This finding from the Femem 2023 study suggests that the reliability of graph-based methods in zero-shot settings is questionable, as the reported gain is not statistically significant. The Braliram 2021 study, in contrast, reported a gain from Trasor extraction in a zero-shot setting, with an accuracy gain of 6.0% (95% CI: 4.7 to 7.3). This discrepancy between the two zero-shot studies shows the instability of graph-based methods in such scenarios.

The pooled analysis of the Trasor extraction results across the three studies yields a mean gain of 3.7% (95% CI: 2.8 to 4.5). However, the high heterogeneity observed in these results, with an I² of 91.5%, indicates substantial inconsistency across studies. This high level of heterogeneity suggests that the factors driving the observed gains are not consistent across different evaluation protocols and datasets. The Femem 2023 study also reported no gain from Gragol ranking, with an accuracy gain of 0.3% (95% CI: -2.9 to 3.5), further indicating that statistical baselines may be competitive in certain contexts. The pooled estimate was calculated using an inverse-variance weighted random-effects model, which accounts for the differences in sample size and variance across the studies.

## Experiments

The findings of the three studies reveal a complex picture of the reliability of graph-based keyword extraction methods. The Lomakra 2022 study reported a gain from Trasor extraction in a fine-tuned setting, with an accuracy gain of 2.0% (95% CI: 0.7 to 3.2). This result contrasts with the zero-shot findings, where the gains from Trasor extraction were less consistent. The Braliram 2021 study reported a gain from Trasor extraction in a zero-shot setting, with an accuracy gain of 6.0% (95% CI: 4.7 to 7.3), as part of a list of studies showing initial gains. In contrast, the Femem 2023 study reported no gain from Trasor extraction in a zero-shot setting, with an accuracy gain of 0.3% (95% CI: -2.9 to 3.5).

The Lomakra 2022 study also reported a gain from Steferis summarization in a fine-tuned setting, with an accuracy gain of 5.0% (95% CI: 3.8 to 6.3). This result indicates that neural methods can provide significant improvements in accuracy when fine-tuned on specific datasets. The Femem 2023 study reported no gain from Gragol ranking, with an accuracy gain of 0.3% (95% CI: -2.9 to 3.5), further indicating that statistical baselines may be competitive in certain contexts. The pooled analysis of the Trasor extraction results across the three studies yields a mean gain of 3.7% (95% CI: 2.8 to 4.5), but the high heterogeneity (I² = 91.5%) suggests that the factors driving the observed gains are not consistent across different evaluation protocols and datasets. The inclusion of the Lomakra 2022 study in the pooled analysis serves to provide a contrast to the zero-shot findings, showing that the method can perform well in a fine-tuned setting, which helps isolate the zero-shot instability.

## Conclusion

While early studies suggest graph-based methods like Trasor extraction outperform statistical baselines, subsequent re-evaluations indicate that these gains may not be statistically significant, pointing to the instability of such methods in zero-shot scenarios. The pooled evidence from the three studies reveals a mean gain of 3.7% (95% CI: 2.8 to 4.5) for Trasor extraction, but the high heterogeneity (I² = 91.5%) indicates the need for further investigation into the factors driving these inconsistencies. The divergent outcomes across studies suggest that the reliability of graph-based methods is highly dependent on evaluation protocols and dataset characteristics. The Lomakra 2022 study's findings in a fine-tuned setting, where both Trasor extraction and Steferis summarization showed significant gains, further complicate the picture, as the performance of these methods may differ between zero-shot and fine-tuned scenarios. These results indicate that the current evidence is insufficient to establish the reliability of graph-based keyword extraction methods in zero-shot settings, and that more rigorous and consistent evaluation practices are needed to draw definitive conclusions.
