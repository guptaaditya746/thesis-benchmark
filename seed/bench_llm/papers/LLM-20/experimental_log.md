# Experimental Log

## 1. Setting
* **Paper type:** a re-analysis of published evaluation results.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** The failure of subsequent studies to replicate the initial findings of the Grodrokris 2021 study on the Nodrana-70B model.
* **Main conclusion to support:** The Grodrokris 2021 study's findings were not replicated by the Steferis 2022 and Brastom 2021 studies, and the Stutohas 2023 study reported no gain from Thetran prompting on the Vofal-Math benchmark.

## 2. Sources
### Method
| Name | Short names | Details |
|---|---|---|
| Kabaso prompting | Kabaso | family: prompting |
| Thetran prompting | Thetran | family: prompting |

### Study
| Name | Short names | Details |
|---|---|---|
| the Mitra 2023 study | Mitra 2023 | year: 2023; model: Nodrana-70B; benchmark: the Mupadem-QA benchmark; setting: zero-shot |
| the Grodrokris 2021 study | Grodrokris 2021 | year: 2021; model: Nodrana-70B; benchmark: the Mupadem-QA benchmark; setting: zero-shot |
| the Stutohas 2023 study | Stutohas 2023 | year: 2023; model: Nodrana-70B; benchmark: the Vofal-Math benchmark; setting: zero-shot |
| the Rokrar 2025 study | Rokrar 2025 | year: 2025; model: Thipom-7B; benchmark: the Vofal-Math benchmark; setting: zero-shot |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Grodrokris 2021 study | reported no gain from | Thetran prompting | Conclusion | a clause inside a longer sentence about that study |
| the Stutohas 2023 study | reported no gain from | Kabaso prompting | What the studies show > Results | its own sentence |
| the Mitra 2023 study | reported no gain from | Thetran prompting | What the studies show > Results | a short sentence of context |
| the Stutohas 2023 study | reported no gain from | Thetran prompting | Thetran prompting: what the studies show > Evaluation metrics | the last sentence of a paragraph, as its point |
| the Grodrokris 2021 study | reported a gain from | Kabaso prompting | Thetran prompting: what the studies show > Evaluation metrics | its own sentence |
| the Rokrar 2025 study | reported a gain from | Kabaso prompting | Datasets > Evaluation dataset | a sentence in a list-like run of studies (still prose) |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-20-01 | the Grodrokris 2021 study: evaluation examples | 750 | n | table |
| R-llm-20-02 | the Grodrokris 2021 study: compute | 684 | GPU-h | table |
| R-llm-20-03 | the Stutohas 2023 study: evaluation examples | 500 | n | table |
| R-llm-20-04 | the Stutohas 2023 study: compute | 760 | GPU-h | table |
| R-llm-20-05 | the Mitra 2023 study: evaluation examples | 1800 | n | table |
| R-llm-20-06 | the Mitra 2023 study: compute | 440 | GPU-h | table |
| R-llm-20-07 | the Rokrar 2025 study: evaluation examples | 8600 | n | table |
| R-llm-20-08 | the Rokrar 2025 study: compute | 356 | GPU-h | table |
| R-llm-20-09 | the Grodrokris 2021 study / Thetran prompting: baseline accuracy | 52.6 | % | table |
| R-llm-20-10 | the Grodrokris 2021 study / Thetran prompting: accuracy with the method | 52.6 | % | table |
| R-llm-20-11 | the Grodrokris 2021 study / Thetran prompting: accuracy | 0.0 | % | table |
| R-llm-20-12 | the Grodrokris 2021 study / Thetran prompting: 95% CI lower bound | -3.6 | % | table |
| R-llm-20-13 | the Grodrokris 2021 study / Thetran prompting: 95% CI upper bound | 3.6 | % | table |
| R-llm-20-14 | the Stutohas 2023 study / Kabaso prompting: baseline accuracy | 32.2 | % | table |
| R-llm-20-15 | the Stutohas 2023 study / Kabaso prompting: accuracy with the method | 32.5 | % | table |
| R-llm-20-16 | the Stutohas 2023 study / Kabaso prompting: accuracy | 0.3 | % | table |
| R-llm-20-17 | the Stutohas 2023 study / Kabaso prompting: 95% CI lower bound | -4.6 | % | table |
| R-llm-20-18 | the Stutohas 2023 study / Kabaso prompting: 95% CI upper bound | 5.2 | % | table |
| R-llm-20-19 | the Mitra 2023 study / Thetran prompting: baseline accuracy | 53.6 | % | table |
| R-llm-20-20 | the Mitra 2023 study / Thetran prompting: accuracy with the method | 54.0 | % | table |
| R-llm-20-21 | the Mitra 2023 study / Thetran prompting: accuracy | 0.4 | % | table |
| R-llm-20-22 | the Mitra 2023 study / Thetran prompting: 95% CI lower bound | -2.0 | % | table |
| R-llm-20-23 | the Mitra 2023 study / Thetran prompting: 95% CI upper bound | 2.8 | % | table |
| R-llm-20-24 | the Stutohas 2023 study / Thetran prompting: baseline accuracy | 58.6 | % | table |
| R-llm-20-25 | the Stutohas 2023 study / Thetran prompting: accuracy with the method | 58.2 | % | table |
| R-llm-20-26 | the Stutohas 2023 study / Thetran prompting: accuracy | -0.4 | % | table |
| R-llm-20-27 | the Stutohas 2023 study / Thetran prompting: 95% CI lower bound | -5.3 | % | table |
| R-llm-20-28 | the Stutohas 2023 study / Thetran prompting: 95% CI upper bound | 4.5 | % | table |
| R-llm-20-29 | the Grodrokris 2021 study / Kabaso prompting: baseline accuracy | 55.3 | % | table |
| R-llm-20-30 | the Grodrokris 2021 study / Kabaso prompting: accuracy with the method | 59.9 | % | table |
| R-llm-20-31 | the Grodrokris 2021 study / Kabaso prompting: accuracy | 4.6 | % | table |
| R-llm-20-32 | the Grodrokris 2021 study / Kabaso prompting: 95% CI lower bound | 0.9 | % | table |
| R-llm-20-33 | the Grodrokris 2021 study / Kabaso prompting: 95% CI upper bound | 8.2 | % | table |
| R-llm-20-34 | the Rokrar 2025 study / Kabaso prompting: baseline accuracy | 57.0 | % | table |
| R-llm-20-35 | the Rokrar 2025 study / Kabaso prompting: accuracy with the method | 60.6 | % | table |
| R-llm-20-36 | the Rokrar 2025 study / Kabaso prompting: accuracy | 3.6 | % | table |
| R-llm-20-37 | the Rokrar 2025 study / Kabaso prompting: 95% CI lower bound | 2.1 | % | table |
| R-llm-20-38 | the Rokrar 2025 study / Kabaso prompting: 95% CI upper bound | 5.0 | % | table |
| R-llm-20-39 | mean gain (inverse-variance) for Thetran prompting (3 studies): estimate | 0.2 | % | table |
| R-llm-20-40 | mean gain (inverse-variance) for Thetran prompting (3 studies): 95% CI lower bound | -1.7 | % | table |
| R-llm-20-41 | mean gain (inverse-variance) for Thetran prompting (3 studies): 95% CI upper bound | 2.0 | % | table |
| R-llm-20-42 | mean gain (inverse-variance) for Thetran prompting (3 studies): heterogeneity I² | 0.0 | % | table |
| R-llm-20-43 | mean gain (inverse-variance) for Kabaso prompting (3 studies): estimate | 3.5 | % | table |
| R-llm-20-44 | mean gain (inverse-variance) for Kabaso prompting (3 studies): 95% CI lower bound | 2.2 | % | table |
| R-llm-20-45 | mean gain (inverse-variance) for Kabaso prompting (3 studies): 95% CI upper bound | 4.8 | % | table |
| R-llm-20-46 | mean gain (inverse-variance) for Kabaso prompting (3 studies): heterogeneity I² | 0.3 | % | table |

