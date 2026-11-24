# Experimental Log

## 1. Setting
* **Paper type:** a re-analysis of published evaluation results.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** The effectiveness of decoding methods in zero-shot settings for smaller models.
* **Main conclusion to support:** Ragrer decoding provides consistent gains in zero-shot code generation, while Gofabran decoding shows no benefit in arithmetic reasoning.

## 2. Sources
### Study
| Name | Short names | Details |
|---|---|---|
| the Putrus 2022 study | Putrus 2022 | year: 2022; model: Thipom-7B; benchmark: the Vofal-Math benchmark; setting: zero-shot |
| the Graso 2021 study | Graso 2021 | year: 2021; model: Thipom-7B; benchmark: the Vofal-Math benchmark; setting: few-shot |
| the Laradrum 2022 study | Laradrum 2022 | year: 2022; model: Thipom-7B; benchmark: the Donar-Code benchmark; setting: zero-shot |
| the Rakes 2023 study | Rakes 2023 | year: 2023; model: Nimel-13B; benchmark: the Vofal-Math benchmark; setting: few-shot |
| the Mitra 2023 study | Mitra 2023 | year: 2023; model: Nodrana-70B; benchmark: the Mupadem-QA benchmark; setting: zero-shot |

### Method
| Name | Short names | Details |
|---|---|---|
| Gofabran decoding | Gofabran | family: decoding |
| Ragrer decoding | Ragrer | family: decoding |
| Thetran prompting | Thetran | family: prompting |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Laradrum 2022 study | reported no gain from | Thetran prompting | Studies on Gofabran decoding > Summary | the last sentence of a paragraph, as its point |
| the Rakes 2023 study | reported no gain from | Thetran prompting | Background > Related Work | a short sentence of context |
| the Putrus 2022 study | reported no gain from | Gofabran decoding | The case of Ragrer decoding | a clause inside a longer sentence about that study |
| the Graso 2021 study | reported no gain from | Thetran prompting | What the studies show | a short sentence of context |
| the Laradrum 2022 study | reported a gain from | Ragrer decoding | The studies compared | the last sentence of a paragraph, as its point |
| the Mitra 2023 study | reported no gain from | Thetran prompting | The studies compared | a short sentence of context |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-06-01 | the Laradrum 2022 study: test items | 5200 | n | table |
| R-llm-06-02 | the Laradrum 2022 study: tasks evaluated | 5 | tasks | table |
| R-llm-06-03 | the Laradrum 2022 study: systems compared | 3 | models | table |
| R-llm-06-04 | the Laradrum 2022 study: runs per setting | 3 | n | table |
| R-llm-06-05 | the Rakes 2023 study: test items | 6000 | n | table |
| R-llm-06-06 | the Rakes 2023 study: tasks evaluated | 7 | tasks | table |
| R-llm-06-07 | the Rakes 2023 study: systems compared | 8 | models | table |
| R-llm-06-08 | the Rakes 2023 study: runs per setting | 3 | n | table |
| R-llm-06-09 | the Putrus 2022 study: test items | 5050 | n | table |
| R-llm-06-10 | the Putrus 2022 study: tasks evaluated | 3 | tasks | table |
| R-llm-06-11 | the Putrus 2022 study: systems compared | 6 | models | table |
| R-llm-06-12 | the Putrus 2022 study: runs per setting | 5 | n | table |
| R-llm-06-13 | the Graso 2021 study: test items | 2850 | n | table |
| R-llm-06-14 | the Graso 2021 study: tasks evaluated | 8 | tasks | table |
| R-llm-06-15 | the Graso 2021 study: systems compared | 7 | models | table |
| R-llm-06-16 | the Graso 2021 study: runs per setting | 1 | n | table |
| R-llm-06-17 | the Mitra 2023 study: test items | 1800 | n | table |
| R-llm-06-18 | the Mitra 2023 study: tasks evaluated | 12 | tasks | table |
| R-llm-06-19 | the Mitra 2023 study: systems compared | 9 | models | table |
| R-llm-06-20 | the Mitra 2023 study: runs per setting | 5 | n | table |
| R-llm-06-21 | the Laradrum 2022 study / Thetran prompting: baseline accuracy | 35.3 | % | table |
| R-llm-06-22 | the Laradrum 2022 study / Thetran prompting: accuracy with the method | 34.8 | % | table |
| R-llm-06-23 | the Laradrum 2022 study / Thetran prompting: accuracy | -0.5 | % | table |
| R-llm-06-24 | the Laradrum 2022 study / Thetran prompting: 95% CI lower bound | -2.1 | % | table |
| R-llm-06-25 | the Laradrum 2022 study / Thetran prompting: 95% CI upper bound | 1.1 | % | table |
| R-llm-06-26 | the Rakes 2023 study / Thetran prompting: baseline accuracy | 45.0 | % | table |
| R-llm-06-27 | the Rakes 2023 study / Thetran prompting: accuracy with the method | 44.8 | % | table |
| R-llm-06-28 | the Rakes 2023 study / Thetran prompting: accuracy | -0.2 | % | table |
| R-llm-06-29 | the Rakes 2023 study / Thetran prompting: 95% CI lower bound | -1.8 | % | table |
| R-llm-06-30 | the Rakes 2023 study / Thetran prompting: 95% CI upper bound | 1.3 | % | table |
| R-llm-06-31 | the Putrus 2022 study / Gofabran decoding: baseline accuracy | 39.0 | % | table |
| R-llm-06-32 | the Putrus 2022 study / Gofabran decoding: accuracy with the method | 39.2 | % | table |
| R-llm-06-33 | the Putrus 2022 study / Gofabran decoding: accuracy | 0.2 | % | table |
| R-llm-06-34 | the Putrus 2022 study / Gofabran decoding: 95% CI lower bound | -1.1 | % | table |
| R-llm-06-35 | the Putrus 2022 study / Gofabran decoding: 95% CI upper bound | 1.6 | % | table |
| R-llm-06-36 | the Graso 2021 study / Thetran prompting: baseline accuracy | 61.7 | % | table |
| R-llm-06-37 | the Graso 2021 study / Thetran prompting: accuracy with the method | 62.2 | % | table |
| R-llm-06-38 | the Graso 2021 study / Thetran prompting: accuracy | 0.5 | % | table |
| R-llm-06-39 | the Graso 2021 study / Thetran prompting: 95% CI lower bound | -2.0 | % | table |
| R-llm-06-40 | the Graso 2021 study / Thetran prompting: 95% CI upper bound | 3.0 | % | table |
| R-llm-06-41 | the Laradrum 2022 study / Ragrer decoding: baseline accuracy | 74.1 | % | table |
| R-llm-06-42 | the Laradrum 2022 study / Ragrer decoding: accuracy with the method | 81.0 | % | table |
| R-llm-06-43 | the Laradrum 2022 study / Ragrer decoding: accuracy | 6.9 | % | table |
| R-llm-06-44 | the Laradrum 2022 study / Ragrer decoding: 95% CI lower bound | 5.3 | % | table |
| R-llm-06-45 | the Laradrum 2022 study / Ragrer decoding: 95% CI upper bound | 8.5 | % | table |
| R-llm-06-46 | the Mitra 2023 study / Thetran prompting: baseline accuracy | 53.6 | % | table |
| R-llm-06-47 | the Mitra 2023 study / Thetran prompting: accuracy with the method | 54.0 | % | table |
| R-llm-06-48 | the Mitra 2023 study / Thetran prompting: accuracy | 0.4 | % | table |
| R-llm-06-49 | the Mitra 2023 study / Thetran prompting: 95% CI lower bound | -2.0 | % | table |
| R-llm-06-50 | the Mitra 2023 study / Thetran prompting: 95% CI upper bound | 2.8 | % | table |
| R-llm-06-51 | mean gain (inverse-variance) for Thetran prompting (4 studies): estimate | -0.1 | % | table |
| R-llm-06-52 | mean gain (inverse-variance) for Thetran prompting (4 studies): 95% CI lower bound | -1.0 | % | table |
| R-llm-06-53 | mean gain (inverse-variance) for Thetran prompting (4 studies): 95% CI upper bound | 0.8 | % | table |
| R-llm-06-54 | mean gain (inverse-variance) for Thetran prompting (4 studies): heterogeneity I² | 0.0 | % | table |

