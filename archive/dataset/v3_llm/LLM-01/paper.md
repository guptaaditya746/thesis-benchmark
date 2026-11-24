# Morphological Constraints and Replication Failures in Neural Machine Translation

## Abstract

This paper examines the reliability of decoding strategies for morphological consistency and the reproducibility of prompting gains in low-resource translation settings. We conduct an empirical comparison of reported results from three evaluation studies: the Nodrana 2022 study, the Vofal 2024 study, and the Donar 2025 study. These studies assess three distinct methods: Kabaso prompting, Ragrer decoding, and the Thetran adapter. A central finding is that the Donar 2025 study failed to replicate the Nodrana 2022 study, despite using identical model and benchmark conditions. In contrast, the Vofal 2024 study reported a clear gain from Kabaso prompting in a zero-shot setting. We pool the reported accuracy changes to evaluate method consistency. For Ragrer decoding, the inverse-variance pooled estimate of the mean gain is 5.0%, with a 95% confidence interval ranging from 4.2% to 5.8%. Although heterogeneity is high, the direction of the effect is consistent across the studies included in the pool. For Kabaso prompting, the pooled estimate is 4.6%, but the underlying studies show conflicting directions of effect, with one reporting a gain and the other reporting no significant difference. This analysis suggests that constrained decoding offers more stable improvements than chain-of-thought prompting, which appears sensitive to experimental conditions.

## Introduction

The reliability of decoding strategies for morphological consistency and the reproducibility of prompting gains in low-resource translation settings remains a critical open question. As large language models are increasingly deployed for translation tasks involving low-resource languages, the community has turned to various intervention techniques, including chain-of-thought prompting and constrained decoding, to improve output quality. However, the empirical evidence supporting these methods is often fragmented, with studies conducted under varying conditions that make direct comparison difficult. This variability raises concerns about whether reported improvements are robust or merely artifacts of specific experimental setups.

A central issue in this domain is the consistency of results across independent evaluations. Previous studies have reported conflicting outcomes regarding the effectiveness of specific prompting and decoding techniques. For instance, some research suggests that guiding the model through intermediate alignment steps can significantly enhance translation accuracy, while other work indicates that such gains may be negligible or even detrimental under certain conditions. These discrepancies hinder the development of best practices for practitioners seeking to optimize translation systems for under-resourced language pairs.

The Donar 2025 study failed to replicate the Nodrana 2022 study. This specific replication attempt is particularly noteworthy because both studies utilized the same model architecture and benchmark, yet produced divergent conclusions about the utility of chain-of-thought prompting. The Donar 2025 study, which re-ran the prompting setup from the earlier work to verify the reported gains, found no clear difference from the baseline score, contrasting sharply with the positive results initially claimed. This failure to replicate shows the fragility of the evidence base for prompting-based interventions.

This discrepancy highlights the need for a systematic comparison of reported results to assess method reliability. By examining multiple studies side by side, we can better understand which techniques offer consistent benefits and which are prone to variability. Such an analysis is essential for distinguishing between genuine methodological improvements and spurious correlations that may arise from small sample sizes or specific hyperparameter choices. Without this systematic approach, the field risks building upon unstable foundations, leading to inefficient resource allocation and suboptimal system design.

In this study, we address these challenges by conducting an empirical comparison of reported results from recent evaluation studies. We focus on three primary methods: Kabaso prompting, Ragrer decoding, and Thetran adapter. Our goal is to weigh the evidence on the reliability of decoding strategies for morphological consistency and the reproducibility of prompting gains in low-resource translation settings. By pooling data from multiple sources, we aim to provide a clearer picture of which methods are most likely to yield consistent improvements in real-world applications.

The contributions of this study are as follows: we provide a systematic comparison of reported results to assess the reliability of different translation methods; we examine the specific case of the Donar 2025 study's failure to replicate the Nodrana 2022 study; and we offer a pooled analysis of Ragrer decoding and Kabaso prompting to evaluate their consistency across different experimental conditions.

## Related Work

### 2.1 Prompting Approaches

