# Experimental Log

## 1. Setting
* **Paper type:** an empirical comparison of reported results.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** The impact of retrieval methods on code generation tasks in few-shot settings.
* **Main conclusion to support:** Thoradram retrieval fails to provide consistent gains in few-shot code generation, with mixed results across model sizes.

## 2. Sources
### Study
| Name | Short names | Details |
|---|---|---|
| the Higos 2026 study | Higos 2026 | year: 2026; model: Nimel-13B; benchmark: the Vofal-Math benchmark; setting: zero-shot |
| the Mopel 2025 study | Mopel 2025 | year: 2025; model: Thipom-7B; benchmark: the Mupadem-QA benchmark; setting: few-shot |
| the Totin 2025 study | Totin 2025 | year: 2025; model: Nodrana-70B; benchmark: the Donar-Code benchmark; setting: zero-shot |
| the Grugofel 2025 study | Grugofel 2025 | year: 2025; model: Thipom-7B; benchmark: the Donar-Code benchmark; setting: few-shot |
| the Laradrum 2022 study | Laradrum 2022 | year: 2022; model: Thipom-7B; benchmark: the Donar-Code benchmark; setting: zero-shot |

### Method
| Name | Short names | Details |
|---|---|---|
| Ragrer decoding | Ragrer | family: decoding |
| Thoradram retrieval | Thoradram | family: retrieval |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Totin 2025 study | reported no gain from | Thoradram retrieval | Where the studies part | a contrast with one of the main findings |
| the Laradrum 2022 study | reported a gain from | Ragrer decoding | Where the studies part | its own sentence |
| the Mopel 2025 study | reported no gain from | Thoradram retrieval | Ragrer decoding in the studies | a clause inside a longer sentence about that study |
| the Mopel 2025 study | reported a gain from | Ragrer decoding | V Conclusion | its own sentence |
| the Grugofel 2025 study | reported no gain from | Thoradram retrieval | V Conclusion | a contrast with one of the main findings |
| the Higos 2026 study | reported no gain from | Thoradram retrieval | Where the studies part | a clause inside a longer sentence about that study |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-12-01 | the Totin 2025 study: runs per setting | 5 | n | table |
| R-llm-12-02 | the Totin 2025 study: test set size | 5150 | n | table |
| R-llm-12-03 | the Totin 2025 study: maximum context | 8192 | tokens | table |
| R-llm-12-04 | the Laradrum 2022 study: runs per setting | 3 | n | table |
| R-llm-12-05 | the Laradrum 2022 study: test set size | 5200 | n | table |
| R-llm-12-06 | the Laradrum 2022 study: maximum context | 16384 | tokens | table |
| R-llm-12-07 | the Mopel 2025 study: runs per setting | 3 | n | table |
| R-llm-12-08 | the Mopel 2025 study: test set size | 7000 | n | table |
| R-llm-12-09 | the Mopel 2025 study: maximum context | 4096 | tokens | table |
| R-llm-12-10 | the Grugofel 2025 study: runs per setting | 5 | n | table |
| R-llm-12-11 | the Grugofel 2025 study: test set size | 8800 | n | table |
| R-llm-12-12 | the Grugofel 2025 study: maximum context | 16384 | tokens | table |
| R-llm-12-13 | the Higos 2026 study: runs per setting | 3 | n | table |
| R-llm-12-14 | the Higos 2026 study: test set size | 2100 | n | table |
| R-llm-12-15 | the Higos 2026 study: maximum context | 2048 | tokens | table |
| R-llm-12-16 | the Totin 2025 study / Thoradram retrieval: baseline accuracy | 38.4 | % | table |
| R-llm-12-17 | the Totin 2025 study / Thoradram retrieval: accuracy with the method | 38.4 | % | table |
| R-llm-12-18 | the Totin 2025 study / Thoradram retrieval: accuracy | 0.0 | % | table |
| R-llm-12-19 | the Totin 2025 study / Thoradram retrieval: 95% CI lower bound | -1.6 | % | table |
| R-llm-12-20 | the Totin 2025 study / Thoradram retrieval: 95% CI upper bound | 1.6 | % | table |
| R-llm-12-21 | the Laradrum 2022 study / Ragrer decoding: baseline accuracy | 74.1 | % | table |
| R-llm-12-22 | the Laradrum 2022 study / Ragrer decoding: accuracy with the method | 81.0 | % | table |
| R-llm-12-23 | the Laradrum 2022 study / Ragrer decoding: accuracy | 6.9 | % | table |
| R-llm-12-24 | the Laradrum 2022 study / Ragrer decoding: 95% CI lower bound | 5.3 | % | table |
| R-llm-12-25 | the Laradrum 2022 study / Ragrer decoding: 95% CI upper bound | 8.5 | % | table |
| R-llm-12-26 | the Mopel 2025 study / Thoradram retrieval: baseline accuracy | 71.4 | % | table |
| R-llm-12-27 | the Mopel 2025 study / Thoradram retrieval: accuracy with the method | 71.9 | % | table |
| R-llm-12-28 | the Mopel 2025 study / Thoradram retrieval: accuracy | 0.5 | % | table |
| R-llm-12-29 | the Mopel 2025 study / Thoradram retrieval: 95% CI lower bound | -0.8 | % | table |
| R-llm-12-30 | the Mopel 2025 study / Thoradram retrieval: 95% CI upper bound | 1.7 | % | table |
| R-llm-12-31 | the Mopel 2025 study / Ragrer decoding: baseline accuracy | 72.4 | % | table |
| R-llm-12-32 | the Mopel 2025 study / Ragrer decoding: accuracy with the method | 80.3 | % | table |
| R-llm-12-33 | the Mopel 2025 study / Ragrer decoding: accuracy | 7.9 | % | table |
| R-llm-12-34 | the Mopel 2025 study / Ragrer decoding: 95% CI lower bound | 6.7 | % | table |
| R-llm-12-35 | the Mopel 2025 study / Ragrer decoding: 95% CI upper bound | 9.2 | % | table |
| R-llm-12-36 | the Grugofel 2025 study / Thoradram retrieval: baseline accuracy | 41.3 | % | table |
| R-llm-12-37 | the Grugofel 2025 study / Thoradram retrieval: accuracy with the method | 41.6 | % | table |
| R-llm-12-38 | the Grugofel 2025 study / Thoradram retrieval: accuracy | 0.3 | % | table |
| R-llm-12-39 | the Grugofel 2025 study / Thoradram retrieval: 95% CI lower bound | -0.6 | % | table |
| R-llm-12-40 | the Grugofel 2025 study / Thoradram retrieval: 95% CI upper bound | 1.2 | % | table |
| R-llm-12-41 | the Higos 2026 study / Thoradram retrieval: baseline accuracy | 37.5 | % | table |
| R-llm-12-42 | the Higos 2026 study / Thoradram retrieval: accuracy with the method | 37.6 | % | table |
| R-llm-12-43 | the Higos 2026 study / Thoradram retrieval: accuracy | 0.1 | % | table |
| R-llm-12-44 | the Higos 2026 study / Thoradram retrieval: 95% CI lower bound | -2.8 | % | table |
| R-llm-12-45 | the Higos 2026 study / Thoradram retrieval: 95% CI upper bound | 2.9 | % | table |
| R-llm-12-46 | mean gain (inverse-variance) for Thoradram retrieval (4 studies): estimate | 0.3 | % | table |
| R-llm-12-47 | mean gain (inverse-variance) for Thoradram retrieval (4 studies): 95% CI lower bound | -0.4 | % | table |
| R-llm-12-48 | mean gain (inverse-variance) for Thoradram retrieval (4 studies): 95% CI upper bound | 0.9 | % | table |
| R-llm-12-49 | mean gain (inverse-variance) for Thoradram retrieval (4 studies): heterogeneity I² | 0.0 | % | table |
| R-llm-12-50 | mean gain (inverse-variance) for Ragrer decoding (2 studies): estimate | 7.5 | % | table |
| R-llm-12-51 | mean gain (inverse-variance) for Ragrer decoding (2 studies): 95% CI lower bound | 6.5 | % | table |
| R-llm-12-52 | mean gain (inverse-variance) for Ragrer decoding (2 studies): 95% CI upper bound | 8.5 | % | table |
| R-llm-12-53 | mean gain (inverse-variance) for Ragrer decoding (2 studies): heterogeneity I² | 0.0 | % | table |

