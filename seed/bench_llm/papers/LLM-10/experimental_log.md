# Experimental Log

## 1. Setting
* **Paper type:** a re-analysis of published evaluation results.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** The generalizability of retrieval and prompting methods across model sizes in zero-shot settings.
* **Main conclusion to support:** Thoradram retrieval is ineffective in zero-shot code generation, while Thetran prompting shows no gain in zero-shot arithmetic.

## 2. Sources
### Method
| Name | Short names | Details |
|---|---|---|
| Thoradram retrieval | Thoradram | family: retrieval |
| Thetran prompting | Thetran | family: prompting |
| Kabaso prompting | Kabaso | family: prompting |

### Study
| Name | Short names | Details |
|---|---|---|
| the Brastom 2021 study | Brastom 2021 | year: 2021; model: Nimel-13B; benchmark: the Vofal-Math benchmark; setting: few-shot |
| the Graso 2021 study | Graso 2021 | year: 2021; model: Thipom-7B; benchmark: the Vofal-Math benchmark; setting: few-shot |
| the Dedrola 2021 study | Dedrola 2021 | year: 2021; model: Nimel-13B; benchmark: the Donar-Code benchmark; setting: few-shot |
| the Totin 2025 study | Totin 2025 | year: 2025; model: Nodrana-70B; benchmark: the Donar-Code benchmark; setting: zero-shot |
| the Sitafur 2020 study | Sitafur 2020 | year: 2020; model: Nimel-13B; benchmark: the Vofal-Math benchmark; setting: zero-shot |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Sitafur 2020 study | reported a gain from | Kabaso prompting | Thetran prompting: what the studies show | its own sentence |
| the Graso 2021 study | reported no gain from | Thetran prompting | Kabaso prompting: what the studies show | its own sentence |
| the Totin 2025 study | reported no gain from | Thoradram retrieval | Discussion | the last sentence of a paragraph, as its point |
| the Sitafur 2020 study | reported no gain from | Thetran prompting | Related Work | the last sentence of a paragraph, as its point |
| the Brastom 2021 study | reported a gain from | Kabaso prompting | Conclusion | a contrast with one of the main findings |
| the Dedrola 2021 study | reported a gain from | Kabaso prompting | Discussion | a short sentence of context |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-10-01 | the Sitafur 2020 study: GPU time | 104 | GPU-h | table |
| R-llm-10-02 | the Sitafur 2020 study: random seeds | 3 | n | table |
| R-llm-10-03 | the Sitafur 2020 study: systems compared | 2 | models | table |
| R-llm-10-04 | the Sitafur 2020 study: human raters | 5 | annotators | table |
| R-llm-10-05 | the Sitafur 2020 study: test set size | 7400 | n | table |
| R-llm-10-06 | the Graso 2021 study: GPU time | 458 | GPU-h | table |
| R-llm-10-07 | the Graso 2021 study: random seeds | 1 | n | table |
| R-llm-10-08 | the Graso 2021 study: systems compared | 7 | models | table |
| R-llm-10-09 | the Graso 2021 study: human raters | 4 | annotators | table |
| R-llm-10-10 | the Graso 2021 study: test set size | 2850 | n | table |
| R-llm-10-11 | the Totin 2025 study: GPU time | 276 | GPU-h | table |
| R-llm-10-12 | the Totin 2025 study: random seeds | 5 | n | table |
| R-llm-10-13 | the Totin 2025 study: systems compared | 8 | models | table |
| R-llm-10-14 | the Totin 2025 study: human raters | 6 | annotators | table |
| R-llm-10-15 | the Totin 2025 study: test set size | 5150 | n | table |
| R-llm-10-16 | the Brastom 2021 study: GPU time | 852 | GPU-h | table |
| R-llm-10-17 | the Brastom 2021 study: random seeds | 1 | n | table |
| R-llm-10-18 | the Brastom 2021 study: systems compared | 4 | models | table |
| R-llm-10-19 | the Brastom 2021 study: human raters | 7 | annotators | table |
| R-llm-10-20 | the Brastom 2021 study: test set size | 2350 | n | table |
| R-llm-10-21 | the Dedrola 2021 study: GPU time | 560 | GPU-h | table |
| R-llm-10-22 | the Dedrola 2021 study: random seeds | 3 | n | table |
| R-llm-10-23 | the Dedrola 2021 study: systems compared | 3 | models | table |
| R-llm-10-24 | the Dedrola 2021 study: human raters | 3 | annotators | table |
| R-llm-10-25 | the Dedrola 2021 study: test set size | 8850 | n | table |
| R-llm-10-26 | the Sitafur 2020 study / Kabaso prompting: baseline accuracy | 81.6 | % | table |
| R-llm-10-27 | the Sitafur 2020 study / Kabaso prompting: accuracy with the method | 89.2 | % | table |
| R-llm-10-28 | the Sitafur 2020 study / Kabaso prompting: accuracy | 7.6 | % | table |
| R-llm-10-29 | the Sitafur 2020 study / Kabaso prompting: 95% CI lower bound | 6.6 | % | table |
| R-llm-10-30 | the Sitafur 2020 study / Kabaso prompting: 95% CI upper bound | 8.6 | % | table |
| R-llm-10-31 | the Graso 2021 study / Thetran prompting: baseline accuracy | 61.7 | % | table |
| R-llm-10-32 | the Graso 2021 study / Thetran prompting: accuracy with the method | 62.2 | % | table |
| R-llm-10-33 | the Graso 2021 study / Thetran prompting: accuracy | 0.5 | % | table |
| R-llm-10-34 | the Graso 2021 study / Thetran prompting: 95% CI lower bound | -2.0 | % | table |
| R-llm-10-35 | the Graso 2021 study / Thetran prompting: 95% CI upper bound | 3.0 | % | table |
| R-llm-10-36 | the Totin 2025 study / Thoradram retrieval: baseline accuracy | 38.4 | % | table |
| R-llm-10-37 | the Totin 2025 study / Thoradram retrieval: accuracy with the method | 38.4 | % | table |
| R-llm-10-38 | the Totin 2025 study / Thoradram retrieval: accuracy | 0.0 | % | table |
| R-llm-10-39 | the Totin 2025 study / Thoradram retrieval: 95% CI lower bound | -1.6 | % | table |
| R-llm-10-40 | the Totin 2025 study / Thoradram retrieval: 95% CI upper bound | 1.6 | % | table |
| R-llm-10-41 | the Sitafur 2020 study / Thetran prompting: baseline accuracy | 36.7 | % | table |
| R-llm-10-42 | the Sitafur 2020 study / Thetran prompting: accuracy with the method | 36.4 | % | table |
| R-llm-10-43 | the Sitafur 2020 study / Thetran prompting: accuracy | -0.3 | % | table |
| R-llm-10-44 | the Sitafur 2020 study / Thetran prompting: 95% CI lower bound | -1.3 | % | table |
| R-llm-10-45 | the Sitafur 2020 study / Thetran prompting: 95% CI upper bound | 0.7 | % | table |
| R-llm-10-46 | the Brastom 2021 study / Kabaso prompting: baseline accuracy | 45.2 | % | table |
| R-llm-10-47 | the Brastom 2021 study / Kabaso prompting: accuracy with the method | 54.2 | % | table |
| R-llm-10-48 | the Brastom 2021 study / Kabaso prompting: accuracy | 9.0 | % | table |
| R-llm-10-49 | the Brastom 2021 study / Kabaso prompting: 95% CI lower bound | 6.5 | % | table |
| R-llm-10-50 | the Brastom 2021 study / Kabaso prompting: 95% CI upper bound | 11.6 | % | table |
| R-llm-10-51 | the Dedrola 2021 study / Kabaso prompting: baseline accuracy | 69.7 | % | table |
| R-llm-10-52 | the Dedrola 2021 study / Kabaso prompting: accuracy with the method | 76.4 | % | table |
| R-llm-10-53 | the Dedrola 2021 study / Kabaso prompting: accuracy | 6.7 | % | table |
| R-llm-10-54 | the Dedrola 2021 study / Kabaso prompting: 95% CI lower bound | 5.7 | % | table |
| R-llm-10-55 | the Dedrola 2021 study / Kabaso prompting: 95% CI upper bound | 7.7 | % | table |
| R-llm-10-56 | mean gain (inverse-variance) for Kabaso prompting (3 studies): estimate | 7.3 | % | table |
| R-llm-10-57 | mean gain (inverse-variance) for Kabaso prompting (3 studies): 95% CI lower bound | 6.6 | % | table |
| R-llm-10-58 | mean gain (inverse-variance) for Kabaso prompting (3 studies): 95% CI upper bound | 8.0 | % | table |
| R-llm-10-59 | mean gain (inverse-variance) for Kabaso prompting (3 studies): heterogeneity I² | 41.7 | % | table |
| R-llm-10-60 | mean gain (inverse-variance) for Thetran prompting (2 studies): estimate | -0.2 | % | table |
| R-llm-10-61 | mean gain (inverse-variance) for Thetran prompting (2 studies): 95% CI lower bound | -1.1 | % | table |
| R-llm-10-62 | mean gain (inverse-variance) for Thetran prompting (2 studies): 95% CI upper bound | 0.7 | % | table |
| R-llm-10-63 | mean gain (inverse-variance) for Thetran prompting (2 studies): heterogeneity I² | 0.0 | % | table |

