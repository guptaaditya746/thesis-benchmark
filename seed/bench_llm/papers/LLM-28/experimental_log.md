# Experimental Log

## 1. Setting
* **Paper type:** a position paper backed by pooled evidence.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** The reliability of reported gains for prompting and retrieval methods across different benchmarks and the difficulty of replicating early findings.
* **Main conclusion to support:** While Kabaso prompting consistently shows gains in few-shot multi-hop QA, Thoradram retrieval's effectiveness in code generation is less stable, and early findings on decoding methods are often not replicated in subsequent studies.

## 2. Sources
### Method
| Name | Short names | Details |
|---|---|---|
| Kabaso prompting | Kabaso | family: prompting |
| Thoradram retrieval | Thoradram | family: retrieval |
| Thetran prompting | Thetran | family: prompting |

### Study
| Name | Short names | Details |
|---|---|---|
| the Rokrar 2025 study | Rokrar 2025 | year: 2025; model: Thipom-7B; benchmark: the Vofal-Math benchmark; setting: zero-shot |
| the Brastom 2021 study | Brastom 2021 | year: 2021; model: Nimel-13B; benchmark: the Vofal-Math benchmark; setting: few-shot |
| the Bruke 2019 study | Bruke 2019 | year: 2019; model: Thipom-7B; benchmark: the Donar-Code benchmark; setting: zero-shot |
| the Vomobral 2025 study | Vomobral 2025 | year: 2025; model: Thipom-7B; benchmark: the Donar-Code benchmark; setting: zero-shot |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Brastom 2021 study | reported a gain from | Thetran prompting | Introduction | a contrast with one of the main findings |
| the Brastom 2021 study | reported a gain from | Kabaso prompting | Kabaso prompting: what the studies show | its own sentence |
| the Vomobral 2025 study | failed to replicate | the Bruke 2019 study | Studies on the Bruke 2019 study | the last sentence of a paragraph, as its point |
| the Vomobral 2025 study | reported a gain from | Kabaso prompting | Studies on the Bruke 2019 study | a contrast with one of the main findings |
| the Vomobral 2025 study | reported a gain from | Thoradram retrieval | Introduction | a sentence that first gives the setup, then the finding |
| the Rokrar 2025 study | failed to replicate | the Bruke 2019 study | Kabaso prompting: what the studies show | its own sentence |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-28-01 | the Brastom 2021 study: runs per setting | 1 | n | table |
| R-llm-28-02 | the Brastom 2021 study: human raters | 7 | annotators | table |
| R-llm-28-03 | the Brastom 2021 study: evaluation examples | 2350 | n | table |
| R-llm-28-04 | the Vomobral 2025 study: runs per setting | 3 | n | table |
| R-llm-28-05 | the Vomobral 2025 study: human raters | 7 | annotators | table |
| R-llm-28-06 | the Vomobral 2025 study: evaluation examples | 3700 | n | table |
| R-llm-28-07 | the Bruke 2019 study: runs per setting | 3 | n | table |
| R-llm-28-08 | the Bruke 2019 study: human raters | 7 | annotators | table |
| R-llm-28-09 | the Bruke 2019 study: evaluation examples | 2800 | n | table |
| R-llm-28-10 | the Rokrar 2025 study: runs per setting | 3 | n | table |
| R-llm-28-11 | the Rokrar 2025 study: human raters | 2 | annotators | table |
| R-llm-28-12 | the Rokrar 2025 study: evaluation examples | 8600 | n | table |
| R-llm-28-13 | the Brastom 2021 study / Thetran prompting: baseline accuracy | 70.7 | % | table |
| R-llm-28-14 | the Brastom 2021 study / Thetran prompting: accuracy with the method | 79.3 | % | table |
| R-llm-28-15 | the Brastom 2021 study / Thetran prompting: accuracy | 8.6 | % | table |
| R-llm-28-16 | the Brastom 2021 study / Thetran prompting: 95% CI lower bound | 6.0 | % | table |
| R-llm-28-17 | the Brastom 2021 study / Thetran prompting: 95% CI upper bound | 11.2 | % | table |
| R-llm-28-18 | the Brastom 2021 study / Kabaso prompting: baseline accuracy | 45.2 | % | table |
| R-llm-28-19 | the Brastom 2021 study / Kabaso prompting: accuracy with the method | 54.2 | % | table |
| R-llm-28-20 | the Brastom 2021 study / Kabaso prompting: accuracy | 9.0 | % | table |
| R-llm-28-21 | the Brastom 2021 study / Kabaso prompting: 95% CI lower bound | 6.5 | % | table |
| R-llm-28-22 | the Brastom 2021 study / Kabaso prompting: 95% CI upper bound | 11.6 | % | table |
| R-llm-28-23 | the Vomobral 2025 study / Kabaso prompting: baseline accuracy | 37.7 | % | table |
| R-llm-28-24 | the Vomobral 2025 study / Kabaso prompting: accuracy with the method | 42.5 | % | table |
| R-llm-28-25 | the Vomobral 2025 study / Kabaso prompting: accuracy | 4.8 | % | table |
| R-llm-28-26 | the Vomobral 2025 study / Kabaso prompting: 95% CI lower bound | 3.0 | % | table |
| R-llm-28-27 | the Vomobral 2025 study / Kabaso prompting: 95% CI upper bound | 6.5 | % | table |
| R-llm-28-28 | the Vomobral 2025 study / Thoradram retrieval: baseline accuracy | 35.3 | % | table |
| R-llm-28-29 | the Vomobral 2025 study / Thoradram retrieval: accuracy with the method | 44.5 | % | table |
| R-llm-28-30 | the Vomobral 2025 study / Thoradram retrieval: accuracy | 9.2 | % | table |
| R-llm-28-31 | the Vomobral 2025 study / Thoradram retrieval: 95% CI lower bound | 7.4 | % | table |
| R-llm-28-32 | the Vomobral 2025 study / Thoradram retrieval: 95% CI upper bound | 11.0 | % | table |
| R-llm-28-33 | mean gain (inverse-variance) for Kabaso prompting (2 studies): estimate | 6.1 | % | table |
| R-llm-28-34 | mean gain (inverse-variance) for Kabaso prompting (2 studies): 95% CI lower bound | 4.7 | % | table |
| R-llm-28-35 | mean gain (inverse-variance) for Kabaso prompting (2 studies): 95% CI upper bound | 7.6 | % | table |
| R-llm-28-36 | mean gain (inverse-variance) for Kabaso prompting (2 studies): heterogeneity I² | 85.9 | % | table |