## 5. Tables to build (exactly 3; this paper's own designs)
* Table 1, in section "Studies on Gofabran decoding > Summary": Key features of the studies. Layout: one row per study, sorted by year or size. Numbers rows ending in: 01, 05, 09, 13, 17, 02, 06, 10, 14, 18, 03, 07, 11, 15, 19, 04, 08, 12, 16, 20.
* Table 2, in section "The studies compared": What each study reported (accuracy). Layout: one row per study and object; the estimate and the two CI bounds in three columns. Numbers rows ending in: 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 36, 37, 38, 39, 40, 46, 47, 48, 49, 50, 31, 32, 33, 34, 35, 41, 42, 43, 44, 45.
* Table 3, in section "The studies compared": Summary across studies. Layout: one row per pooled object. Numbers rows ending in: 51, 52, 53, 54.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Laradrum 2022 study on Ragrer decoding.
* **Introduction**: the question (The effectiveness of decoding methods in zero-shot settings for smaller models.).
* **Background > Related Work**: the finding of the Rakes 2023 study on Thetran prompting, as a short sentence of context.
* **The case of Ragrer decoding**: the finding of the Putrus 2022 study on Gofabran decoding, as a clause inside a longer sentence about that study.
* **Studies on Gofabran decoding > Summary**: Table 1; the finding of the Laradrum 2022 study on Thetran prompting, as the last sentence of a paragraph, as its point.
* **The studies compared**: Table 2; Table 3; the finding of the Laradrum 2022 study on Ragrer decoding, as the last sentence of a paragraph, as its point; the finding of the Mitra 2023 study on Thetran prompting, as a short sentence of context.
* **What the studies show**: the finding of the Graso 2021 study on Thetran prompting, as a short sentence of context; the conclusion (Ragrer decoding provides consistent gains in zero-shot code generation, while Gofabran decoding shows no benefit in arithmetic reasoning.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