## 5. Tables to build (exactly 2; this paper's own designs)
* Table 1, in section "Related Work": Setup and results side by side. Layout: one row per study: its setup columns, then its effect; the estimate and the two CI bounds in three columns. Numbers rows ending in: 01, 06, 11, 16, 21, 02, 07, 12, 17, 22, 03, 08, 13, 18, 23, 04, 09, 14, 19, 24, 05, 10, 15, 20, 25, 26, 27, 28, 29, 30, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 31, 32, 33, 34, 35, 41, 42, 43, 44, 45, 36, 37, 38, 39, 40.
* Table 2, in section "Experimental results > Experimental Setup": Pooled estimates and heterogeneity. Layout: one row per pooled object. Numbers rows ending in: 56, 57, 58, 59, 60, 61, 62, 63.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Sitafur 2020 study on Kabaso prompting; the finding of the Sitafur 2020 study on Thetran prompting.
* **Introduction**: the question (The generalizability of retrieval and prompting methods across model sizes in zero-shot settings.).
* **Related Work**: Table 1; the finding of the Sitafur 2020 study on Thetran prompting, as the last sentence of a paragraph, as its point.
* **Kabaso prompting: what the studies show**: the finding of the Graso 2021 study on Thetran prompting, as its own sentence.
* **Experimental results > Experimental Setup**: Table 2.
* **Discussion**: the finding of the Totin 2025 study on Thoradram retrieval, as the last sentence of a paragraph, as its point; the finding of the Dedrola 2021 study on Kabaso prompting, as a short sentence of context.
* **Thetran prompting: what the studies show**: the finding of the Sitafur 2020 study on Kabaso prompting, as its own sentence.
* **Conclusion**: the finding of the Brastom 2021 study on Kabaso prompting, as a contrast with one of the main findings; the conclusion (Thoradram retrieval is ineffective in zero-shot code generation, while Thetran prompting shows no gain in zero-shot arithmetic.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
