# Experimental Log

## 1. Setting
* **Paper type:** a position paper backed by pooled evidence.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** The consistency of prompting methods across different model scales in zero-shot settings.
* **Main conclusion to support:** Kabaso prompting yields consistent gains on Mupadem-QA for both small and mid-sized models, whereas Thetran prompting shows variable results.

## 2. Sources
### Study
| Name | Short names | Details |
|---|---|---|
| the Dedrola 2021 study | Dedrola 2021 | year: 2021; model: Nimel-13B; benchmark: the Donar-Code benchmark; setting: few-shot |
| the Bitor 2026 study | Bitor 2026 | year: 2026; model: Nimel-13B; benchmark: the Donar-Code benchmark; setting: zero-shot |
| the Sitafur 2020 study | Sitafur 2020 | year: 2020; model: Nimel-13B; benchmark: the Vofal-Math benchmark; setting: zero-shot |
| the Tilutron 2020 study | Tilutron 2020 | year: 2020; model: Nimel-13B; benchmark: the Mupadem-QA benchmark; setting: zero-shot |
| the Rokrar 2025 study | Rokrar 2025 | year: 2025; model: Thipom-7B; benchmark: the Vofal-Math benchmark; setting: zero-shot |

### Method
| Name | Short names | Details |
|---|---|---|
| Thetran prompting | Thetran | family: prompting |
| Kabaso prompting | Kabaso | family: prompting |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Bitor 2026 study | reported a gain from | Kabaso prompting | Introduction | a clause inside a longer sentence about that study |
| the Dedrola 2021 study | reported a gain from | Kabaso prompting | Methods | a sentence in a list-like run of studies (still prose) |
| the Tilutron 2020 study | reported a gain from | Kabaso prompting | Introduction | the first sentence of a paragraph |
| the Sitafur 2020 study | reported a gain from | Kabaso prompting | Background | a clause in a sentence about a neighbouring study |
| the Tilutron 2020 study | reported no gain from | Thetran prompting | Introduction | a sentence that first gives the setup, then the finding |
| the Rokrar 2025 study | reported a gain from | Kabaso prompting | Results | a clause in a sentence about a neighbouring study |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-11-01 | the Bitor 2026 study: compute | 256 | GPU-h | table |
| R-llm-11-02 | the Bitor 2026 study: test set size | 4550 | n | table |
| R-llm-11-03 | the Bitor 2026 study: maximum context | 32768 | tokens | table |
| R-llm-11-04 | the Bitor 2026 study: random seeds | 5 | n | table |
| R-llm-11-05 | the Dedrola 2021 study: compute | 560 | GPU-h | table |
| R-llm-11-06 | the Dedrola 2021 study: test set size | 8850 | n | table |
| R-llm-11-07 | the Dedrola 2021 study: maximum context | 2048 | tokens | table |
| R-llm-11-08 | the Dedrola 2021 study: random seeds | 3 | n | table |
| R-llm-11-09 | the Tilutron 2020 study: compute | 680 | GPU-h | table |
| R-llm-11-10 | the Tilutron 2020 study: test set size | 2800 | n | table |
| R-llm-11-11 | the Tilutron 2020 study: maximum context | 16384 | tokens | table |
| R-llm-11-12 | the Tilutron 2020 study: random seeds | 1 | n | table |
| R-llm-11-13 | the Sitafur 2020 study: compute | 104 | GPU-h | table |
| R-llm-11-14 | the Sitafur 2020 study: test set size | 7400 | n | table |
| R-llm-11-15 | the Sitafur 2020 study: maximum context | 32768 | tokens | table |
| R-llm-11-16 | the Sitafur 2020 study: random seeds | 3 | n | table |
| R-llm-11-17 | the Rokrar 2025 study: compute | 356 | GPU-h | table |
| R-llm-11-18 | the Rokrar 2025 study: test set size | 8600 | n | table |
| R-llm-11-19 | the Rokrar 2025 study: maximum context | 16384 | tokens | table |
| R-llm-11-20 | the Rokrar 2025 study: random seeds | 3 | n | table |
| R-llm-11-21 | the Bitor 2026 study / Kabaso prompting: baseline accuracy | 40.1 | % | table |
| R-llm-11-22 | the Bitor 2026 study / Kabaso prompting: accuracy with the method | 42.3 | % | table |
| R-llm-11-23 | the Bitor 2026 study / Kabaso prompting: accuracy | 2.2 | % | table |
| R-llm-11-24 | the Bitor 2026 study / Kabaso prompting: 95% CI lower bound | 0.8 | % | table |
| R-llm-11-25 | the Bitor 2026 study / Kabaso prompting: 95% CI upper bound | 3.5 | % | table |
| R-llm-11-26 | the Dedrola 2021 study / Kabaso prompting: baseline accuracy | 69.7 | % | table |
| R-llm-11-27 | the Dedrola 2021 study / Kabaso prompting: accuracy with the method | 76.4 | % | table |
| R-llm-11-28 | the Dedrola 2021 study / Kabaso prompting: accuracy | 6.7 | % | table |
| R-llm-11-29 | the Dedrola 2021 study / Kabaso prompting: 95% CI lower bound | 5.7 | % | table |
| R-llm-11-30 | the Dedrola 2021 study / Kabaso prompting: 95% CI upper bound | 7.7 | % | table |
| R-llm-11-31 | the Tilutron 2020 study / Kabaso prompting: baseline accuracy | 48.5 | % | table |
| R-llm-11-32 | the Tilutron 2020 study / Kabaso prompting: accuracy with the method | 55.1 | % | table |
| R-llm-11-33 | the Tilutron 2020 study / Kabaso prompting: accuracy | 6.6 | % | table |
| R-llm-11-34 | the Tilutron 2020 study / Kabaso prompting: 95% CI lower bound | 4.9 | % | table |
| R-llm-11-35 | the Tilutron 2020 study / Kabaso prompting: 95% CI upper bound | 8.3 | % | table |
| R-llm-11-36 | the Sitafur 2020 study / Kabaso prompting: baseline accuracy | 81.6 | % | table |
| R-llm-11-37 | the Sitafur 2020 study / Kabaso prompting: accuracy with the method | 89.2 | % | table |
| R-llm-11-38 | the Sitafur 2020 study / Kabaso prompting: accuracy | 7.6 | % | table |
| R-llm-11-39 | the Sitafur 2020 study / Kabaso prompting: 95% CI lower bound | 6.6 | % | table |
| R-llm-11-40 | the Sitafur 2020 study / Kabaso prompting: 95% CI upper bound | 8.6 | % | table |
| R-llm-11-41 | the Tilutron 2020 study / Thetran prompting: baseline accuracy | 46.5 | % | table |
| R-llm-11-42 | the Tilutron 2020 study / Thetran prompting: accuracy with the method | 46.7 | % | table |
| R-llm-11-43 | the Tilutron 2020 study / Thetran prompting: accuracy | 0.2 | % | table |
| R-llm-11-44 | the Tilutron 2020 study / Thetran prompting: 95% CI lower bound | -1.5 | % | table |
| R-llm-11-45 | the Tilutron 2020 study / Thetran prompting: 95% CI upper bound | 1.9 | % | table |
| R-llm-11-46 | the Rokrar 2025 study / Kabaso prompting: baseline accuracy | 57.0 | % | table |
| R-llm-11-47 | the Rokrar 2025 study / Kabaso prompting: accuracy with the method | 60.6 | % | table |
| R-llm-11-48 | the Rokrar 2025 study / Kabaso prompting: accuracy | 3.6 | % | table |
| R-llm-11-49 | the Rokrar 2025 study / Kabaso prompting: 95% CI lower bound | 2.1 | % | table |
| R-llm-11-50 | the Rokrar 2025 study / Kabaso prompting: 95% CI upper bound | 5.0 | % | table |
| R-llm-11-51 | mean gain (inverse-variance) for Kabaso prompting (5 studies): estimate | 5.8 | % | table |
| R-llm-11-52 | mean gain (inverse-variance) for Kabaso prompting (5 studies): 95% CI lower bound | 5.2 | % | table |
| R-llm-11-53 | mean gain (inverse-variance) for Kabaso prompting (5 studies): 95% CI upper bound | 6.3 | % | table |
| R-llm-11-54 | mean gain (inverse-variance) for Kabaso prompting (5 studies): heterogeneity I² | 92.4 | % | table |