## 5. Tables to build (exactly 3; this paper's own designs)
* Table 1, in section "The case of Thoradram retrieval": Studies compared: Runs per setting. Layout: one row per study. Numbers rows ending in: 01, 04, 07, 10, 13.
* Table 2, in section "Where the studies part": How the studies were set up. Layout: one row per study. Numbers rows ending in: 02, 05, 08, 11, 14, 03, 06, 09, 12, 15.
* Table 3, in section "Where the studies part": Reported effects (accuracy). Layout: one row per study and object; the estimate and the two CI bounds in three columns. Numbers rows ending in: 16, 17, 18, 19, 20, 26, 27, 28, 29, 30, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 21, 22, 23, 24, 25, 31, 32, 33, 34, 35, 46, 47, 48, 49, 50, 51, 52, 53.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Higos 2026 study on Thoradram retrieval.
* **I Introduction**: the question (The impact of retrieval methods on code generation tasks in few-shot settings.).
* **The case of Thoradram retrieval**: Table 1.
* **Ragrer decoding in the studies**: the finding of the Mopel 2025 study on Thoradram retrieval, as a clause inside a longer sentence about that study.
* **Where the studies part**: Table 2; Table 3; the finding of the Totin 2025 study on Thoradram retrieval, as a contrast with one of the main findings; the finding of the Laradrum 2022 study on Ragrer decoding, as its own sentence; the finding of the Higos 2026 study on Thoradram retrieval, as a clause inside a longer sentence about that study.
* **V Conclusion**: the finding of the Mopel 2025 study on Ragrer decoding, as its own sentence; the finding of the Grugofel 2025 study on Thoradram retrieval, as a contrast with one of the main findings; the conclusion (Thoradram retrieval fails to provide consistent gains in few-shot code generation, with mixed results across model sizes.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
