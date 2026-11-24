# Experimental Log

## 1. Setting
* **Paper type:** an empirical comparison of reported results.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** The reproducibility of zero-shot prompting results in code generation and arithmetic reasoning.
* **Main conclusion to support:** Zero-shot prompting methods like Kabaso show significant variability, with some studies failing to replicate earlier gains, suggesting high sensitivity to model size and task complexity.

## 2. Sources
### Study
| Name | Short names | Details |
|---|---|---|
| the Netras 2020 study | Netras 2020 | year: 2020; model: Nimel-13B; benchmark: the Donar-Code benchmark; setting: zero-shot |
| the Dedrola 2021 study | Dedrola 2021 | year: 2021; model: Nimel-13B; benchmark: the Donar-Code benchmark; setting: few-shot |
| the Grodrokris 2021 study | Grodrokris 2021 | year: 2021; model: Nodrana-70B; benchmark: the Mupadem-QA benchmark; setting: zero-shot |
| the Brastom 2021 study | Brastom 2021 | year: 2021; model: Nimel-13B; benchmark: the Vofal-Math benchmark; setting: few-shot |
| the Lomakra 2023 study | Lomakra 2023 | year: 2023; model: Thipom-7B; benchmark: the Vofal-Math benchmark; setting: zero-shot |
| the Braliram 2023 study | Braliram 2023 | year: 2023; model: Thipom-7B; benchmark: the Mupadem-QA benchmark; setting: zero-shot |

### Method
| Name | Short names | Details |
|---|---|---|
| Kabaso prompting | Kabaso | family: prompting |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Dedrola 2021 study | failed to replicate | the Netras 2020 study | Evidence on Kabaso prompting | a clause inside a longer sentence about that study |
| the Dedrola 2021 study | reported a gain from | Kabaso prompting | Introduction | a comparison with another study of the paper |
| the Lomakra 2023 study | reported no gain from | Kabaso prompting | Results | a sentence that first gives the setup, then the finding |
| the Brastom 2021 study | reported a gain from | Kabaso prompting | Discussion and limitations | a contrast with one of the main findings |
| the Braliram 2023 study | reported no gain from | Kabaso prompting | Results | a short sentence of context |
| the Grodrokris 2021 study | failed to replicate | the Netras 2020 study | Related Work | a clause in a sentence about a neighbouring study |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-05-01 | the Dedrola 2021 study: human raters | 3 | annotators | table |
| R-llm-05-02 | the Dedrola 2021 study: context window used | 2048 | tokens | table |
| R-llm-05-03 | the Dedrola 2021 study: evaluation examples | 8850 | n | table |
| R-llm-05-04 | the Dedrola 2021 study: random seeds | 3 | n | table |
| R-llm-05-05 | the Netras 2020 study: human raters | 3 | annotators | table |
| R-llm-05-06 | the Netras 2020 study: context window used | 8192 | tokens | table |
| R-llm-05-07 | the Netras 2020 study: evaluation examples | 3550 | n | table |
| R-llm-05-08 | the Netras 2020 study: random seeds | 5 | n | table |
| R-llm-05-09 | the Lomakra 2023 study: human raters | 2 | annotators | table |
| R-llm-05-10 | the Lomakra 2023 study: context window used | 32768 | tokens | table |
| R-llm-05-11 | the Lomakra 2023 study: evaluation examples | 750 | n | table |
| R-llm-05-12 | the Lomakra 2023 study: random seeds | 5 | n | table |
| R-llm-05-13 | the Brastom 2021 study: human raters | 7 | annotators | table |
| R-llm-05-14 | the Brastom 2021 study: context window used | 2048 | tokens | table |
| R-llm-05-15 | the Brastom 2021 study: evaluation examples | 2350 | n | table |
| R-llm-05-16 | the Brastom 2021 study: random seeds | 1 | n | table |
| R-llm-05-17 | the Braliram 2023 study: human raters | 6 | annotators | table |
| R-llm-05-18 | the Braliram 2023 study: context window used | 8192 | tokens | table |
| R-llm-05-19 | the Braliram 2023 study: evaluation examples | 3050 | n | table |
| R-llm-05-20 | the Braliram 2023 study: random seeds | 1 | n | table |
| R-llm-05-21 | the Grodrokris 2021 study: human raters | 3 | annotators | table |
| R-llm-05-22 | the Grodrokris 2021 study: context window used | 16384 | tokens | table |
| R-llm-05-23 | the Grodrokris 2021 study: evaluation examples | 750 | n | table |
| R-llm-05-24 | the Grodrokris 2021 study: random seeds | 1 | n | table |
| R-llm-05-25 | the Dedrola 2021 study / Kabaso prompting: baseline accuracy | 69.7 | % | table |
| R-llm-05-26 | the Dedrola 2021 study / Kabaso prompting: accuracy with the method | 76.4 | % | table |
| R-llm-05-27 | the Dedrola 2021 study / Kabaso prompting: accuracy | 6.7 | % | table |
| R-llm-05-28 | the Dedrola 2021 study / Kabaso prompting: 95% CI lower bound | 5.7 | % | table |
| R-llm-05-29 | the Dedrola 2021 study / Kabaso prompting: 95% CI upper bound | 7.7 | % | table |
| R-llm-05-30 | the Lomakra 2023 study / Kabaso prompting: baseline accuracy | 31.7 | % | table |
| R-llm-05-31 | the Lomakra 2023 study / Kabaso prompting: accuracy with the method | 31.5 | % | table |
| R-llm-05-32 | the Lomakra 2023 study / Kabaso prompting: accuracy | -0.2 | % | table |
| R-llm-05-33 | the Lomakra 2023 study / Kabaso prompting: 95% CI lower bound | -5.0 | % | table |
| R-llm-05-34 | the Lomakra 2023 study / Kabaso prompting: 95% CI upper bound | 4.5 | % | table |
| R-llm-05-35 | the Brastom 2021 study / Kabaso prompting: baseline accuracy | 45.2 | % | table |
| R-llm-05-36 | the Brastom 2021 study / Kabaso prompting: accuracy with the method | 54.2 | % | table |
| R-llm-05-37 | the Brastom 2021 study / Kabaso prompting: accuracy | 9.0 | % | table |
| R-llm-05-38 | the Brastom 2021 study / Kabaso prompting: 95% CI lower bound | 6.5 | % | table |
| R-llm-05-39 | the Brastom 2021 study / Kabaso prompting: 95% CI upper bound | 11.6 | % | table |
| R-llm-05-40 | the Braliram 2023 study / Kabaso prompting: baseline accuracy | 42.5 | % | table |
| R-llm-05-41 | the Braliram 2023 study / Kabaso prompting: accuracy with the method | 42.4 | % | table |
| R-llm-05-42 | the Braliram 2023 study / Kabaso prompting: accuracy | -0.1 | % | table |
| R-llm-05-43 | the Braliram 2023 study / Kabaso prompting: 95% CI lower bound | -1.9 | % | table |
| R-llm-05-44 | the Braliram 2023 study / Kabaso prompting: 95% CI upper bound | 1.6 | % | table |
| R-llm-05-45 | mean gain (inverse-variance) for Kabaso prompting (4 studies): estimate | 5.3 | % | table |
| R-llm-05-46 | mean gain (inverse-variance) for Kabaso prompting (4 studies): 95% CI lower bound | 4.5 | % | table |
| R-llm-05-47 | mean gain (inverse-variance) for Kabaso prompting (4 studies): 95% CI upper bound | 6.1 | % | table |
| R-llm-05-48 | mean gain (inverse-variance) for Kabaso prompting (4 studies): heterogeneity I² | 94.8 | % | table |

