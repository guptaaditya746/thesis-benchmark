# Experimental Log

## 1. Setting
* **Paper type:** a re-analysis of published evaluation results.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** Inconsistencies in the reported effectiveness of neural keyword extraction methods across different models and evaluation settings.
* **Main conclusion to support:** The performance of neural keyword extraction methods is unstable, with recent studies failing to replicate earlier gains and reporting no significant improvement over baselines.

## 2. Sources
### Method
| Name | Short names | Details |
|---|---|---|
| Grihafen extraction | Grihafen | family: graph-based; summary: builds a co-occurrence graph of terms in a document and ranks them by centrality to select keywords |
| Trikrirol extraction | Trikrirol | family: neural; summary: uses a transformer encoder to score each token for its likelihood of being a keyword based on context |

### Study
| Name | Short names | Details |
|---|---|---|
| the Thubran 2024 study | Thubran 2024 | year: 2024; model: Farol-13B; benchmark: the Luroper-KW benchmark; setting: zero-shot; summary: re-evaluates the neural method on keyword extraction, finding no clear difference from the baseline score |
| the Litros 2026 study | Litros 2026 | year: 2026; model: Farol-13B; benchmark: the Luroper-KW benchmark; setting: zero-shot; summary: attempts to replicate the results of the 2022 study on the neural method but fails to observe the reported gain |
| the Zatre 2021 study | Zatre 2021 | year: 2021; model: Grogra-7B; benchmark: the Luroper-KW benchmark; setting: zero-shot; summary: evaluates the graph-based method on keyword extraction, finding it outperforms the baseline by 4% F1 |
| the Vapadre 2022 study | Vapadre 2022 | year: 2022; model: Farol-13B; benchmark: the Luroper-KW benchmark; setting: few-shot, 5 examples; summary: tests the neural method on keyword extraction, reporting a significant gain over the zero-shot baseline |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Litros 2026 study | failed to replicate | the Zatre 2021 study | Introduction | a clause in a sentence about a neighbouring study |
| the Litros 2026 study | reported no gain from | Trikrirol extraction | Limitations | the first sentence of a paragraph |
| the Thubran 2024 study | reported no gain from | Grihafen extraction | Limitations | a clause in a sentence about a neighbouring study |
| the Litros 2026 study | failed to replicate | the Vapadre 2022 study | Conclusion | the first sentence of a paragraph |
| the Thubran 2024 study | reported no gain from | Trikrirol extraction | Related Work | the last sentence of a paragraph, as its point |
| the Vapadre 2022 study | reported a gain from | Trikrirol extraction | Experiments > Experimental Setup | a contrast with one of the main findings |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-43-01 | the Litros 2026 study: human raters | 6 | annotators | table |
| R-llm-43-02 | the Litros 2026 study: compute budget | 228 | GPU-h | table |
| R-llm-43-03 | the Litros 2026 study: systems compared | 6 | models | table |
| R-llm-43-04 | the Litros 2026 study: evaluation examples | 4850 | n | table |
| R-llm-43-05 | the Zatre 2021 study: human raters | 6 | annotators | table |
| R-llm-43-06 | the Zatre 2021 study: compute budget | 424 | GPU-h | table |
| R-llm-43-07 | the Zatre 2021 study: systems compared | 8 | models | table |
| R-llm-43-08 | the Zatre 2021 study: evaluation examples | 6900 | n | table |
| R-llm-43-09 | the Thubran 2024 study: human raters | 7 | annotators | table |
| R-llm-43-10 | the Thubran 2024 study: compute budget | 186 | GPU-h | table |
| R-llm-43-11 | the Thubran 2024 study: systems compared | 8 | models | table |
| R-llm-43-12 | the Thubran 2024 study: evaluation examples | 6450 | n | table |
| R-llm-43-13 | the Vapadre 2022 study: human raters | 5 | annotators | table |
| R-llm-43-14 | the Vapadre 2022 study: compute budget | 668 | GPU-h | table |
| R-llm-43-15 | the Vapadre 2022 study: systems compared | 8 | models | table |
| R-llm-43-16 | the Vapadre 2022 study: evaluation examples | 5600 | n | table |
| R-llm-43-17 | the Litros 2026 study / Trikrirol extraction: baseline accuracy | 71.7 | % | table |
| R-llm-43-18 | the Litros 2026 study / Trikrirol extraction: accuracy with the method | 71.5 | % | table |
| R-llm-43-19 | the Litros 2026 study / Trikrirol extraction: accuracy | -0.2 | % | table |
| R-llm-43-20 | the Litros 2026 study / Trikrirol extraction: 95% CI lower bound | -1.6 | % | table |
| R-llm-43-21 | the Litros 2026 study / Trikrirol extraction: 95% CI upper bound | 1.2 | % | table |
| R-llm-43-22 | the Thubran 2024 study / Grihafen extraction: baseline accuracy | 51.5 | % | table |
| R-llm-43-23 | the Thubran 2024 study / Grihafen extraction: accuracy with the method | 51.8 | % | table |
| R-llm-43-24 | the Thubran 2024 study / Grihafen extraction: accuracy | 0.3 | % | table |
| R-llm-43-25 | the Thubran 2024 study / Grihafen extraction: 95% CI lower bound | -0.9 | % | table |
| R-llm-43-26 | the Thubran 2024 study / Grihafen extraction: 95% CI upper bound | 1.5 | % | table |
| R-llm-43-27 | the Thubran 2024 study / Trikrirol extraction: baseline accuracy | 51.2 | % | table |
| R-llm-43-28 | the Thubran 2024 study / Trikrirol extraction: accuracy with the method | 50.9 | % | table |
| R-llm-43-29 | the Thubran 2024 study / Trikrirol extraction: accuracy | -0.3 | % | table |
| R-llm-43-30 | the Thubran 2024 study / Trikrirol extraction: 95% CI lower bound | -1.5 | % | table |
| R-llm-43-31 | the Thubran 2024 study / Trikrirol extraction: 95% CI upper bound | 0.9 | % | table |
| R-llm-43-32 | the Vapadre 2022 study / Trikrirol extraction: baseline accuracy | 50.3 | % | table |
| R-llm-43-33 | the Vapadre 2022 study / Trikrirol extraction: accuracy with the method | 54.9 | % | table |
| R-llm-43-34 | the Vapadre 2022 study / Trikrirol extraction: accuracy | 4.6 | % | table |
| R-llm-43-35 | the Vapadre 2022 study / Trikrirol extraction: 95% CI lower bound | 3.4 | % | table |
| R-llm-43-36 | the Vapadre 2022 study / Trikrirol extraction: 95% CI upper bound | 5.9 | % | table |
| R-llm-43-37 | mean gain (inverse-variance) for Trikrirol extraction (3 studies): estimate | 1.4 | % | table |
| R-llm-43-38 | mean gain (inverse-variance) for Trikrirol extraction (3 studies): 95% CI lower bound | 0.7 | % | table |
| R-llm-43-39 | mean gain (inverse-variance) for Trikrirol extraction (3 studies): 95% CI upper bound | 2.2 | % | table |
| R-llm-43-40 | mean gain (inverse-variance) for Trikrirol extraction (3 studies): heterogeneity I² | 94.7 | % | table |

