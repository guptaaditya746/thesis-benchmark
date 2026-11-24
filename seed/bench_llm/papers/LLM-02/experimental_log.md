# Experimental Log

## 1. Setting
* **Paper type:** a re-analysis of published evaluation results.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** Whether prompting techniques provide consistent gains in arithmetic tasks.
* **Main conclusion to support:** Prompting methods such as Thetran and Kabaso yield mixed results, with Thetran showing no gain in zero-shot settings but Kabaso providing a clear benefit in few-shot contexts.

## 2. Sources
### Study
| Name | Short names | Details |
|---|---|---|
| the Rakes 2023 study | Rakes 2023 | year: 2023; model: Nimel-13B; benchmark: the Vofal-Math benchmark; setting: few-shot |
| the Mitra 2023 study | Mitra 2023 | year: 2023; model: Nodrana-70B; benchmark: the Mupadem-QA benchmark; setting: zero-shot |
| the Tekos 2025 study | Tekos 2025 | year: 2025; model: Thipom-7B; benchmark: the Mupadem-QA benchmark; setting: zero-shot |
| the Nodabril 2023 study | Nodabril 2023 | year: 2023; model: Nimel-13B; benchmark: the Donar-Code benchmark; setting: few-shot |
| the Rokrar 2025 study | Rokrar 2025 | year: 2025; model: Thipom-7B; benchmark: the Vofal-Math benchmark; setting: zero-shot |

