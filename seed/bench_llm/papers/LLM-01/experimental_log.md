# Experimental Log

## 1. Setting
* **Paper type:** an empirical comparison of reported results.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** The reliability of decoding methods across different model scales and benchmarks.
* **Main conclusion to support:** Decoding methods like Ragrer and Gofabran show inconsistent effects, with Ragrer improving performance on smaller models but degrading it on larger ones.

## 2. Sources
### Method
| Name | Short names | Details |
|---|---|---|
| Ragrer decoding | Ragrer | family: decoding |
| Gofabran decoding | Gofabran | family: decoding |
| Kabaso prompting | Kabaso | family: prompting |

### Study
| Name | Short names | Details |
|---|---|---|
| the Braliram 2023 study | Braliram 2023 | year: 2023; model: Thipom-7B; benchmark: the Mupadem-QA benchmark; setting: zero-shot |
| the Lomakra 2023 study | Lomakra 2023 | year: 2023; model: Thipom-7B; benchmark: the Vofal-Math benchmark; setting: zero-shot |
| the Lofam 2025 study | Lofam 2025 | year: 2025; model: Nimel-13B; benchmark: the Donar-Code benchmark; setting: few-shot |
| the Femem 2023 study | Femem 2023 | year: 2023; model: Thipom-7B; benchmark: the Donar-Code benchmark; setting: zero-shot |
| the Dukinal 2025 study | Dukinal 2025 | year: 2025; model: Nimel-13B; benchmark: the Mupadem-QA benchmark; setting: few-shot |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Dukinal 2025 study | reported a drop with | Gofabran decoding | Ablation Study | a sentence in a list-like run of studies (still prose) |
| the Braliram 2023 study | reported a gain from | Ragrer decoding | Studies on Ragrer decoding | the last sentence of a paragraph, as its point |
| the Braliram 2023 study | reported no gain from | Kabaso prompting | Related Work | a clause inside a longer sentence about that study |
| the Lomakra 2023 study | reported no gain from | Kabaso prompting | Studies on Ragrer decoding | a contrast with one of the main findings |
| the Lofam 2025 study | reported a drop with | Gofabran decoding | Related Work | a sentence that first gives the setup, then the finding |
| the Femem 2023 study | reported a gain from | Ragrer decoding | Studies on Ragrer decoding | a short sentence of context |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-01-01 | the Dukinal 2025 study: models compared | 3 | models | table |
| R-llm-01-02 | the Dukinal 2025 study: seeds | 5 | n | table |
| R-llm-01-03 | the Dukinal 2025 study: evaluation examples | 7400 | n | table |
| R-llm-01-04 | the Braliram 2023 study: models compared | 3 | models | table |
| R-llm-01-05 | the Braliram 2023 study: seeds | 1 | n | table |
| R-llm-01-06 | the Braliram 2023 study: evaluation examples | 3050 | n | table |
| R-llm-01-07 | the Lomakra 2023 study: models compared | 5 | models | table |
| R-llm-01-08 | the Lomakra 2023 study: seeds | 5 | n | table |
| R-llm-01-09 | the Lomakra 2023 study: evaluation examples | 750 | n | table |
| R-llm-01-10 | the Lofam 2025 study: models compared | 8 | models | table |
| R-llm-01-11 | the Lofam 2025 study: seeds | 3 | n | table |
| R-llm-01-12 | the Lofam 2025 study: evaluation examples | 3750 | n | table |
| R-llm-01-13 | the Femem 2023 study: models compared | 3 | models | table |
| R-llm-01-14 | the Femem 2023 study: seeds | 5 | n | table |
| R-llm-01-15 | the Femem 2023 study: evaluation examples | 750 | n | table |
| R-llm-01-16 | the Dukinal 2025 study / Gofabran decoding: baseline accuracy | 65.2 | % | table |
| R-llm-01-17 | the Dukinal 2025 study / Gofabran decoding: accuracy with the method | 63.5 | % | table |
| R-llm-01-18 | the Dukinal 2025 study / Gofabran decoding: accuracy | -1.7 | % | table |
| R-llm-01-19 | the Dukinal 2025 study / Gofabran decoding: 95% CI lower bound | -2.8 | % | table |
| R-llm-01-20 | the Dukinal 2025 study / Gofabran decoding: 95% CI upper bound | -0.6 | % | table |
| R-llm-01-21 | the Braliram 2023 study / Ragrer decoding: baseline accuracy | 34.4 | % | table |
| R-llm-01-22 | the Braliram 2023 study / Ragrer decoding: accuracy with the method | 43.4 | % | table |
| R-llm-01-23 | the Braliram 2023 study / Ragrer decoding: accuracy | 9.0 | % | table |
| R-llm-01-24 | the Braliram 2023 study / Ragrer decoding: 95% CI lower bound | 7.3 | % | table |
| R-llm-01-25 | the Braliram 2023 study / Ragrer decoding: 95% CI upper bound | 10.8 | % | table |
| R-llm-01-26 | the Braliram 2023 study / Kabaso prompting: baseline accuracy | 42.5 | % | table |
| R-llm-01-27 | the Braliram 2023 study / Kabaso prompting: accuracy with the method | 42.4 | % | table |
| R-llm-01-28 | the Braliram 2023 study / Kabaso prompting: accuracy | -0.1 | % | table |
| R-llm-01-29 | the Braliram 2023 study / Kabaso prompting: 95% CI lower bound | -1.9 | % | table |
| R-llm-01-30 | the Braliram 2023 study / Kabaso prompting: 95% CI upper bound | 1.6 | % | table |
| R-llm-01-31 | the Lomakra 2023 study / Kabaso prompting: baseline accuracy | 31.7 | % | table |
| R-llm-01-32 | the Lomakra 2023 study / Kabaso prompting: accuracy with the method | 31.5 | % | table |
| R-llm-01-33 | the Lomakra 2023 study / Kabaso prompting: accuracy | -0.2 | % | table |
| R-llm-01-34 | the Lomakra 2023 study / Kabaso prompting: 95% CI lower bound | -5.0 | % | table |
| R-llm-01-35 | the Lomakra 2023 study / Kabaso prompting: 95% CI upper bound | 4.5 | % | table |
| R-llm-01-36 | the Lofam 2025 study / Gofabran decoding: baseline accuracy | 46.6 | % | table |
| R-llm-01-37 | the Lofam 2025 study / Gofabran decoding: accuracy with the method | 44.5 | % | table |
| R-llm-01-38 | the Lofam 2025 study / Gofabran decoding: accuracy | -2.1 | % | table |
| R-llm-01-39 | the Lofam 2025 study / Gofabran decoding: 95% CI lower bound | -3.7 | % | table |
| R-llm-01-40 | the Lofam 2025 study / Gofabran decoding: 95% CI upper bound | -0.5 | % | table |
| R-llm-01-41 | the Femem 2023 study / Ragrer decoding: baseline accuracy | 55.9 | % | table |
| R-llm-01-42 | the Femem 2023 study / Ragrer decoding: accuracy with the method | 62.2 | % | table |
| R-llm-01-43 | the Femem 2023 study / Ragrer decoding: accuracy | 6.3 | % | table |
| R-llm-01-44 | the Femem 2023 study / Ragrer decoding: 95% CI lower bound | 2.7 | % | table |
| R-llm-01-45 | the Femem 2023 study / Ragrer decoding: 95% CI upper bound | 10.0 | % | table |
| R-llm-01-46 | mean gain (inverse-variance) for Gofabran decoding (2 studies): estimate | -1.8 | % | table |
| R-llm-01-47 | mean gain (inverse-variance) for Gofabran decoding (2 studies): 95% CI lower bound | -2.7 | % | table |
| R-llm-01-48 | mean gain (inverse-variance) for Gofabran decoding (2 studies): 95% CI upper bound | -0.9 | % | table |
| R-llm-01-49 | mean gain (inverse-variance) for Gofabran decoding (2 studies): heterogeneity I² | 0.0 | % | table |
| R-llm-01-50 | mean gain (inverse-variance) for Ragrer decoding (2 studies): estimate | 8.5 | % | table |
| R-llm-01-51 | mean gain (inverse-variance) for Ragrer decoding (2 studies): 95% CI lower bound | 6.9 | % | table |
| R-llm-01-52 | mean gain (inverse-variance) for Ragrer decoding (2 studies): 95% CI upper bound | 10.1 | % | table |
| R-llm-01-53 | mean gain (inverse-variance) for Ragrer decoding (2 studies): heterogeneity I² | 41.5 | % | table |
| R-llm-01-54 | mean gain (inverse-variance) for Kabaso prompting (2 studies): estimate | -0.1 | % | table |
| R-llm-01-55 | mean gain (inverse-variance) for Kabaso prompting (2 studies): 95% CI lower bound | -1.8 | % | table |
| R-llm-01-56 | mean gain (inverse-variance) for Kabaso prompting (2 studies): 95% CI upper bound | 1.5 | % | table |
| R-llm-01-57 | mean gain (inverse-variance) for Kabaso prompting (2 studies): heterogeneity I² | 0.0 | % | table |