## 5. Tables to build (exactly 3; this paper's own designs)
* Table 1, in section "Experiments > Experimental Setup": How the studies were set up. Layout: one row per study, sorted by year or size. Numbers rows ending in: 01, 05, 09, 13, 02, 06, 10, 14.
* Table 2, in section "Experiments > Experimental Setup": The studies at a glance. Layout: one row per study, sorted by year or size. Numbers rows ending in: 03, 07, 11, 15, 04, 08, 12, 16.
* Table 3, in section "Experiments > Experimental Setup": accuracy with 95% CI. Layout: one row per study and object; the estimate and the two CI bounds in three columns. Numbers rows ending in: 17, 18, 19, 20, 21, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 22, 23, 24, 25, 26, 37, 38, 39, 40.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Conflict
* the Thubran 2024 study (reported no gain from) and the Vapadre 2022 study (reported a gain from) disagree about Trikrirol extraction.

## 7. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Litros 2026 study on Trikrirol extraction.
* **Introduction**: the question (Inconsistencies in the reported effectiveness of neural keyword extraction methods across different models and evaluation settings.); the finding of the Litros 2026 study on the Zatre 2021 study, as a clause in a sentence about a neighbouring study.
* **Related Work**: the finding of the Thubran 2024 study on Trikrirol extraction, as the last sentence of a paragraph, as its point.
* **Experiments > Experimental Setup**: Table 1; Table 2; Table 3; the finding of the Vapadre 2022 study on Trikrirol extraction, as a contrast with one of the main findings.
* **Conclusion**: the finding of the Litros 2026 study on the Vapadre 2022 study, as the first sentence of a paragraph.
* **Limitations**: the finding of the Litros 2026 study on Trikrirol extraction, as the first sentence of a paragraph; the finding of the Thubran 2024 study on Grihafen extraction, as a clause in a sentence about a neighbouring study; the conclusion (The performance of neural keyword extraction methods is unstable, with recent studies failing to replicate earlier gains and reporting no significant improvement over baselines.).

## 8. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
