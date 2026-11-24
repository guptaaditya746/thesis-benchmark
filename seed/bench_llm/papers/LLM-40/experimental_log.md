# Experimental Log

## 1. Setting
* **Paper type:** a re-analysis of published evaluation results.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** Why do different studies report contradictory findings regarding the effectiveness of the Gofabran decoding method in code generation?
* **Main conclusion to support:** The Gofabran decoding method exhibits conflicting effects in code generation, with some studies reporting drops and others reporting gains, suggesting that the method's efficacy is context-dependent.

## 2. Sources
### Study
| Name | Short names | Details |
|---|---|---|
| the Dukinal 2025 study | Dukinal 2025 | year: 2025; model: Nimel-13B; benchmark: the Mupadem-QA benchmark; setting: few-shot |
| the Grudes 2022 study | Grudes 2022 | year: 2022; model: Nimel-13B; benchmark: the Donar-Code benchmark; setting: zero-shot |

### Method
| Name | Short names | Details |
|---|---|---|
| Ragrer decoding | Ragrer | family: decoding |
| Kabaso prompting | Kabaso | family: prompting |
| Thoradram retrieval | Thoradram | family: retrieval |
| Gofabran decoding | Gofabran | family: decoding |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Grudes 2022 study | reported a gain from | Thoradram retrieval | Ragrer decoding in the studies | its own sentence |
| the Grudes 2022 study | reported a gain from | Kabaso prompting | Limitations | a short sentence of context |
| the Dukinal 2025 study | reported a drop with | Ragrer decoding | Limitations | its own sentence |
| the Grudes 2022 study | reported a gain from | Ragrer decoding | The studies compared > Experimental Setup | the first sentence of a paragraph |
| the Grudes 2022 study | reported a gain from | Gofabran decoding | Thoradram retrieval | a comparison with another study of the paper |
| the Dukinal 2025 study | reported a drop with | Gofabran decoding | Conclusion | a clause inside a longer sentence about that study |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-40-01 | the Grudes 2022 study: tasks evaluated | 13 | tasks | table |
| R-llm-40-02 | the Grudes 2022 study: systems compared | 8 | models | table |
| R-llm-40-03 | the Grudes 2022 study: test set size | 3950 | n | table |
| R-llm-40-04 | the Dukinal 2025 study: tasks evaluated | 14 | tasks | table |
| R-llm-40-05 | the Dukinal 2025 study: systems compared | 3 | models | table |
| R-llm-40-06 | the Dukinal 2025 study: test set size | 7400 | n | table |
| R-llm-40-07 | the Grudes 2022 study / Thoradram retrieval: baseline accuracy | 57.2 | % | table |
| R-llm-40-08 | the Grudes 2022 study / Thoradram retrieval: accuracy with the method | 66.0 | % | table |
| R-llm-40-09 | the Grudes 2022 study / Thoradram retrieval: accuracy | 8.8 | % | table |
| R-llm-40-10 | the Grudes 2022 study / Thoradram retrieval: 95% CI lower bound | 7.3 | % | table |
| R-llm-40-11 | the Grudes 2022 study / Thoradram retrieval: 95% CI upper bound | 10.2 | % | table |
| R-llm-40-12 | the Grudes 2022 study / Kabaso prompting: baseline accuracy | 47.1 | % | table |
| R-llm-40-13 | the Grudes 2022 study / Kabaso prompting: accuracy with the method | 55.0 | % | table |
| R-llm-40-14 | the Grudes 2022 study / Kabaso prompting: accuracy | 7.9 | % | table |
| R-llm-40-15 | the Grudes 2022 study / Kabaso prompting: 95% CI lower bound | 6.4 | % | table |
| R-llm-40-16 | the Grudes 2022 study / Kabaso prompting: 95% CI upper bound | 9.3 | % | table |
| R-llm-40-17 | the Dukinal 2025 study / Ragrer decoding: baseline accuracy | 76.4 | % | table |
| R-llm-40-18 | the Dukinal 2025 study / Ragrer decoding: accuracy with the method | 74.6 | % | table |
| R-llm-40-19 | the Dukinal 2025 study / Ragrer decoding: accuracy | -1.8 | % | table |
| R-llm-40-20 | the Dukinal 2025 study / Ragrer decoding: 95% CI lower bound | -2.9 | % | table |
| R-llm-40-21 | the Dukinal 2025 study / Ragrer decoding: 95% CI upper bound | -0.7 | % | table |
| R-llm-40-22 | the Grudes 2022 study / Ragrer decoding: baseline accuracy | 57.4 | % | table |
| R-llm-40-23 | the Grudes 2022 study / Ragrer decoding: accuracy with the method | 60.1 | % | table |
| R-llm-40-24 | the Grudes 2022 study / Ragrer decoding: accuracy | 2.7 | % | table |
| R-llm-40-25 | the Grudes 2022 study / Ragrer decoding: 95% CI lower bound | 1.2 | % | table |
| R-llm-40-26 | the Grudes 2022 study / Ragrer decoding: 95% CI upper bound | 4.1 | % | table |
| R-llm-40-27 | the Grudes 2022 study / Gofabran decoding: baseline accuracy | 44.7 | % | table |
| R-llm-40-28 | the Grudes 2022 study / Gofabran decoding: accuracy with the method | 53.7 | % | table |
| R-llm-40-29 | the Grudes 2022 study / Gofabran decoding: accuracy | 9.0 | % | table |
| R-llm-40-30 | the Grudes 2022 study / Gofabran decoding: 95% CI lower bound | 7.5 | % | table |
| R-llm-40-31 | the Grudes 2022 study / Gofabran decoding: 95% CI upper bound | 10.4 | % | table |
| R-llm-40-32 | the Dukinal 2025 study / Gofabran decoding: baseline accuracy | 65.2 | % | table |
| R-llm-40-33 | the Dukinal 2025 study / Gofabran decoding: accuracy with the method | 63.5 | % | table |
| R-llm-40-34 | the Dukinal 2025 study / Gofabran decoding: accuracy | -1.7 | % | table |
| R-llm-40-35 | the Dukinal 2025 study / Gofabran decoding: 95% CI lower bound | -2.8 | % | table |
| R-llm-40-36 | the Dukinal 2025 study / Gofabran decoding: 95% CI upper bound | -0.6 | % | table |
| R-llm-40-37 | mean gain (inverse-variance) for Ragrer decoding (2 studies): estimate | -0.2 | % | table |
| R-llm-40-38 | mean gain (inverse-variance) for Ragrer decoding (2 studies): 95% CI lower bound | -1.0 | % | table |
| R-llm-40-39 | mean gain (inverse-variance) for Ragrer decoding (2 studies): 95% CI upper bound | 0.7 | % | table |
| R-llm-40-40 | mean gain (inverse-variance) for Ragrer decoding (2 studies): heterogeneity I² | 95.7 | % | table |
| R-llm-40-41 | mean gain (inverse-variance) for Gofabran decoding (2 studies): estimate | 2.2 | % | table |
| R-llm-40-42 | mean gain (inverse-variance) for Gofabran decoding (2 studies): 95% CI lower bound | 1.3 | % | table |
| R-llm-40-43 | mean gain (inverse-variance) for Gofabran decoding (2 studies): 95% CI upper bound | 3.1 | % | table |
| R-llm-40-44 | mean gain (inverse-variance) for Gofabran decoding (2 studies): heterogeneity I² | 99.2 | % | table |

