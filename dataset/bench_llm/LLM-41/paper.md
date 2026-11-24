# Divergent Outcomes in Morphological Tagging and Translation Replication

## Abstract

Part-of-speech prompting asks a language model to output the tag for each token before it produces a translation or a tag sequence, and it has been proposed as an aid for morphologically rich, low-resource languages. We pool four studies to weigh the reliability of part-of-speech prompting in low-resource translation and the consistency of zero-shot tagging performance across different model architectures. The pooled studies are the Kopoge 2021 study, the Brilem 2022 study, the Bresa 2024 study and the Sogor 2025 study. No new experiment is run, and all values are taken from these four studies as reported. The inverse-variance mean gain for Krekrilo prompting is 2.0% (95% CI 0.9 to 3.0), with heterogeneity I² of 68.0%. The Sogor 2025 study reports no gain from Krekrilo prompting, and it fails to replicate the result of the Brilem 2022 study on translation quality. The Bresa 2024 study reports a gain from Krekrilo prompting on part-of-speech tagging accuracy with Drinol-13B. We read the pooled estimate as a summary of disagreement between two studies rather than as a stable effect. The pool does not settle the reliability of part-of-speech prompting across tasks and architectures, and we take a cautious position scoped to these studies.

## Introduction

Morphologically rich, low-resource languages remain a difficult case for language models. Their words carry many inflected forms, and the training data available for them is scarce, so both translation and part-of-speech tagging are hard to get right. One proposed remedy is to have the model make an intermediate linguistic decision explicitly before it produces its main output. Part-of-speech prompting is one version of this idea: the model is instructed to output the tag for each token before it generates a translation or a tag sequence. The appeal is that a visible morphological decision might steer the rest of the output toward a better result.

Other approaches target morphology more directly. Small trainable adapters can be inserted into the encoder to capture morphological features while the main weights stay fixed, and a constrained beam search can enforce valid dependency structures while the target sentence is generated. The evidence for these routes is mixed. Among the pooled studies, the Sogor 2025 study reported no gain from the Peruhi adapter, whereas the Bresa 2024 study reported a gain from Mugres decoding, a change to the decoder rather than to the prompt.

The prompting question is split across two lines of work. The Brilem 2022 study tested whether prompting the model to output part-of-speech tags before translation improves BLEU on the Dotral-MT benchmark. The Sogor 2025 study re-ran that setup on the same model and benchmark to check whether the gain still holds, reporting no gain from Krekrilo prompting itself in the process. Because the two studies share a model and a benchmark, the disagreement between them is not explained by those factors.

The tagging evidence comes from a different place. The Bresa 2024 study reports a tagging gain for Krekrilo prompting on Drinol-13B, using the Babas-POS benchmark in a zero-shot setting. That model, benchmark and task all differ from the translation studies, so the two lines of evidence do not test the same question. Whether part-of-speech prompting helps low-resource translation, and whether the zero-shot tagging effect holds across model architectures, therefore remain unsettled by these studies.

We pool the four studies and estimate the mean gain for Krekrilo prompting by inverse-variance weighting, reporting its interval and the heterogeneity between studies. Because the pooled studies differ in model, benchmark and setting, we do not treat the pooled estimate as a general property of the method. Instead, we argue for a cautious position scoped to these studies, and we discuss the decoding result only as context.

This is a position paper backed by pooled evidence, and its contribution is to weigh the evidence on one question: the reliability of part-of-speech prompting in low-resource translation and the consistency of zero-shot tagging performance across different model architectures. We pool the four studies, set the Krekrilo tagging and translation results side by side, and state what the evidence does and does not support.

## Related Work

### 2.1 Intermediate-tag prompting

The Bresa 2024 study reported a gain from Krekrilo prompting, a method that asks the model to output the part-of-speech tag for each token before the main output is written. In this line of work the tag is produced as an explicit intermediate step, so the model's morphological analysis is visible before generation continues. The Brilem 2022 study carried the same idea over to translation, asking whether tagging before translation improves BLEU on a low-resource benchmark, and the Sogor 2025 study re-ran that translation setup to check whether its gain still holds. The tagging and translation studies differ in task, and the tagging study uses a zero-shot setting while the translation studies use few-shot prompting, with each study resting on one model and one benchmark. Transfer across tasks and architectures is therefore untested. We place the tagging gain beside the translation replications and ask whether the pooled evidence supports a consistent effect across tasks and architectures.

### 2.2 Fine-tuned morphological adapters

This approach inserts small trainable layers into the encoder to capture morphological features of low-resource languages, while the main weights of the model remain unchanged. Because the layers must be trained, the approach depends on training data in the target languages and adds a fitting step that prompting does not need. The one study of this approach in the pool, the Sogor 2025 study, reports no gain from the Peruhi adapter, so its benefit for low-resource morphology remains unverified by the pooled studies. We do not pool this approach. It serves as a contrast case for asking whether morphology-specific modification helps translation in these studies, as opposed to changing only the prompt.

