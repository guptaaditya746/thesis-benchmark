# Experimental Log

## 1. Setting
* **Paper type:** a re-analysis of published evaluation results.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** Conflicting findings regarding the effectiveness of Thetran prompting on the Mupadem-QA benchmark.
* **Main conclusion to support:** There is a direct conflict in the reported effectiveness of Thetran prompting on Mupadem-QA, with one study reporting no gain and another reporting a gain.

## 2. Sources
### Study
| Name | Short names | Details |
|---|---|---|
| the Brastom 2021 study | Brastom 2021 | year: 2021; model: Nimel-13B; benchmark: the Vofal-Math benchmark; setting: few-shot |
| the Dedrola 2021 study | Dedrola 2021 | year: 2021; model: Nimel-13B; benchmark: the Donar-Code benchmark; setting: few-shot |
| the Mitra 2023 study | Mitra 2023 | year: 2023; model: Nodrana-70B; benchmark: the Mupadem-QA benchmark; setting: zero-shot |
| the Rakes 2023 study | Rakes 2023 | year: 2023; model: Nimel-13B; benchmark: the Vofal-Math benchmark; setting: few-shot |
| the Bramos 2024 study | Bramos 2024 | year: 2024; model: Nodrana-70B; benchmark: the Mupadem-QA benchmark; setting: few-shot |

### Method
| Name | Short names | Details |
|---|---|---|
| Kabaso prompting | Kabaso | family: prompting |
| Thetran prompting | Thetran | family: prompting |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Mitra 2023 study | reported no gain from | Thetran prompting | Related Work | the first sentence of a paragraph |
| the Bramos 2024 study | reported a gain from | Thetran prompting | What the studies show | the first sentence of a paragraph |
| the Bramos 2024 study | reported a gain from | Kabaso prompting | Thetran prompting in the studies | a comparison with another study of the paper |
| the Rakes 2023 study | reported no gain from | Thetran prompting | Kabaso prompting: what the studies show | its own sentence |
| the Dedrola 2021 study | reported a gain from | Kabaso prompting | Background | its own sentence |
| the Brastom 2021 study | reported a gain from | Kabaso prompting | What the studies show | a contrast with one of the main findings |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-13-01 | the Mitra 2023 study: runs per setting | 5 | n | table |
| R-llm-13-02 | the Mitra 2023 study: test set size | 1800 | n | table |
| R-llm-13-03 | the Bramos 2024 study: runs per setting | 1 | n | table |
| R-llm-13-04 | the Bramos 2024 study: test set size | 3400 | n | table |
| R-llm-13-05 | the Rakes 2023 study: runs per setting | 3 | n | table |
| R-llm-13-06 | the Rakes 2023 study: test set size | 6000 | n | table |
| R-llm-13-07 | the Dedrola 2021 study: runs per setting | 3 | n | table |
| R-llm-13-08 | the Dedrola 2021 study: test set size | 8850 | n | table |
| R-llm-13-09 | the Brastom 2021 study: runs per setting | 1 | n | table |
| R-llm-13-10 | the Brastom 2021 study: test set size | 2350 | n | table |
| R-llm-13-11 | the Mitra 2023 study / Thetran prompting: baseline accuracy | 53.6 | % | table |
| R-llm-13-12 | the Mitra 2023 study / Thetran prompting: accuracy with the method | 54.0 | % | table |
| R-llm-13-13 | the Mitra 2023 study / Thetran prompting: accuracy | 0.4 | % | table |
| R-llm-13-14 | the Mitra 2023 study / Thetran prompting: 95% CI lower bound | -2.0 | % | table |
| R-llm-13-15 | the Mitra 2023 study / Thetran prompting: 95% CI upper bound | 2.8 | % | table |
| R-llm-13-16 | the Bramos 2024 study / Thetran prompting: baseline accuracy | 39.8 | % | table |
| R-llm-13-17 | the Bramos 2024 study / Thetran prompting: accuracy with the method | 44.1 | % | table |
| R-llm-13-18 | the Bramos 2024 study / Thetran prompting: accuracy | 4.3 | % | table |
| R-llm-13-19 | the Bramos 2024 study / Thetran prompting: 95% CI lower bound | 2.3 | % | table |
| R-llm-13-20 | the Bramos 2024 study / Thetran prompting: 95% CI upper bound | 6.4 | % | table |
| R-llm-13-21 | the Bramos 2024 study / Kabaso prompting: baseline accuracy | 77.5 | % | table |
| R-llm-13-22 | the Bramos 2024 study / Kabaso prompting: accuracy with the method | 82.3 | % | table |
| R-llm-13-23 | the Bramos 2024 study / Kabaso prompting: accuracy | 4.8 | % | table |
| R-llm-13-24 | the Bramos 2024 study / Kabaso prompting: 95% CI lower bound | 2.7 | % | table |
| R-llm-13-25 | the Bramos 2024 study / Kabaso prompting: 95% CI upper bound | 6.8 | % | table |
| R-llm-13-26 | the Rakes 2023 study / Thetran prompting: baseline accuracy | 45.0 | % | table |
| R-llm-13-27 | the Rakes 2023 study / Thetran prompting: accuracy with the method | 44.8 | % | table |
| R-llm-13-28 | the Rakes 2023 study / Thetran prompting: accuracy | -0.2 | % | table |
| R-llm-13-29 | the Rakes 2023 study / Thetran prompting: 95% CI lower bound | -1.8 | % | table |
| R-llm-13-30 | the Rakes 2023 study / Thetran prompting: 95% CI upper bound | 1.3 | % | table |
| R-llm-13-31 | the Dedrola 2021 study / Kabaso prompting: baseline accuracy | 69.7 | % | table |
| R-llm-13-32 | the Dedrola 2021 study / Kabaso prompting: accuracy with the method | 76.4 | % | table |
| R-llm-13-33 | the Dedrola 2021 study / Kabaso prompting: accuracy | 6.7 | % | table |
| R-llm-13-34 | the Dedrola 2021 study / Kabaso prompting: 95% CI lower bound | 5.7 | % | table |
| R-llm-13-35 | the Dedrola 2021 study / Kabaso prompting: 95% CI upper bound | 7.7 | % | table |
| R-llm-13-36 | the Brastom 2021 study / Kabaso prompting: baseline accuracy | 45.2 | % | table |
| R-llm-13-37 | the Brastom 2021 study / Kabaso prompting: accuracy with the method | 54.2 | % | table |
| R-llm-13-38 | the Brastom 2021 study / Kabaso prompting: accuracy | 9.0 | % | table |
| R-llm-13-39 | the Brastom 2021 study / Kabaso prompting: 95% CI lower bound | 6.5 | % | table |
| R-llm-13-40 | the Brastom 2021 study / Kabaso prompting: 95% CI upper bound | 11.6 | % | table |
| R-llm-13-41 | mean gain (inverse-variance) for Thetran prompting (3 studies): estimate | 1.2 | % | table |
| R-llm-13-42 | mean gain (inverse-variance) for Thetran prompting (3 studies): 95% CI lower bound | 0.1 | % | table |
| R-llm-13-43 | mean gain (inverse-variance) for Thetran prompting (3 studies): 95% CI upper bound | 2.3 | % | table |
| R-llm-13-44 | mean gain (inverse-variance) for Thetran prompting (3 studies): heterogeneity I² | 83.8 | % | table |
| R-llm-13-45 | mean gain (inverse-variance) for Kabaso prompting (3 studies): estimate | 6.6 | % | table |
| R-llm-13-46 | mean gain (inverse-variance) for Kabaso prompting (3 studies): 95% CI lower bound | 5.8 | % | table |
| R-llm-13-47 | mean gain (inverse-variance) for Kabaso prompting (3 studies): 95% CI upper bound | 7.5 | % | table |
| R-llm-13-48 | mean gain (inverse-variance) for Kabaso prompting (3 studies): heterogeneity I² | 68.7 | % | table |