## 5. Tables to build (exactly 3; this paper's own designs)
* Table 1, in section "Related Work": How the studies were set up. Layout: one row per study, sorted by year or size. Numbers rows ending in: 01, 04, 02, 05, 03, 06.
* Table 2, in section "The case of Gofabran decoding > Data Collection": Effect estimates: accuracy. Layout: one row per study and object; the estimate and the two CI bounds in three columns. Numbers rows ending in: 07, 08, 09, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36.
* Table 3, in section "The studies compared > Experimental Setup": Summary across studies. Layout: one row per pooled object. Numbers rows ending in: 37, 38, 39, 40, 41, 42, 43, 44.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Grudes 2022 study on Ragrer decoding.
* **Introduction**: the question (Why do different studies report contradictory findings regarding the effectiveness of the Gofabran decoding method in code generation?).
* **Related Work**: Table 1.
* **The case of Gofabran decoding > Data Collection**: Table 2.
* **Thoradram retrieval**: the finding of the Grudes 2022 study on Gofabran decoding, as a comparison with another study of the paper.
* **Ragrer decoding in the studies**: the finding of the Grudes 2022 study on Thoradram retrieval, as its own sentence.
* **The studies compared > Experimental Setup**: Table 3; the finding of the Grudes 2022 study on Ragrer decoding, as the first sentence of a paragraph.
* **Conclusion**: the finding of the Dukinal 2025 study on Gofabran decoding, as a clause inside a longer sentence about that study.
* **Limitations**: the finding of the Grudes 2022 study on Kabaso prompting, as a short sentence of context; the finding of the Dukinal 2025 study on Ragrer decoding, as its own sentence; the conclusion (The Gofabran decoding method exhibits conflicting effects in code generation, with some studies reporting drops and others reporting gains, suggesting that the method's efficacy is context-dependent.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