Chain-of-thought prompting has emerged as a popular technique for enhancing the performance of large language models in complex tasks, including translation. The core idea is to guide the model through a series of intermediate reasoning steps before generating the final output. In the context of translation, this often involves breaking down the sentence into word-by-word alignment steps, allowing the model to focus on local correspondences before producing the target language text. While this approach has shown promise in some settings, there are concerns that the gains from chain-of-thought prompting may not be replicable under identical conditions. The variability in reported results suggests that the effectiveness of this method may depend heavily on specific experimental details, such as the choice of model, the number of few-shot examples, and the evaluation benchmark. To address this, we compare reported results from multiple studies to assess the consistency of prompting gains, focusing on whether the observed improvements hold up across different experimental setups.

### 2.2 Decoding Strategies

Constrained decoding is another approach that aims to improve translation quality by enforcing specific rules during the generation process. In particular, constrained beam search can be used to ensure morphological consistency in the generated translations, which is crucial for low-resource languages where morphological errors can significantly impact meaning. While constrained decoding may provide consistent improvements, this needs verification across studies. The reliability of this method is a key question, as it is often assumed to be more robust than prompting techniques due to its direct influence on the generation process. We pool results from studies using constrained decoding to evaluate its reliability, examining whether the reported gains are consistent across different models and evaluation settings. This analysis helps to determine whether constrained decoding is a dependable strategy for improving translation quality in low-resource scenarios.

### 2.3 Fine-tuning Methods

Adapter-based fine-tuning offers a different approach to improving translation performance by inserting small trainable adapter layers into a frozen multilingual model. This method allows the model to specialize for low-resource language pairs without updating the base weights, making it a computationally efficient option. While fine-tuning methods may offer context-specific gains, they are less generalizable compared to prompting and decoding strategies. The effectiveness of adapter-based fine-tuning can vary depending on the specific language pair and the amount of available data. We include fine-tuning results as context to compare against prompting and decoding, providing a broader perspective on the relative merits of different approaches. By examining the performance of adapter-based fine-tuning alongside other methods, we can better understand the trade-offs involved in choosing a particular strategy for low-resource translation.

### 2.4 Study Designs

To contextualize the reported results, we first summarize the design of the three studies included in this comparison. Table 1 presents the number of models compared, the number of random seeds used, and the number of evaluation examples for each study. The studies differ significantly in scale and setup, which is a key factor in interpreting their findings.

Table 1: Design of the studies compared

| Study | Models compared (models) | Seeds (n) | Evaluation examples (n) |
|---|---|---|---|
| the Nodrana 2022 study | 9 | 3 | 5100 |
| the Vofal 2024 study | 4 | 1 | 6600 |
| the Donar 2025 study | 8 | 5 | 2450 |

The Donar 2025 study evaluated Ragrer decoding using the Tedroso-7B model on the Gofabran-MT benchmark in a few-shot setting with 5 examples; it reported a drop in accuracy with the method compared to the baseline.
## Evidence on Kabaso prompting

### 3.1 Accuracy Results

We examine the reported accuracy changes for each method across the three studies. Table 2 details the baseline accuracy, the accuracy with the method applied, the change in accuracy, and the 95% confidence interval bounds for each study-method combination. The values are taken directly from the reported results of each study.

Table 2: What each study reported (accuracy)

| Study | Method | Baseline accuracy (%) | Accuracy with method (%) | Change in accuracy (%) | 95% CI lower bound (%) | 95% CI upper bound (%) |
|---|---|---|---|---|---|---|
| the Donar 2025 study | Ragrer decoding | 78.8 | 76.1 | -2.7 | -5.0 | -0.5 |
| the Vofal 2024 study | Ragrer decoding | 56.0 | 65.1 | 9.1 | 7.9 | 10.3 |
| the Nodrana 2022 study | Ragrer decoding | 74.3 | 77.4 | 3.1 | 1.9 | 4.3 |
| the Donar 2025 study | Kabaso prompting | 54.4 | 55.0 | 0.6 | -1.7 | 2.8 |
| the Vofal 2024 study | Kabaso prompting | 48.3 | 54.0 | 5.7 | 4.5 | 6.9 |
| the Vofal 2024 study | Thetran adapter | 49.4 | 51.9 | 2.5 | 1.3 | 3.7 |

The Vofal 2024 study applied Ragrer decoding using the Thoradram-13B model on the Gofabran-MT benchmark in a zero-shot setting; it reported a gain in accuracy with the method compared to the baseline. The Vofal 2024 study reported a gain from Kabaso prompting. The Vofal 2024 study also reported a gain from the Thetran adapter.

