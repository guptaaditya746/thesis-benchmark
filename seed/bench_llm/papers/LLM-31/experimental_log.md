# Experimental Log

## 1. Setting
* **Paper type:** an empirical comparison of reported results.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** Does the Thoradram retrieval method consistently improve performance on the Donar-Code benchmark in few-shot settings, and how does it compare to other methods?
* **Main conclusion to support:** The Thoradram retrieval method yields significant gains in few-shot code generation, while the Tedroso adapter method shows no clear benefit in the same setting.

## 2. Sources
### Study
| Name | Short names | Details |
|---|---|---|
| the Brustekru 2022 study | Brustekru 2022 | year: 2022; model: Nimel-13B; benchmark: the Mupadem-QA benchmark; setting: zero-shot |
| the Nodabril 2023 study | Nodabril 2023 | year: 2023; model: Nimel-13B; benchmark: the Donar-Code benchmark; setting: few-shot |

### Method
| Name | Short names | Details |
|---|---|---|
| Ragrer decoding | Ragrer | family: decoding |
| Gofabran decoding | Gofabran | family: decoding |
| Kabaso prompting | Kabaso | family: prompting |
| Tedroso adapter | Tedroso | family: fine-tuning |
| Thoradram retrieval | Thoradram | family: retrieval |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Brustekru 2022 study | reported a gain from | Thoradram retrieval | Ragrer decoding | the first sentence of a paragraph |
| the Nodabril 2023 study | reported a gain from | Thoradram retrieval | X Conclusion | a comparison with another study of the paper |
| the Nodabril 2023 study | reported a gain from | Kabaso prompting | The studies compared | a short sentence of context |
| the Nodabril 2023 study | reported no gain from | Gofabran decoding | Gofabran decoding in the studies | a short sentence of context |
| the Brustekru 2022 study | reported a gain from | Ragrer decoding | The studies compared | a sentence in a list-like run of studies (still prose) |
| the Nodabril 2023 study | reported no gain from | Tedroso adapter | Thoradram retrieval | a sentence that first gives the setup, then the finding |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-31-01 | the Brustekru 2022 study: test items | 7700 | n | table |
| R-llm-31-02 | the Brustekru 2022 study: annotators | 6 | annotators | table |
| R-llm-31-03 | the Brustekru 2022 study: seeds | 3 | n | table |
| R-llm-31-04 | the Brustekru 2022 study: systems compared | 3 | models | table |
| R-llm-31-05 | the Nodabril 2023 study: test items | 6100 | n | table |
| R-llm-31-06 | the Nodabril 2023 study: annotators | 7 | annotators | table |
| R-llm-31-07 | the Nodabril 2023 study: seeds | 1 | n | table |
| R-llm-31-08 | the Nodabril 2023 study: systems compared | 4 | models | table |
| R-llm-31-09 | the Brustekru 2022 study / Thoradram retrieval: baseline accuracy | 58.2 | % | table |
| R-llm-31-10 | the Brustekru 2022 study / Thoradram retrieval: accuracy with the method | 66.7 | % | table |
| R-llm-31-11 | the Brustekru 2022 study / Thoradram retrieval: accuracy | 8.5 | % | table |
| R-llm-31-12 | the Brustekru 2022 study / Thoradram retrieval: 95% CI lower bound | 7.2 | % | table |
| R-llm-31-13 | the Brustekru 2022 study / Thoradram retrieval: 95% CI upper bound | 9.8 | % | table |
| R-llm-31-14 | the Nodabril 2023 study / Thoradram retrieval: baseline accuracy | 32.5 | % | table |
| R-llm-31-15 | the Nodabril 2023 study / Thoradram retrieval: accuracy with the method | 37.2 | % | table |
| R-llm-31-16 | the Nodabril 2023 study / Thoradram retrieval: accuracy | 4.7 | % | table |
| R-llm-31-17 | the Nodabril 2023 study / Thoradram retrieval: 95% CI lower bound | 3.3 | % | table |
| R-llm-31-18 | the Nodabril 2023 study / Thoradram retrieval: 95% CI upper bound | 6.2 | % | table |
| R-llm-31-19 | the Nodabril 2023 study / Kabaso prompting: baseline accuracy | 60.3 | % | table |
| R-llm-31-20 | the Nodabril 2023 study / Kabaso prompting: accuracy with the method | 67.2 | % | table |
| R-llm-31-21 | the Nodabril 2023 study / Kabaso prompting: accuracy | 6.9 | % | table |
| R-llm-31-22 | the Nodabril 2023 study / Kabaso prompting: 95% CI lower bound | 5.5 | % | table |
| R-llm-31-23 | the Nodabril 2023 study / Kabaso prompting: 95% CI upper bound | 8.3 | % | table |
| R-llm-31-24 | the Nodabril 2023 study / Gofabran decoding: baseline accuracy | 46.9 | % | table |
| R-llm-31-25 | the Nodabril 2023 study / Gofabran decoding: accuracy with the method | 46.5 | % | table |
| R-llm-31-26 | the Nodabril 2023 study / Gofabran decoding: accuracy | -0.4 | % | table |
| R-llm-31-27 | the Nodabril 2023 study / Gofabran decoding: 95% CI lower bound | -1.8 | % | table |
| R-llm-31-28 | the Nodabril 2023 study / Gofabran decoding: 95% CI upper bound | 1.0 | % | table |
| R-llm-31-29 | the Brustekru 2022 study / Ragrer decoding: baseline accuracy | 48.7 | % | table |
| R-llm-31-30 | the Brustekru 2022 study / Ragrer decoding: accuracy with the method | 51.8 | % | table |
| R-llm-31-31 | the Brustekru 2022 study / Ragrer decoding: accuracy | 3.1 | % | table |
| R-llm-31-32 | the Brustekru 2022 study / Ragrer decoding: 95% CI lower bound | 1.8 | % | table |
| R-llm-31-33 | the Brustekru 2022 study / Ragrer decoding: 95% CI upper bound | 4.4 | % | table |
| R-llm-31-34 | the Nodabril 2023 study / Tedroso adapter: baseline accuracy | 67.2 | % | table |
| R-llm-31-35 | the Nodabril 2023 study / Tedroso adapter: accuracy with the method | 67.7 | % | table |
| R-llm-31-36 | the Nodabril 2023 study / Tedroso adapter: accuracy | 0.5 | % | table |
| R-llm-31-37 | the Nodabril 2023 study / Tedroso adapter: 95% CI lower bound | -0.9 | % | table |
| R-llm-31-38 | the Nodabril 2023 study / Tedroso adapter: 95% CI upper bound | 1.9 | % | table |
| R-llm-31-39 | mean gain (inverse-variance) for Thoradram retrieval (2 studies): estimate | 6.8 | % | table |
| R-llm-31-40 | mean gain (inverse-variance) for Thoradram retrieval (2 studies): 95% CI lower bound | 5.8 | % | table |
| R-llm-31-41 | mean gain (inverse-variance) for Thoradram retrieval (2 studies): 95% CI upper bound | 7.8 | % | table |
| R-llm-31-42 | mean gain (inverse-variance) for Thoradram retrieval (2 studies): heterogeneity I² | 93.2 | % | table |