## 5. Tables to build (exactly 2; this paper's own designs)
* Table 1, in section "Thoradram retrieval": Setup and results side by side. Layout: one row per study: its setup columns, then its effect; the estimate and the two CI bounds in three columns. Numbers rows ending in: 01, 04, 07, 10, 02, 05, 08, 11, 03, 06, 09, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32.
* Table 2, in section "Kabaso prompting: what the studies show": Pooled values. Layout: one row per pooled object. Numbers rows ending in: 33, 34, 35, 36.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Vomobral 2025 study on Thoradram retrieval.
* **Introduction**: the question (The reliability of reported gains for prompting and retrieval methods across different benchmarks and the difficulty of replicating early findings.); the finding of the Brastom 2021 study on Thetran prompting, as a contrast with one of the main findings; the finding of the Vomobral 2025 study on Thoradram retrieval, as a sentence that first gives the setup, then the finding.
* **Thoradram retrieval**: Table 1.
* **Studies on the Bruke 2019 study**: the finding of the Vomobral 2025 study on the Bruke 2019 study, as the last sentence of a paragraph, as its point; the finding of the Vomobral 2025 study on Kabaso prompting, as a contrast with one of the main findings.
* **Kabaso prompting: what the studies show**: Table 2; the finding of the Brastom 2021 study on Kabaso prompting, as its own sentence; the finding of the Rokrar 2025 study on the Bruke 2019 study, as its own sentence.
* **Conclusion**: the conclusion (While Kabaso prompting consistently shows gains in few-shot multi-hop QA, Thoradram retrieval's effectiveness in code generation is less stable, and early findings on decoding methods are often not replicated in subsequent studies.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