## 5. Tables to build (exactly 3; this paper's own designs)
* Table 1, in section "Methods": Characteristics of the studies. Layout: one row per study. Numbers rows ending in: 01, 05, 09, 13, 17, 02, 06, 10, 14, 18.
* Table 2, in section "Results": Setup of each study (one row per study). Layout: one row per study. Numbers rows ending in: 03, 07, 11, 15, 19, 04, 08, 12, 16, 20.
* Table 3, in section "Results": Reported effects (accuracy). Layout: one row per study and object; one cell per estimate written as `estimate (lower to upper)`, with the word "to". Numbers rows ending in: 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 46, 47, 48, 49, 50, 41, 42, 43, 44, 45, 51, 52, 53, 54.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Tilutron 2020 study on Kabaso prompting.
* **Introduction**: the question (The consistency of prompting methods across different model scales in zero-shot settings.); the finding of the Bitor 2026 study on Kabaso prompting, as a clause inside a longer sentence about that study; the finding of the Tilutron 2020 study on Kabaso prompting, as the first sentence of a paragraph; the finding of the Tilutron 2020 study on Thetran prompting, as a sentence that first gives the setup, then the finding.
* **Background**: the finding of the Sitafur 2020 study on Kabaso prompting, as a clause in a sentence about a neighbouring study.
* **Methods**: Table 1; the finding of the Dedrola 2021 study on Kabaso prompting, as a sentence in a list-like run of studies (still prose).
* **Results**: Table 2; Table 3; the finding of the Rokrar 2025 study on Kabaso prompting, as a clause in a sentence about a neighbouring study.
* **Discussion**: the conclusion (Kabaso prompting yields consistent gains on Mupadem-QA for both small and mid-sized models, whereas Thetran prompting shows variable results.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
