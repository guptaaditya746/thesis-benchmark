# Experimental Log

## 1. Setting
* **Paper type:** an empirical comparison of reported results.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** The reliability of prompting methods across different evaluation settings.
* **Main conclusion to support:** Kabaso prompting shows a gain in fine-tuned QA but no gain in few-shot arithmetic, highlighting setting-dependent performance.

## 2. Sources
### Method
| Name | Short names | Details |
|---|---|---|
| Ragrer decoding | Ragrer | family: decoding |
| Kabaso prompting | Kabaso | family: prompting |

### Study
| Name | Short names | Details |
|---|---|---|
| the Kretather 2023 study | Kretather 2023 | year: 2023; model: Nimel-13B; benchmark: the Vofal-Math benchmark; setting: few-shot |
| the Brastom 2021 study | Brastom 2021 | year: 2021; model: Nimel-13B; benchmark: the Vofal-Math benchmark; setting: few-shot |
| the Dedrola 2021 study | Dedrola 2021 | year: 2021; model: Nimel-13B; benchmark: the Donar-Code benchmark; setting: few-shot |
| the Lomakra 2023 study | Lomakra 2023 | year: 2023; model: Thipom-7B; benchmark: the Vofal-Math benchmark; setting: zero-shot |
| the Stosa 2022 study | Stosa 2022 | year: 2022; model: Thipom-7B; benchmark: the Mupadem-QA benchmark; setting: fine-tuned |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Lomakra 2023 study | reported no gain from | Kabaso prompting | Introduction | a short sentence of context |
| the Kretather 2023 study | reported a gain from | Ragrer decoding | Limitations | its own sentence |
| the Brastom 2021 study | reported a gain from | Kabaso prompting | The case of Kabaso prompting | a short sentence of context |
| the Kretather 2023 study | reported no gain from | Kabaso prompting | Related Work | a sentence that first gives the setup, then the finding |
| the Stosa 2022 study | reported a gain from | Kabaso prompting | Related Work | the last sentence of a paragraph, as its point |
| the Dedrola 2021 study | reported a gain from | Kabaso prompting | Introduction | a clause in a sentence about a neighbouring study |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-08-01 | the Lomakra 2023 study: runs per setting | 5 | n | table |
| R-llm-08-02 | the Lomakra 2023 study: maximum context | 32768 | tokens | table |
| R-llm-08-03 | the Lomakra 2023 study: compute budget | 190 | GPU-h | table |
| R-llm-08-04 | the Lomakra 2023 study: test set size | 750 | n | table |
| R-llm-08-05 | the Lomakra 2023 study: annotators | 2 | annotators | table |
| R-llm-08-06 | the Kretather 2023 study: runs per setting | 3 | n | table |
| R-llm-08-07 | the Kretather 2023 study: maximum context | 32768 | tokens | table |
| R-llm-08-08 | the Kretather 2023 study: compute budget | 762 | GPU-h | table |
| R-llm-08-09 | the Kretather 2023 study: test set size | 6400 | n | table |
| R-llm-08-10 | the Kretather 2023 study: annotators | 6 | annotators | table |
| R-llm-08-11 | the Brastom 2021 study: runs per setting | 1 | n | table |
| R-llm-08-12 | the Brastom 2021 study: maximum context | 2048 | tokens | table |
| R-llm-08-13 | the Brastom 2021 study: compute budget | 852 | GPU-h | table |
| R-llm-08-14 | the Brastom 2021 study: test set size | 2350 | n | table |
| R-llm-08-15 | the Brastom 2021 study: annotators | 7 | annotators | table |
| R-llm-08-16 | the Stosa 2022 study: runs per setting | 1 | n | table |
| R-llm-08-17 | the Stosa 2022 study: maximum context | 32768 | tokens | table |
| R-llm-08-18 | the Stosa 2022 study: compute budget | 724 | GPU-h | table |
| R-llm-08-19 | the Stosa 2022 study: test set size | 6200 | n | table |
| R-llm-08-20 | the Stosa 2022 study: annotators | 6 | annotators | table |
| R-llm-08-21 | the Dedrola 2021 study: runs per setting | 3 | n | table |
| R-llm-08-22 | the Dedrola 2021 study: maximum context | 2048 | tokens | table |
| R-llm-08-23 | the Dedrola 2021 study: compute budget | 560 | GPU-h | table |
| R-llm-08-24 | the Dedrola 2021 study: test set size | 8850 | n | table |
| R-llm-08-25 | the Dedrola 2021 study: annotators | 3 | annotators | table |
| R-llm-08-26 | the Lomakra 2023 study / Kabaso prompting: baseline accuracy | 31.7 | % | table |
| R-llm-08-27 | the Lomakra 2023 study / Kabaso prompting: accuracy with the method | 31.5 | % | table |
| R-llm-08-28 | the Lomakra 2023 study / Kabaso prompting: accuracy | -0.2 | % | table |
| R-llm-08-29 | the Lomakra 2023 study / Kabaso prompting: 95% CI lower bound | -5.0 | % | table |
| R-llm-08-30 | the Lomakra 2023 study / Kabaso prompting: 95% CI upper bound | 4.5 | % | table |
| R-llm-08-31 | the Kretather 2023 study / Ragrer decoding: baseline accuracy | 62.7 | % | table |
| R-llm-08-32 | the Kretather 2023 study / Ragrer decoding: accuracy with the method | 68.6 | % | table |
| R-llm-08-33 | the Kretather 2023 study / Ragrer decoding: accuracy | 5.9 | % | table |
| R-llm-08-34 | the Kretather 2023 study / Ragrer decoding: 95% CI lower bound | 4.4 | % | table |
| R-llm-08-35 | the Kretather 2023 study / Ragrer decoding: 95% CI upper bound | 7.5 | % | table |
| R-llm-08-36 | the Brastom 2021 study / Kabaso prompting: baseline accuracy | 45.2 | % | table |
| R-llm-08-37 | the Brastom 2021 study / Kabaso prompting: accuracy with the method | 54.2 | % | table |
| R-llm-08-38 | the Brastom 2021 study / Kabaso prompting: accuracy | 9.0 | % | table |
| R-llm-08-39 | the Brastom 2021 study / Kabaso prompting: 95% CI lower bound | 6.5 | % | table |
| R-llm-08-40 | the Brastom 2021 study / Kabaso prompting: 95% CI upper bound | 11.6 | % | table |
| R-llm-08-41 | the Kretather 2023 study / Kabaso prompting: baseline accuracy | 77.6 | % | table |
| R-llm-08-42 | the Kretather 2023 study / Kabaso prompting: accuracy with the method | 78.0 | % | table |
| R-llm-08-43 | the Kretather 2023 study / Kabaso prompting: accuracy | 0.4 | % | table |
| R-llm-08-44 | the Kretather 2023 study / Kabaso prompting: 95% CI lower bound | -1.1 | % | table |
| R-llm-08-45 | the Kretather 2023 study / Kabaso prompting: 95% CI upper bound | 1.9 | % | table |
| R-llm-08-46 | the Stosa 2022 study / Kabaso prompting: baseline accuracy | 32.5 | % | table |
| R-llm-08-47 | the Stosa 2022 study / Kabaso prompting: accuracy with the method | 40.7 | % | table |
| R-llm-08-48 | the Stosa 2022 study / Kabaso prompting: accuracy | 8.2 | % | table |
| R-llm-08-49 | the Stosa 2022 study / Kabaso prompting: 95% CI lower bound | 6.9 | % | table |
| R-llm-08-50 | the Stosa 2022 study / Kabaso prompting: 95% CI upper bound | 9.4 | % | table |
| R-llm-08-51 | the Dedrola 2021 study / Kabaso prompting: baseline accuracy | 69.7 | % | table |
| R-llm-08-52 | the Dedrola 2021 study / Kabaso prompting: accuracy with the method | 76.4 | % | table |
| R-llm-08-53 | the Dedrola 2021 study / Kabaso prompting: accuracy | 6.7 | % | table |
| R-llm-08-54 | the Dedrola 2021 study / Kabaso prompting: 95% CI lower bound | 5.7 | % | table |
| R-llm-08-55 | the Dedrola 2021 study / Kabaso prompting: 95% CI upper bound | 7.7 | % | table |
| R-llm-08-56 | mean gain (inverse-variance) for Kabaso prompting (5 studies): estimate | 5.9 | % | table |
| R-llm-08-57 | mean gain (inverse-variance) for Kabaso prompting (5 studies): 95% CI lower bound | 5.3 | % | table |
| R-llm-08-58 | mean gain (inverse-variance) for Kabaso prompting (5 studies): 95% CI upper bound | 6.6 | % | table |
| R-llm-08-59 | mean gain (inverse-variance) for Kabaso prompting (5 studies): heterogeneity I² | 94.9 | % | table |

