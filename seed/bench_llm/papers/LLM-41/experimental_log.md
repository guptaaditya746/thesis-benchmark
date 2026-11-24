# Experimental Log

## 1. Setting
* **Paper type:** a position paper backed by pooled evidence.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** The reliability of part-of-speech prompting in low-resource translation and the consistency of zero-shot tagging performance across different model architectures.
* **Main conclusion to support:** While the Bresa 2024 study demonstrates that the Drinol-13B model achieves a gain in part-of-speech tagging accuracy using the Krekrilo prompting method, the Sogor 2025 study fails to replicate the earlier positive findings of the Brilem 2022 study regarding the same method's impact on translation quality.

## 2. Sources
### Study
| Name | Short names | Details |
|---|---|---|
| the Kopoge 2021 study | Kopoge 2021 | year: 2021; model: Bramunu-7B; benchmark: the Dotral-MT benchmark; setting: zero-shot; summary: evaluates the baseline translation performance of the 7B encoder-decoder model on low-resource pairs without any auxiliary methods |
| the Sogor 2025 study | Sogor 2025 | year: 2025; model: Bramunu-7B; benchmark: the Dotral-MT benchmark; setting: few-shot, 5 examples; summary: re-runs the setup from the 2022 study to check if the part-of-speech prompting method still yields a gain on the same model and benchmark |
| the Bresa 2024 study | Bresa 2024 | year: 2024; model: Drinol-13B; benchmark: the Babas-POS benchmark; setting: zero-shot; summary: assesses the accuracy of the 13B model in assigning part-of-speech tags to morphologically rich languages without any specific prompting strategy |
| the Brilem 2022 study | Brilem 2022 | year: 2022; model: Bramunu-7B; benchmark: the Dotral-MT benchmark; setting: few-shot, 5 examples; summary: tests whether prompting the model to output part-of-speech tags before translation improves BLEU scores on the low-resource benchmark |

### Method
| Name | Short names | Details |
|---|---|---|
| Krekrilo prompting | Krekrilo | family: prompting; summary: instructs the model to output the part-of-speech tag for each token in a sentence before generating the translation |
| Peruhi adapter | Peruhi | family: fine-tuning; summary: inserts small trainable layers into the encoder to capture morphological features of low-resource languages without updating the main weights |
| Mugres decoding | Mugres | family: decoding; summary: uses a constrained beam search that enforces valid dependency structures during the generation of the target language sentence |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Bresa 2024 study | reported a gain from | Mugres decoding | Discussion and Conclusion > Conclusion | a short sentence of context |
| the Sogor 2025 study | reported no gain from | Peruhi adapter | Introduction | a sentence in a list-like run of studies (still prose) |
| the Sogor 2025 study | reported no gain from | Krekrilo prompting | Introduction | a clause inside a longer sentence about that study |
| the Sogor 2025 study | failed to replicate | the Brilem 2022 study | Reading the studies on the Brilem 2022 study > Evaluation Protocol | its own sentence |
| the Sogor 2025 study | failed to replicate | the Kopoge 2021 study | Discussion and Conclusion > Discussion | its own sentence |
| the Bresa 2024 study | reported a gain from | Krekrilo prompting | Related Work | the first sentence of a paragraph |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-41-01 | the Bresa 2024 study: compute | 116 | GPU-h | table |
| R-llm-41-02 | the Bresa 2024 study: test set size | 6600 | n | table |
| R-llm-41-03 | the Bresa 2024 study: systems compared | 4 | models | table |
| R-llm-41-04 | the Sogor 2025 study: compute | 540 | GPU-h | table |
| R-llm-41-05 | the Sogor 2025 study: test set size | 2450 | n | table |
| R-llm-41-06 | the Sogor 2025 study: systems compared | 8 | models | table |
| R-llm-41-07 | the Brilem 2022 study: compute | 126 | GPU-h | table |
| R-llm-41-08 | the Brilem 2022 study: test set size | 5100 | n | table |
| R-llm-41-09 | the Brilem 2022 study: systems compared | 9 | models | table |
| R-llm-41-10 | the Kopoge 2021 study: compute | 424 | GPU-h | table |
| R-llm-41-11 | the Kopoge 2021 study: test set size | 8550 | n | table |
| R-llm-41-12 | the Kopoge 2021 study: systems compared | 4 | models | table |
| R-llm-41-13 | the Bresa 2024 study / Mugres decoding: baseline accuracy | 61.1 | % | table |
| R-llm-41-14 | the Bresa 2024 study / Mugres decoding: accuracy with the method | 69.6 | % | table |
| R-llm-41-15 | the Bresa 2024 study / Mugres decoding: accuracy | 8.5 | % | table |
| R-llm-41-16 | the Bresa 2024 study / Mugres decoding: 95% CI lower bound | 7.2 | % | table |
| R-llm-41-17 | the Bresa 2024 study / Mugres decoding: 95% CI upper bound | 9.7 | % | table |
| R-llm-41-18 | the Sogor 2025 study / Peruhi adapter: baseline accuracy | 39.1 | % | table |
| R-llm-41-19 | the Sogor 2025 study / Peruhi adapter: accuracy with the method | 38.7 | % | table |
| R-llm-41-20 | the Sogor 2025 study / Peruhi adapter: accuracy | -0.4 | % | table |
| R-llm-41-21 | the Sogor 2025 study / Peruhi adapter: 95% CI lower bound | -2.6 | % | table |
| R-llm-41-22 | the Sogor 2025 study / Peruhi adapter: 95% CI upper bound | 1.8 | % | table |
| R-llm-41-23 | the Sogor 2025 study / Krekrilo prompting: baseline accuracy | 31.3 | % | table |
| R-llm-41-24 | the Sogor 2025 study / Krekrilo prompting: accuracy with the method | 31.5 | % | table |
| R-llm-41-25 | the Sogor 2025 study / Krekrilo prompting: accuracy | 0.2 | % | table |
| R-llm-41-26 | the Sogor 2025 study / Krekrilo prompting: 95% CI lower bound | -2.1 | % | table |
| R-llm-41-27 | the Sogor 2025 study / Krekrilo prompting: 95% CI upper bound | 2.4 | % | table |
| R-llm-41-28 | the Bresa 2024 study / Krekrilo prompting: baseline accuracy | 67.8 | % | table |
| R-llm-41-29 | the Bresa 2024 study / Krekrilo prompting: accuracy with the method | 70.3 | % | table |
| R-llm-41-30 | the Bresa 2024 study / Krekrilo prompting: accuracy | 2.5 | % | table |
| R-llm-41-31 | the Bresa 2024 study / Krekrilo prompting: 95% CI lower bound | 1.3 | % | table |
| R-llm-41-32 | the Bresa 2024 study / Krekrilo prompting: 95% CI upper bound | 3.7 | % | table |
| R-llm-41-33 | mean gain (inverse-variance) for Krekrilo prompting (2 studies): estimate | 2.0 | % | table |
| R-llm-41-34 | mean gain (inverse-variance) for Krekrilo prompting (2 studies): 95% CI lower bound | 0.9 | % | table |
| R-llm-41-35 | mean gain (inverse-variance) for Krekrilo prompting (2 studies): 95% CI upper bound | 3.0 | % | table |
| R-llm-41-36 | mean gain (inverse-variance) for Krekrilo prompting (2 studies): heterogeneity I² | 68.0 | % | table |

