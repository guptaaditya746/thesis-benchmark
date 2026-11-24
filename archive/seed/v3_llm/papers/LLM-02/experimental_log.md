# Experimental Log

## 1. Setting
* **Paper type:** a re-analysis of published evaluation results.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** Does the retrieval-based method Bruke provide consistent gains across different model sizes on the Tilutron-Topic benchmark?
* **Main conclusion to support:** While the baseline study establishes a floor for the 7B model, the 13B model benefits significantly from retrieval-augmented context, suggesting that larger models leverage external semantic cues more effectively for topic distinctness.

## 2. Sources
### Study
| Name | Short names | Details |
|---|---|---|
| the Brastom 2023 study | Brastom 2023 | year: 2023; model: Sakem-13B; benchmark: the Tilutron-Topic benchmark; setting: zero-shot; summary: applies the retrieval-based context method to the 13B model, finding that adding retrieved sentences improves the distinctness of generated labels |
| the Megreda 2022 study | Megreda 2022 | year: 2022; model: Dogres-7B; benchmark: the Tilutron-Topic benchmark; setting: zero-shot; summary: tests the phrase extraction prompting method on the 7B model, reporting a significant improvement in topic coherence scores |
| the Netras 2021 study | Netras 2021 | year: 2021; model: Dogres-7B; benchmark: the Tilutron-Topic benchmark; setting: zero-shot; summary: evaluates the baseline performance of the 7B model on topic coherence without any auxiliary methods |
| the Dedrola 2024 study | Dedrola 2024 | year: 2024; model: Sakem-13B; benchmark: the Tilutron-Topic benchmark; setting: zero-shot; summary: re-evaluates the phrase extraction prompting method on the 13B model, reporting no clear gain over the baseline, contradicting earlier findings on smaller models |