## 5. Tables to build (exactly 3; this paper's own designs)
* Table 1, in section "The case of Kabaso prompting": Studies compared: Runs per setting. Layout: one column per study (the items are the rows). Numbers rows ending in: 01, 06, 11, 16, 21.
* Table 2, in section "Evidence on Ragrer decoding": Design of the studies compared. Layout: one column per study (the items are the rows). Numbers rows ending in: 02, 07, 12, 17, 22, 03, 08, 13, 18, 23, 04, 09, 14, 19, 24, 05, 10, 15, 20, 25.
* Table 3, in section "Evidence on Ragrer decoding": Results by study: accuracy. Layout: one row per study and object; one cell per estimate written as `estimate (lower to upper)`, with the word "to". Numbers rows ending in: 26, 27, 28, 29, 30, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 31, 32, 33, 34, 35, 56, 57, 58, 59.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Conflict
* the Stosa 2022 study (reported a gain from) and the Kretather 2023 study (reported no gain from) disagree about Kabaso prompting.

## 7. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Stosa 2022 study on Kabaso prompting.
* **Introduction**: the question (The reliability of prompting methods across different evaluation settings.); the finding of the Lomakra 2023 study on Kabaso prompting, as a short sentence of context; the finding of the Dedrola 2021 study on Kabaso prompting, as a clause in a sentence about a neighbouring study.
* **Related Work**: the finding of the Kretather 2023 study on Kabaso prompting, as a sentence that first gives the setup, then the finding; the finding of the Stosa 2022 study on Kabaso prompting, as the last sentence of a paragraph, as its point.
* **The case of Kabaso prompting**: Table 1; the finding of the Brastom 2021 study on Kabaso prompting, as a short sentence of context.
* **Evidence on Ragrer decoding**: Table 2; Table 3.
* **Limitations**: the finding of the Kretather 2023 study on Ragrer decoding, as its own sentence.
* **Where the studies part**: the conclusion (Kabaso prompting shows a gain in fine-tuned QA but no gain in few-shot arithmetic, highlighting setting-dependent performance.).

## 8. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