## 5. Tables to build (exactly 2; this paper's own designs)
* Table 1, in section "Reading the studies on the Brilem 2022 study > Evaluation Protocol": Characteristics of the studies. Layout: one row per study, sorted by year or size. Numbers rows ending in: 01, 04, 07, 10, 02, 05, 08, 11, 03, 06, 09, 12.
* Table 2, in section "Reading the studies on the Brilem 2022 study > Evaluation Protocol": Effect estimates: accuracy. Layout: one row per study and object; one cell per estimate written as `estimate (lower to upper)`, with the word "to". Numbers rows ending in: 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Conflict
* the Bresa 2024 study (reported a gain from) and the Sogor 2025 study (reported no gain from) disagree about Krekrilo prompting.

## 7. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Sogor 2025 study on Krekrilo prompting; the finding of the Sogor 2025 study on the Brilem 2022 study; the finding of the Bresa 2024 study on Krekrilo prompting.
* **Introduction**: the question (The reliability of part-of-speech prompting in low-resource translation and the consistency of zero-shot tagging performance across different model architectures.); the finding of the Sogor 2025 study on Peruhi adapter, as a sentence in a list-like run of studies (still prose); the finding of the Sogor 2025 study on Krekrilo prompting, as a clause inside a longer sentence about that study.
* **Related Work**: the finding of the Bresa 2024 study on Krekrilo prompting, as the first sentence of a paragraph.
* **Reading the studies on the Brilem 2022 study > Evaluation Protocol**: Table 1; Table 2; the finding of the Sogor 2025 study on the Brilem 2022 study, as its own sentence.
* **Discussion and Conclusion > Discussion**: the finding of the Sogor 2025 study on the Kopoge 2021 study, as its own sentence.
* **Discussion and Conclusion > Conclusion**: the finding of the Bresa 2024 study on Mugres decoding, as a short sentence of context; the conclusion (While the Bresa 2024 study demonstrates that the Drinol-13B model achieves a gain in part-of-speech tagging accuracy using the Krekrilo prompting method, the Sogor 2025 study fails to replicate the earlier positive findings of the Brilem 2022 study regarding the same method's impact on translation quality.).

## 8. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