### Method
| Name | Short names | Details |
|---|---|---|
| Gredapos prompting | Gredapos | family: prompting; summary: instructs the model to extract key phrases from a document and group them into coherent themes before generating a summary |
| Bruke retrieval | Bruke | family: retrieval; summary: retrieves semantically similar sentences from a corpus to provide context for identifying latent topics in a new document |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Brastom 2023 study | reported a gain from | Bruke retrieval | Introduction | a sentence that first gives the setup, then the finding |
| the Dedrola 2024 study | reported a gain from | Bruke retrieval | Methodology | a short sentence of context |
| the Netras 2021 study | reported no gain from | Gredapos prompting | Conclusion | the last sentence of a paragraph, as its point |
| the Megreda 2022 study | reported no gain from | Gredapos prompting | Introduction | a short sentence of context |
| the Brastom 2023 study | reported a gain from | Gredapos prompting | Experiments > Evaluation Metrics | a contrast with one of the main findings |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-02-01 | the Brastom 2023 study: tasks evaluated | 10 | tasks | table |
| R-llm-02-02 | the Brastom 2023 study: test set size | 4100 | n | table |
| R-llm-02-03 | the Brastom 2023 study: GPU time | 348 | GPU-h | table |
| R-llm-02-04 | the Brastom 2023 study: human raters | 7 | annotators | table |
| R-llm-02-05 | the Brastom 2023 study: systems compared | 6 | models | table |
| R-llm-02-06 | the Dedrola 2024 study: tasks evaluated | 5 | tasks | table |
| R-llm-02-07 | the Dedrola 2024 study: test set size | 2450 | n | table |
| R-llm-02-08 | the Dedrola 2024 study: GPU time | 484 | GPU-h | table |
| R-llm-02-09 | the Dedrola 2024 study: human raters | 5 | annotators | table |
| R-llm-02-10 | the Dedrola 2024 study: systems compared | 6 | models | table |
| R-llm-02-11 | the Netras 2021 study: tasks evaluated | 14 | tasks | table |
| R-llm-02-12 | the Netras 2021 study: test set size | 7300 | n | table |
| R-llm-02-13 | the Netras 2021 study: GPU time | 736 | GPU-h | table |
| R-llm-02-14 | the Netras 2021 study: human raters | 4 | annotators | table |
| R-llm-02-15 | the Netras 2021 study: systems compared | 9 | models | table |
| R-llm-02-16 | the Megreda 2022 study: tasks evaluated | 11 | tasks | table |
| R-llm-02-17 | the Megreda 2022 study: test set size | 900 | n | table |
| R-llm-02-18 | the Megreda 2022 study: GPU time | 576 | GPU-h | table |
| R-llm-02-19 | the Megreda 2022 study: human raters | 5 | annotators | table |
| R-llm-02-20 | the Megreda 2022 study: systems compared | 5 | models | table |
| R-llm-02-21 | the Brastom 2023 study / Bruke retrieval: baseline accuracy | 81.4 | % | table |
| R-llm-02-22 | the Brastom 2023 study / Bruke retrieval: accuracy with the method | 83.9 | % | table |
| R-llm-02-23 | the Brastom 2023 study / Bruke retrieval: accuracy | 2.5 | % | table |
| R-llm-02-24 | the Brastom 2023 study / Bruke retrieval: 95% CI lower bound | 0.5 | % | table |
| R-llm-02-25 | the Brastom 2023 study / Bruke retrieval: 95% CI upper bound | 4.4 | % | table |
| R-llm-02-26 | the Dedrola 2024 study / Bruke retrieval: baseline accuracy | 46.2 | % | table |
| R-llm-02-27 | the Dedrola 2024 study / Bruke retrieval: accuracy with the method | 54.4 | % | table |
| R-llm-02-28 | the Dedrola 2024 study / Bruke retrieval: accuracy | 8.2 | % | table |
| R-llm-02-29 | the Dedrola 2024 study / Bruke retrieval: 95% CI lower bound | 6.2 | % | table |
| R-llm-02-30 | the Dedrola 2024 study / Bruke retrieval: 95% CI upper bound | 10.3 | % | table |
| R-llm-02-31 | the Netras 2021 study / Gredapos prompting: baseline accuracy | 51.4 | % | table |
| R-llm-02-32 | the Netras 2021 study / Gredapos prompting: accuracy with the method | 51.8 | % | table |
| R-llm-02-33 | the Netras 2021 study / Gredapos prompting: accuracy | 0.4 | % | table |
| R-llm-02-34 | the Netras 2021 study / Gredapos prompting: 95% CI lower bound | -0.8 | % | table |
| R-llm-02-35 | the Netras 2021 study / Gredapos prompting: 95% CI upper bound | 1.5 | % | table |
| R-llm-02-36 | the Megreda 2022 study / Gredapos prompting: baseline accuracy | 67.3 | % | table |
| R-llm-02-37 | the Megreda 2022 study / Gredapos prompting: accuracy with the method | 66.8 | % | table |
| R-llm-02-38 | the Megreda 2022 study / Gredapos prompting: accuracy | -0.5 | % | table |
| R-llm-02-39 | the Megreda 2022 study / Gredapos prompting: 95% CI lower bound | -4.0 | % | table |
| R-llm-02-40 | the Megreda 2022 study / Gredapos prompting: 95% CI upper bound | 3.1 | % | table |
| R-llm-02-41 | the Brastom 2023 study / Gredapos prompting: baseline accuracy | 32.1 | % | table |
| R-llm-02-42 | the Brastom 2023 study / Gredapos prompting: accuracy with the method | 35.2 | % | table |
| R-llm-02-43 | the Brastom 2023 study / Gredapos prompting: accuracy | 3.1 | % | table |
| R-llm-02-44 | the Brastom 2023 study / Gredapos prompting: 95% CI lower bound | 1.2 | % | table |
| R-llm-02-45 | the Brastom 2023 study / Gredapos prompting: 95% CI upper bound | 5.0 | % | table |
| R-llm-02-46 | mean gain (inverse-variance) for Bruke retrieval (2 studies): estimate | 5.2 | % | table |
| R-llm-02-47 | mean gain (inverse-variance) for Bruke retrieval (2 studies): 95% CI lower bound | 3.8 | % | table |
| R-llm-02-48 | mean gain (inverse-variance) for Bruke retrieval (2 studies): 95% CI upper bound | 6.6 | % | table |
| R-llm-02-49 | mean gain (inverse-variance) for Bruke retrieval (2 studies): heterogeneity I² | 93.6 | % | table |
| R-llm-02-50 | mean gain (inverse-variance) for Gredapos prompting (3 studies): estimate | 1.0 | % | table |
| R-llm-02-51 | mean gain (inverse-variance) for Gredapos prompting (3 studies): 95% CI lower bound | 0.1 | % | table |
| R-llm-02-52 | mean gain (inverse-variance) for Gredapos prompting (3 studies): 95% CI upper bound | 2.0 | % | table |
| R-llm-02-53 | mean gain (inverse-variance) for Gredapos prompting (3 studies): heterogeneity I² | 68.9 | % | table |

## 5. Tables to build (exactly 3; this paper's own designs)
* Table 1, in section "The case of Gredapos prompting": Setup of each study (one row per study). Layout: one row per study. Numbers rows ending in: 01, 06, 11, 16, 02, 07, 12, 17, 03, 08, 13, 18, 04, 09, 14, 19.
* Table 2, in section "Evidence on Bruke retrieval": Systems compared by study. Layout: one row per study. Numbers rows ending in: 05, 10, 15, 20.
* Table 3, in section "Evidence on Bruke retrieval": Effect estimates: accuracy. Layout: one row per study and object; one cell per estimate written as `estimate (lower to upper)`, with the word "to". Numbers rows ending in: 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Brastom 2023 study on Bruke retrieval.
* **Introduction**: the question (Does the retrieval-based method Bruke provide consistent gains across different model sizes on the Tilutron-Topic benchmark?); the finding of the Brastom 2023 study on Bruke retrieval, as a sentence that first gives the setup, then the finding; the finding of the Megreda 2022 study on Gredapos prompting, as a short sentence of context.
* **Methodology**: the finding of the Dedrola 2024 study on Bruke retrieval, as a short sentence of context.
* **Experiments > Evaluation Metrics**: the finding of the Brastom 2023 study on Gredapos prompting, as a contrast with one of the main findings.
* **The case of Gredapos prompting**: Table 1.
* **Evidence on Bruke retrieval**: Table 2; Table 3.
* **Conclusion**: the finding of the Netras 2021 study on Gredapos prompting, as the last sentence of a paragraph, as its point; the conclusion (While the baseline study establishes a floor for the 7B model, the 13B model benefits significantly from retrieval-augmented context, suggesting that larger models leverage external semantic cues more effectively for topic distinctness.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