## 5. Tables to build (exactly 2; this paper's own designs)
* Table 1, in section "Method > Experimental setup": Overview of the studies and their results. Layout: one row per study: its setup columns, then its effect; the estimate and the two CI bounds in three columns. Numbers rows ending in: 01, 05, 09, 13, 17, 21, 02, 06, 10, 14, 18, 22, 03, 07, 11, 15, 19, 23, 04, 08, 12, 16, 20, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44.
* Table 2, in section "Discussion and limitations": Pooled estimates and heterogeneity. Layout: one row per pooled object. Numbers rows ending in: 45, 46, 47, 48.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Dedrola 2021 study on the Netras 2020 study.
* **Introduction**: the question (The reproducibility of zero-shot prompting results in code generation and arithmetic reasoning.); the finding of the Dedrola 2021 study on Kabaso prompting, as a comparison with another study of the paper.
* **Related Work**: the finding of the Grodrokris 2021 study on the Netras 2020 study, as a clause in a sentence about a neighbouring study.
* **Evidence on Kabaso prompting**: the finding of the Dedrola 2021 study on the Netras 2020 study, as a clause inside a longer sentence about that study.
* **Method > Experimental setup**: Table 1.
* **Results**: the finding of the Lomakra 2023 study on Kabaso prompting, as a sentence that first gives the setup, then the finding; the finding of the Braliram 2023 study on Kabaso prompting, as a short sentence of context.
* **Discussion and limitations**: Table 2; the finding of the Brastom 2021 study on Kabaso prompting, as a contrast with one of the main findings.
* **Conclusion**: the conclusion (Zero-shot prompting methods like Kabaso show significant variability, with some studies failing to replicate earlier gains, suggesting high sensitivity to model size and task complexity.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