### Method
| Name | Short names | Details |
|---|---|---|
| Kabaso prompting | Kabaso | family: prompting |
| Thetran prompting | Thetran | family: prompting |
| Thoradram retrieval | Thoradram | family: retrieval |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Rokrar 2025 study | reported a gain from | Kabaso prompting | Introduction | a sentence that first gives the setup, then the finding |
| the Nodabril 2023 study | reported a gain from | Thoradram retrieval | Methodology | a short sentence of context |
| the Rakes 2023 study | reported no gain from | Thetran prompting | Conclusion | the last sentence of a paragraph, as its point |
| the Rakes 2023 study | reported a gain from | Thoradram retrieval | Introduction | its own sentence |
| the Tekos 2025 study | reported a gain from | Kabaso prompting | Introduction | a sentence in a list-like run of studies (still prose) |
| the Mitra 2023 study | reported no gain from | Thetran prompting | Introduction | its own sentence |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-02-01 | the Rokrar 2025 study: tasks evaluated | 12 | tasks | table |
| R-llm-02-02 | the Rokrar 2025 study: test set size | 8600 | n | table |
| R-llm-02-03 | the Rokrar 2025 study: GPU time | 356 | GPU-h | table |
| R-llm-02-04 | the Rokrar 2025 study: human raters | 2 | annotators | table |
| R-llm-02-05 | the Rokrar 2025 study: systems compared | 3 | models | table |
| R-llm-02-06 | the Nodabril 2023 study: tasks evaluated | 14 | tasks | table |
| R-llm-02-07 | the Nodabril 2023 study: test set size | 6100 | n | table |
| R-llm-02-08 | the Nodabril 2023 study: GPU time | 114 | GPU-h | table |
| R-llm-02-09 | the Nodabril 2023 study: human raters | 7 | annotators | table |
| R-llm-02-10 | the Nodabril 2023 study: systems compared | 4 | models | table |
| R-llm-02-11 | the Rakes 2023 study: tasks evaluated | 7 | tasks | table |
| R-llm-02-12 | the Rakes 2023 study: test set size | 6000 | n | table |
| R-llm-02-13 | the Rakes 2023 study: GPU time | 534 | GPU-h | table |
| R-llm-02-14 | the Rakes 2023 study: human raters | 2 | annotators | table |
| R-llm-02-15 | the Rakes 2023 study: systems compared | 8 | models | table |
| R-llm-02-16 | the Tekos 2025 study: tasks evaluated | 6 | tasks | table |
| R-llm-02-17 | the Tekos 2025 study: test set size | 2000 | n | table |
| R-llm-02-18 | the Tekos 2025 study: GPU time | 864 | GPU-h | table |
| R-llm-02-19 | the Tekos 2025 study: human raters | 2 | annotators | table |
| R-llm-02-20 | the Tekos 2025 study: systems compared | 4 | models | table |
| R-llm-02-21 | the Mitra 2023 study: tasks evaluated | 12 | tasks | table |
| R-llm-02-22 | the Mitra 2023 study: test set size | 1800 | n | table |
| R-llm-02-23 | the Mitra 2023 study: GPU time | 440 | GPU-h | table |
| R-llm-02-24 | the Mitra 2023 study: human raters | 7 | annotators | table |
| R-llm-02-25 | the Mitra 2023 study: systems compared | 9 | models | table |
| R-llm-02-26 | the Rokrar 2025 study / Kabaso prompting: baseline accuracy | 57.0 | % | table |
| R-llm-02-27 | the Rokrar 2025 study / Kabaso prompting: accuracy with the method | 60.6 | % | table |
| R-llm-02-28 | the Rokrar 2025 study / Kabaso prompting: accuracy | 3.6 | % | table |
| R-llm-02-29 | the Rokrar 2025 study / Kabaso prompting: 95% CI lower bound | 2.1 | % | table |
| R-llm-02-30 | the Rokrar 2025 study / Kabaso prompting: 95% CI upper bound | 5.0 | % | table |
| R-llm-02-31 | the Nodabril 2023 study / Thoradram retrieval: baseline accuracy | 32.5 | % | table |
| R-llm-02-32 | the Nodabril 2023 study / Thoradram retrieval: accuracy with the method | 37.2 | % | table |
| R-llm-02-33 | the Nodabril 2023 study / Thoradram retrieval: accuracy | 4.7 | % | table |
| R-llm-02-34 | the Nodabril 2023 study / Thoradram retrieval: 95% CI lower bound | 3.3 | % | table |
| R-llm-02-35 | the Nodabril 2023 study / Thoradram retrieval: 95% CI upper bound | 6.2 | % | table |
| R-llm-02-36 | the Rakes 2023 study / Thetran prompting: baseline accuracy | 45.0 | % | table |
| R-llm-02-37 | the Rakes 2023 study / Thetran prompting: accuracy with the method | 44.8 | % | table |
| R-llm-02-38 | the Rakes 2023 study / Thetran prompting: accuracy | -0.2 | % | table |
| R-llm-02-39 | the Rakes 2023 study / Thetran prompting: 95% CI lower bound | -1.8 | % | table |
| R-llm-02-40 | the Rakes 2023 study / Thetran prompting: 95% CI upper bound | 1.3 | % | table |
| R-llm-02-41 | the Rakes 2023 study / Thoradram retrieval: baseline accuracy | 57.8 | % | table |
| R-llm-02-42 | the Rakes 2023 study / Thoradram retrieval: accuracy with the method | 64.7 | % | table |
| R-llm-02-43 | the Rakes 2023 study / Thoradram retrieval: accuracy | 6.9 | % | table |
| R-llm-02-44 | the Rakes 2023 study / Thoradram retrieval: 95% CI lower bound | 5.3 | % | table |
| R-llm-02-45 | the Rakes 2023 study / Thoradram retrieval: 95% CI upper bound | 8.5 | % | table |
| R-llm-02-46 | the Tekos 2025 study / Kabaso prompting: baseline accuracy | 80.0 | % | table |
| R-llm-02-47 | the Tekos 2025 study / Kabaso prompting: accuracy with the method | 86.7 | % | table |
| R-llm-02-48 | the Tekos 2025 study / Kabaso prompting: accuracy | 6.7 | % | table |
| R-llm-02-49 | the Tekos 2025 study / Kabaso prompting: 95% CI lower bound | 4.6 | % | table |
| R-llm-02-50 | the Tekos 2025 study / Kabaso prompting: 95% CI upper bound | 8.8 | % | table |
| R-llm-02-51 | the Mitra 2023 study / Thetran prompting: baseline accuracy | 53.6 | % | table |
| R-llm-02-52 | the Mitra 2023 study / Thetran prompting: accuracy with the method | 54.0 | % | table |
| R-llm-02-53 | the Mitra 2023 study / Thetran prompting: accuracy | 0.4 | % | table |
| R-llm-02-54 | the Mitra 2023 study / Thetran prompting: 95% CI lower bound | -2.0 | % | table |
| R-llm-02-55 | the Mitra 2023 study / Thetran prompting: 95% CI upper bound | 2.8 | % | table |
| R-llm-02-56 | mean gain (inverse-variance) for Kabaso prompting (2 studies): estimate | 4.6 | % | table |
| R-llm-02-57 | mean gain (inverse-variance) for Kabaso prompting (2 studies): 95% CI lower bound | 3.4 | % | table |
| R-llm-02-58 | mean gain (inverse-variance) for Kabaso prompting (2 studies): 95% CI upper bound | 5.8 | % | table |
| R-llm-02-59 | mean gain (inverse-variance) for Kabaso prompting (2 studies): heterogeneity I² | 82.4 | % | table |
| R-llm-02-60 | mean gain (inverse-variance) for Thoradram retrieval (2 studies): estimate | 5.7 | % | table |
| R-llm-02-61 | mean gain (inverse-variance) for Thoradram retrieval (2 studies): 95% CI lower bound | 4.6 | % | table |
| R-llm-02-62 | mean gain (inverse-variance) for Thoradram retrieval (2 studies): 95% CI upper bound | 6.8 | % | table |
| R-llm-02-63 | mean gain (inverse-variance) for Thoradram retrieval (2 studies): heterogeneity I² | 74.9 | % | table |
| R-llm-02-64 | mean gain (inverse-variance) for Thetran prompting (2 studies): estimate | -0.0 | % | table |
| R-llm-02-65 | mean gain (inverse-variance) for Thetran prompting (2 studies): 95% CI lower bound | -1.3 | % | table |
| R-llm-02-66 | mean gain (inverse-variance) for Thetran prompting (2 studies): 95% CI upper bound | 1.3 | % | table |
| R-llm-02-67 | mean gain (inverse-variance) for Thetran prompting (2 studies): heterogeneity I² | 0.0 | % | table |