## 5. Tables to build (exactly 2; this paper's own designs)
* Table 1, in section "Related Work": Setup and results side by side. Layout: one row per study: its setup columns, then its effect; the estimate and the two CI bounds in three columns. Numbers rows ending in: 01, 03, 05, 07, 09, 02, 04, 06, 08, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 26, 27, 28, 29, 30, 21, 22, 23, 24, 25, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40.
* Table 2, in section "Related Work": Pooled values. Layout: one row per pooled object. Numbers rows ending in: 41, 42, 43, 44, 45, 46, 47, 48.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Conflict
* the Mitra 2023 study (reported no gain from) and the Bramos 2024 study (reported a gain from) disagree about Thetran prompting.

## 7. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Bramos 2024 study on Thetran prompting; the finding of the Bramos 2024 study on Kabaso prompting.
* **Introduction**: the question (Conflicting findings regarding the effectiveness of Thetran prompting on the Mupadem-QA benchmark.).
* **Related Work**: Table 1; Table 2; the finding of the Mitra 2023 study on Thetran prompting, as the first sentence of a paragraph.
* **Background**: the finding of the Dedrola 2021 study on Kabaso prompting, as its own sentence.
* **Kabaso prompting: what the studies show**: the finding of the Rakes 2023 study on Thetran prompting, as its own sentence.
* **Thetran prompting in the studies**: the finding of the Bramos 2024 study on Kabaso prompting, as a comparison with another study of the paper.
* **What the studies show**: the finding of the Bramos 2024 study on Thetran prompting, as the first sentence of a paragraph; the finding of the Brastom 2021 study on Kabaso prompting, as a contrast with one of the main findings.
* **Where the studies part**: the conclusion (There is a direct conflict in the reported effectiveness of Thetran prompting on Mupadem-QA, with one study reporting no gain and another reporting a gain.).

## 8. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