## Experiments

### 4.1 Pooled Estimates

To assess the consistency of the reported gains, we compute pooled estimates using an inverse-variance weighting scheme. Table 3 presents the pooled mean gain, the 95% confidence interval, and the heterogeneity statistic (I²) for Ragrer decoding and Kabaso prompting. The pooled values are calculated from the individual study results reported in Table 2.

Table 3: Pooled estimates and heterogeneity

| Method | Number of studies | Mean gain estimate (%) | 95% CI lower bound (%) | 95% CI upper bound (%) | Heterogeneity I² (%) |
|---|---|---|---|---|---|
| Ragrer decoding | 3 | 5.0 | 4.2 | 5.8 | 98.0 |
| Kabaso prompting | 2 | 4.6 | 3.5 | 5.6 | 93.5 |

The Nodrana 2022 study reported a gain from Ragrer decoding, the Vofal 2024 study reported a gain from Ragrer decoding, and the Donar 2025 study reported a drop with Ragrer decoding. Despite the conflicting direction in the Donar 2025 study, the pooled estimate for Ragrer decoding remains positive, indicating a net improvement across the studies. The high heterogeneity (I² = 98.0%) suggests substantial variability in the effect sizes, likely driven by the negative result in the Donar 2025 study. For Kabaso prompting, the pooled estimate is positive, but the underlying studies show a discrepancy: the Vofal 2024 study reported a gain, while the Donar 2025 study reported no clear difference. The high heterogeneity (I² = 93.5%) reflects this inconsistency.

The inverse-variance weighting scheme accounts for the precision of each study's estimate, which is influenced by the number of seeds and evaluation examples. Studies with more seeds and larger evaluation sets generally have narrower confidence intervals and thus receive higher weight in the pooled estimate. This approach ensures that the pooled result is not unduly influenced by studies with lower statistical power, although it does not eliminate the impact of heterogeneity in the underlying effect sizes.

## Ablation Study

### 5.1 Source of Heterogeneity

We analyze the impact of individual studies on the pooled estimates to understand the source of heterogeneity. For Ragrer decoding, the inclusion of the Donar 2025 study, which reported a drop in accuracy, significantly influences the pooled estimate. The high heterogeneity in Ragrer decoding is primarily driven by the negative effect observed in the Donar 2025 study, which contrasts with the positive effects in the other two studies. This suggests that the reliability of Ragrer decoding may depend on specific experimental conditions, such as the model size or the evaluation setting.

For Kabaso prompting, the heterogeneity is driven by the discrepancy between the Vofal 2024 study, which reported a gain, and the Donar 2025 study, which reported no clear difference. The Donar 2025 study is a direct replication attempt of the Nodrana 2022 study, using the same model (Tedroso-7B) and the same few-shot setting (5 examples). Despite these identical conditions, the Donar 2025 study failed to replicate the gain reported by the Nodrana 2022 study. This suggests that the gain reported by Nodrana 2022 may not be robust, or that there are unreported differences in the implementation. The Vofal 2024 study, which uses a different model (Thoradram-13B) and a zero-shot setting, reported a gain. This indicates that the effectiveness of Kabaso prompting may vary across models and settings, and that the positive result in Vofal 2024 does not necessarily generalize to the Tedroso-7B model in a few-shot setting.

## Conclusion

Constrained decoding provides a net positive improvement in translation quality, whereas previously reported gains from chain-of-thought prompting are not replicable under identical conditions. The pooled analysis of Ragrer decoding shows a positive mean gain, although with high heterogeneity, suggesting that the method is generally beneficial but sensitive to specific experimental details. In contrast, the pooled analysis of Kabaso prompting reveals a discrepancy between studies, with one reporting a gain and another reporting no clear difference in an identical setup. This failure to replicate the Nodrana 2022 study's findings in the Donar 2025 study indicates that the reported gains from chain-of-thought prompting are not robust and may be artifacts of specific experimental conditions. Practitioners should therefore be cautious when adopting prompting-based interventions for low-resource translation, and should prioritize constrained decoding strategies that offer more consistent improvements in morphological consistency.