### 2.3 Structure-constrained decoding

This approach uses a constrained beam search that enforces valid dependency structures while the target sentence is generated. The Bresa 2024 study reported a gain from Mugres decoding, but that result rests on a single model and a single benchmark. The method changes the decoder rather than the prompt, and decoder-side methods of this kind alter how the output is searched, so their results cannot be read as evidence about prompting. We mention it only as context in the conclusion, and we keep the pooled estimate limited to Krekrilo prompting.

## Reading the studies on the Brilem 2022 study

### Evaluation Protocol

The Brilem 2022 study is the reference point for the translation side of the question. It evaluated Bramunu-7B on the Dotral-MT benchmark in a few-shot setting with 5 examples, and it tested whether prompting the model to output part-of-speech tags before translation improves BLEU scores on this low-resource benchmark. The Sogor 2025 study re-ran this setup on the same model and benchmark, so the two studies form a direct pair for the translation claim. The Kopoge 2021 study, which also uses Bramunu-7B on Dotral-MT, reports baseline translation performance under a zero-shot setting without any auxiliary method.

Table 1 lists the four studies sorted by year. For each study it gives the compute in GPU-h, the test set size in n and the number of systems compared in models, as reported.

Table 1: Characteristics of the four pooled studies, sorted by year

| Study | Year | Model | Benchmark | Setting | Compute (GPU-h) | Test set size (n) | Systems compared (models) |
|---|---|---|---|---|---|---|---|
| Kopoge 2021 | 2021 | Bramunu-7B | Dotral-MT | zero-shot | 424 | 8550 | 4 |
| Brilem 2022 | 2022 | Bramunu-7B | Dotral-MT | few-shot, 5 examples | 126 | 5100 | 9 |
| Bresa 2024 | 2024 | Drinol-13B | Babas-POS | zero-shot | 116 | 6600 | 4 |
| Sogor 2025 | 2025 | Bramunu-7B | Dotral-MT | few-shot, 5 examples | 540 | 2450 | 8 |

The compute, test set size and number of systems compared differ considerably across the four studies. These descriptors are reported as they are and are not used to weight the pooled estimate.

Table 2 gives, for each study and method, the accuracy without and with the method, and the change in accuracy written as the estimate followed by its 95% confidence interval in parentheses. The final row gives the inverse-variance pooled mean gain for Krekrilo prompting across two studies, together with its heterogeneity I².

Table 2: Accuracy (%) with and without the method, change with 95% confidence interval (lower to upper), and the inverse-variance pooled mean gain for Krekrilo prompting with heterogeneity

| Study and method | Baseline accuracy (%) | Accuracy with method (%) | Accuracy change (%), estimate (lower to upper) | Heterogeneity I² (%) |
|---|---|---|---|---|
| Bresa 2024, Mugres decoding | 61.1 | 69.6 | 8.5 (7.2 to 9.7) | not reported |
| Sogor 2025, Peruhi adapter | 39.1 | 38.7 | -0.4 (-2.6 to 1.8) | not reported |
| Sogor 2025, Krekrilo prompting | 31.3 | 31.5 | 0.2 (-2.1 to 2.4) | not reported |
| Bresa 2024, Krekrilo prompting | 67.8 | 70.3 | 2.5 (1.3 to 3.7) | not reported |
| Pooled, inverse-variance mean gain for Krekrilo prompting (2 studies) | not reported | not reported | 2.0 (0.9 to 3.0) | 68.0 |

The Mugres decoding row shows the largest change in Table 2, and its interval lies entirely above zero. The Bresa 2024 row for Krekrilo prompting also has an interval that excludes zero, with a smaller change. The Sogor 2025 row for Krekrilo prompting shows a change of 0.2 with an interval of -2.1 to 2.4 that spans zero. The Peruhi adapter row is the only negative change in the table, and its interval also spans zero. The pooled row gives a mean gain of 2.0 with an interval of 0.9 to 3.0 and a heterogeneity I² of 68.0%.

The reading rule for Table 2 is that the change column carries the estimate and its 95% confidence interval, and the pooled row is the inverse-variance mean gain from the two Krekrilo studies. We reproduce the pooled row as given and do not recompute it.

The Sogor 2025 study fails to replicate the result of the Brilem 2022 study.

Table 2 reports accuracy, whereas the Brilem 2022 setup targets BLEU. The table therefore does not measure the Brilem translation outcome directly, and no BLEU value is reported in this paper.

## Experiments

### Experimental Setup

This is a pooled-evidence paper. We run no new model, and all values come from four studies as reported. The studies are the Kopoge 2021 study, the Brilem 2022 study, the Bresa 2024 study and the Sogor 2025 study. Each is described here by its reported attributes only.