## 5. Tables to build (exactly 2; this paper's own designs)
* Table 1, in section "Related Work": Overview of the studies and their results. Layout: one row per study: its setup columns, then its effect; one cell per estimate written as `estimate (lower to upper)`, with the word "to". Numbers rows ending in: 01, 04, 07, 10, 13, 02, 05, 08, 11, 14, 03, 06, 09, 12, 15, 16, 17, 18, 19, 20, 36, 37, 38, 39, 40, 21, 22, 23, 24, 25, 41, 42, 43, 44, 45, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35.
* Table 2, in section "Experiments": Summary across studies. Layout: one row per pooled object. Numbers rows ending in: 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Braliram 2023 study on Ragrer decoding.
* **Introduction**: the question (The reliability of decoding methods across different model scales and benchmarks.).
* **Related Work**: Table 1; the finding of the Braliram 2023 study on Kabaso prompting, as a clause inside a longer sentence about that study; the finding of the Lofam 2025 study on Gofabran decoding, as a sentence that first gives the setup, then the finding.
* **Studies on Ragrer decoding**: the finding of the Braliram 2023 study on Ragrer decoding, as the last sentence of a paragraph, as its point; the finding of the Lomakra 2023 study on Kabaso prompting, as a contrast with one of the main findings; the finding of the Femem 2023 study on Ragrer decoding, as a short sentence of context.
* **Experiments**: Table 2.
* **Ablation Study**: the finding of the Dukinal 2025 study on Gofabran decoding, as a sentence in a list-like run of studies (still prose).
* **Conclusion**: the conclusion (Decoding methods like Ragrer and Gofabran show inconsistent effects, with Ragrer improving performance on smaller models but degrading it on larger ones.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