## 5. Tables to build (exactly 3; this paper's own designs)
* Table 1, in section "II Related Work": Characteristics of the studies. Layout: one row per study, sorted by year or size. Numbers rows ending in: 01, 05, 02, 06, 03, 07, 04, 08.
* Table 2, in section "Ragrer decoding": accuracy with 95% CI. Layout: one row per study and object; the estimate and the two CI bounds in three columns. Numbers rows ending in: 09, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38.
* Table 3, in section "Thoradram retrieval": Pooled values. Layout: one row per pooled object. Numbers rows ending in: 39, 40, 41, 42.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Nodabril 2023 study on Thoradram retrieval.
* **I Introduction**: the question (Does the Thoradram retrieval method consistently improve performance on the Donar-Code benchmark in few-shot settings, and how does it compare to other methods?).
* **II Related Work**: Table 1.
* **Ragrer decoding**: Table 2; the finding of the Brustekru 2022 study on Thoradram retrieval, as the first sentence of a paragraph.
* **Gofabran decoding in the studies**: the finding of the Nodabril 2023 study on Gofabran decoding, as a short sentence of context.
* **Thoradram retrieval**: Table 3; the finding of the Nodabril 2023 study on Tedroso adapter, as a sentence that first gives the setup, then the finding.
* **The studies compared**: the finding of the Nodabril 2023 study on Kabaso prompting, as a short sentence of context; the finding of the Brustekru 2022 study on Ragrer decoding, as a sentence in a list-like run of studies (still prose).
* **X Conclusion**: the finding of the Nodabril 2023 study on Thoradram retrieval, as a comparison with another study of the paper; the conclusion (The Thoradram retrieval method yields significant gains in few-shot code generation, while the Tedroso adapter method shows no clear benefit in the same setting.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