## 5. Tables to build (exactly 2; this paper's own designs)
* Table 1, in section "Dataset": Setup of each study (one row per study). Layout: one row per study, sorted by year or size. Numbers rows ending in: 01, 06, 11, 16, 21, 02, 07, 12, 17, 22, 03, 08, 13, 18, 23, 04, 09, 14, 19, 24, 05, 10, 15, 20, 25.
* Table 2, in section "Evidence on Thetran prompting": Reported effects (accuracy). Layout: one row per study and object; the estimate and the two CI bounds in three columns. Numbers rows ending in: 26, 27, 28, 29, 30, 46, 47, 48, 49, 50, 31, 32, 33, 34, 35, 41, 42, 43, 44, 45, 36, 37, 38, 39, 40, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Rakes 2023 study on Thoradram retrieval.
* **Introduction**: the question (Whether prompting techniques provide consistent gains in arithmetic tasks.); the finding of the Rokrar 2025 study on Kabaso prompting, as a sentence that first gives the setup, then the finding; the finding of the Rakes 2023 study on Thoradram retrieval, as its own sentence; the finding of the Tekos 2025 study on Kabaso prompting, as a sentence in a list-like run of studies (still prose); the finding of the Mitra 2023 study on Thetran prompting, as its own sentence.
* **Dataset**: Table 1.
* **Methodology**: the finding of the Nodabril 2023 study on Thoradram retrieval, as a short sentence of context.
* **Evidence on Thetran prompting**: Table 2.
* **Conclusion**: the finding of the Rakes 2023 study on Thetran prompting, as the last sentence of a paragraph, as its point; the conclusion (Prompting methods such as Thetran and Kabaso yield mixed results, with Thetran showing no gain in zero-shot settings but Kabaso providing a clear benefit in few-shot contexts.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