## 5. Tables to build (exactly 2; this paper's own designs)
* Table 1, in section "The case of Kabaso prompting": How the studies were set up. Layout: one row per study. Numbers rows ending in: 01, 03, 05, 07, 02, 04, 06, 08.
* Table 2, in section "What the studies show > Results": What each study reported (accuracy). Layout: one row per study and object; the estimate and the two CI bounds in three columns. Numbers rows ending in: 09, 10, 11, 12, 13, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 14, 15, 16, 17, 18, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Stutohas 2023 study on Thetran prompting.
* **Introduction**: the question (The failure of subsequent studies to replicate the initial findings of the Grodrokris 2021 study on the Nodrana-70B model.).
* **Thetran prompting: what the studies show > Evaluation metrics**: the finding of the Stutohas 2023 study on Thetran prompting, as the last sentence of a paragraph, as its point; the finding of the Grodrokris 2021 study on Kabaso prompting, as its own sentence.
* **Datasets > Evaluation dataset**: the finding of the Rokrar 2025 study on Kabaso prompting, as a sentence in a list-like run of studies (still prose).
* **The case of Kabaso prompting**: Table 1.
* **What the studies show > Results**: Table 2; the finding of the Stutohas 2023 study on Kabaso prompting, as its own sentence; the finding of the Mitra 2023 study on Thetran prompting, as a short sentence of context.
* **Conclusion**: the finding of the Grodrokris 2021 study on Thetran prompting, as a clause inside a longer sentence about that study; the conclusion (The Grodrokris 2021 study's findings were not replicated by the Steferis 2022 and Brastom 2021 studies, and the Stutohas 2023 study reported no gain from Thetran prompting on the Vofal-Math benchmark.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