The Kopoge 2021 study evaluates the baseline translation performance of Bramunu-7B on low-resource language pairs in the Dotral-MT benchmark, in a zero-shot setting and without any auxiliary method. The Brilem 2022 study evaluates Bramunu-7B on the Dotral-MT benchmark in a few-shot setting with 5 examples, testing whether part-of-speech tagging before translation improves BLEU. The Bresa 2024 study assesses the accuracy of Drinol-13B in assigning part-of-speech tags to morphologically rich languages on the Babas-POS benchmark, in a zero-shot setting. The Sogor 2025 study re-runs the setup of the 2022 study on Bramunu-7B and the Dotral-MT benchmark, using few-shot prompting with 5 examples, to check whether the part-of-speech prompting method still yields a gain.

Three methods are involved. Krekrilo prompting is a prompting method that instructs the model to output the part-of-speech tag for each token in a sentence before it generates the translation. The Peruhi adapter belongs to the fine-tuning family and inserts small trainable layers into the encoder to capture morphological features of low-resource languages, without updating the main weights. Mugres decoding belongs to the decoding family and uses a constrained beam search that enforces valid dependency structures during generation of the target sentence.

The accuracy values in Table 2 are reported in percent. The translation claim of the Brilem 2022 study is stated on BLEU, and it is discussed from the study description rather than from a measured value in this paper.

The pooling covers Krekrilo prompting only. We do not add other pooling choices, and the Peruhi adapter and Mugres decoding are not pooled. Table 1 gives the compute, test set size and number of systems compared for each study, and these vary by study without being used to weight the pool.

## Discussion and Conclusion

### Discussion

We read the pooled estimate against the hypothesis that part-of-speech prompting gives a consistent gain across tasks and architectures. The pooled mean gain for Krekrilo prompting is 2.0% (95% CI 0.9 to 3.0), with heterogeneity I² of 68.0%. A heterogeneity of this size means that the two studies that enter the pool do not agree closely. We therefore read the estimate as a summary of disagreement across two studies, not as a stable gain.

The two Krekrilo rows in Table 2 point in different directions in their interval position. The Bresa 2024 interval of 1.3 to 3.7 does not include zero, whereas the Sogor 2025 interval of -2.1 to 2.4 spans zero. The Sogor 2025 study fails to replicate the result of the Kopoge 2021 study, which is the baseline translation result against which later prompting studies on the same model and benchmark are read.

The two Krekrilo baselines are also not on a common scale. Krekrilo accuracy is 67.8% in the Bresa 2024 row and 31.3% in the Sogor 2025 row, so the two changes are measured from very different starting points. A gain of a few points from a baseline near a majority share and a change of a few points from a baseline near 31% do not represent the same quantity.

The pooled outcome is accuracy on two benchmarks, Babas-POS and Dotral-MT, whereas the translation claim of the Brilem 2022 study concerns BLEU. The pool therefore does not test translation reliability directly. It mixes a tagging outcome with a translation-side accuracy outcome, and the single translation-side replication that exists is not a BLEU measurement. Any conclusion about the reliability of part-of-speech prompting in low-resource translation has to rest on a different outcome from the one pooled here.

The consistency question across architectures rests on one model per outcome. Drinol-13B is the only model for the tagging result, and Bramunu-7B is the only model for the translation results. Architecture consistency therefore cannot be judged from this evidence, because model and task vary together and cannot be separated.

The four studies, the Kopoge 2021, Bresa 2024, Brilem 2022 and Sogor 2025 studies, also mix settings, and pooling across these settings adds a further source of variation that the pooled estimate cannot isolate.

The Bresa 2024 study is described as assessing tagging accuracy without any specific prompting strategy, yet a Krekrilo result is reported for the same study. This discrepancy in the study description is unresolved, and we do not resolve it here. Because it bears directly on the Krekrilo row, the tagging side of the pool should be read with this caveat.

The limits of this evidence follow from its design. The pool contains four studies, each with one model and one benchmark, and only two studies enter the Krekrilo estimate. The reported values are summary values without the underlying per-item results, so the discussion cannot examine how individual items contribute to the gains. Taken together, the evidence supports a cautious reading: part-of-speech prompting shows a reported tagging gain on one model and benchmark, and a reported absence of gain on translation replication, and these results do not establish reliability across tasks and architectures.

### Conclusion

The Bresa 2024 study reports a gain from Mugres decoding, a constrained beam search that enforces valid dependency structures during generation. Its numbers appear in Table 2. Because that method modifies the decoder rather than the prompt, we keep it as context and exclude it from the pooled estimate.

The main conclusion of the pooled evidence is as follows. The Bresa 2024 study reports a gain in part-of-speech tagging accuracy with Krekrilo prompting on Drinol-13B. The Sogor 2025 study fails to replicate the earlier positive findings of the Brilem 2022 study on the effect of the same method on translation quality.

The reliability of part-of-speech prompting in low-resource translation, and the consistency of zero-shot tagging performance across different model architectures, remain open questions. The four studies do not settle either question, and we take a cautious position scoped to these studies.
