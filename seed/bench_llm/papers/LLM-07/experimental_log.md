# Experimental Log

## 1. Setting
* **Paper type:** a position paper backed by pooled evidence.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** Whether fine-tuning or few-shot prompting is more effective for retrieval-based methods.
* **Main conclusion to support:** Thoradram retrieval yields gains in few-shot QA but fails to improve fine-tuned arithmetic performance.

## 2. Sources
### Study
| Name | Short names | Details |
|---|---|---|
| the Mopel 2025 study | Mopel 2025 | year: 2025; model: Thipom-7B; benchmark: the Mupadem-QA benchmark; setting: few-shot |
| the Togobe 2022 study | Togobe 2022 | year: 2022; model: Thipom-7B; benchmark: the Vofal-Math benchmark; setting: fine-tuned |
| the Braliram 2023 study | Braliram 2023 | year: 2023; model: Thipom-7B; benchmark: the Mupadem-QA benchmark; setting: zero-shot |
| the Rothihen 2023 study | Rothihen 2023 | year: 2023; model: Nimel-13B; benchmark: the Mupadem-QA benchmark; setting: few-shot |
| the Vomobral 2025 study | Vomobral 2025 | year: 2025; model: Thipom-7B; benchmark: the Donar-Code benchmark; setting: zero-shot |

### Method
| Name | Short names | Details |
|---|---|---|
| Thoradram retrieval | Thoradram | family: retrieval |
| Kabaso prompting | Kabaso | family: prompting |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Braliram 2023 study | reported no gain from | Kabaso prompting | Where the studies part | a sentence in a list-like run of studies (still prose) |
| the Rothihen 2023 study | reported a gain from | Thoradram retrieval | Introduction | a sentence that first gives the setup, then the finding |
| the Vomobral 2025 study | reported a gain from | Thoradram retrieval | What the studies show | a short sentence of context |
| the Togobe 2022 study | reported no gain from | Thoradram retrieval | What the studies show | the last sentence of a paragraph, as its point |
| the Mopel 2025 study | reported no gain from | Thoradram retrieval | The studies compared > Error Analysis | a clause in a sentence about a neighbouring study |
| the Rothihen 2023 study | reported no gain from | Kabaso prompting | Previous work | a clause inside a longer sentence about that study |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-07-01 | the Braliram 2023 study: models compared | 3 | models | table |
| R-llm-07-02 | the Braliram 2023 study: tasks | 12 | tasks | table |
| R-llm-07-03 | the Braliram 2023 study: compute budget | 464 | GPU-h | table |
| R-llm-07-04 | the Braliram 2023 study: test set size | 3050 | n | table |
| R-llm-07-05 | the Braliram 2023 study: context window used | 8192 | tokens | table |
| R-llm-07-06 | the Rothihen 2023 study: models compared | 6 | models | table |
| R-llm-07-07 | the Rothihen 2023 study: tasks | 7 | tasks | table |
| R-llm-07-08 | the Rothihen 2023 study: compute budget | 116 | GPU-h | table |
| R-llm-07-09 | the Rothihen 2023 study: test set size | 8700 | n | table |
| R-llm-07-10 | the Rothihen 2023 study: context window used | 8192 | tokens | table |
| R-llm-07-11 | the Vomobral 2025 study: models compared | 2 | models | table |
| R-llm-07-12 | the Vomobral 2025 study: tasks | 10 | tasks | table |
| R-llm-07-13 | the Vomobral 2025 study: compute budget | 860 | GPU-h | table |
| R-llm-07-14 | the Vomobral 2025 study: test set size | 3700 | n | table |
| R-llm-07-15 | the Vomobral 2025 study: context window used | 2048 | tokens | table |
| R-llm-07-16 | the Togobe 2022 study: models compared | 4 | models | table |
| R-llm-07-17 | the Togobe 2022 study: tasks | 5 | tasks | table |
| R-llm-07-18 | the Togobe 2022 study: compute budget | 66 | GPU-h | table |
| R-llm-07-19 | the Togobe 2022 study: test set size | 1850 | n | table |
| R-llm-07-20 | the Togobe 2022 study: context window used | 8192 | tokens | table |
| R-llm-07-21 | the Mopel 2025 study: models compared | 7 | models | table |
| R-llm-07-22 | the Mopel 2025 study: tasks | 2 | tasks | table |
| R-llm-07-23 | the Mopel 2025 study: compute budget | 246 | GPU-h | table |
| R-llm-07-24 | the Mopel 2025 study: test set size | 7000 | n | table |
| R-llm-07-25 | the Mopel 2025 study: context window used | 4096 | tokens | table |
| R-llm-07-26 | the Braliram 2023 study / Kabaso prompting: baseline accuracy | 42.5 | % | table |
| R-llm-07-27 | the Braliram 2023 study / Kabaso prompting: accuracy with the method | 42.4 | % | table |
| R-llm-07-28 | the Braliram 2023 study / Kabaso prompting: accuracy | -0.1 | % | table |
| R-llm-07-29 | the Braliram 2023 study / Kabaso prompting: 95% CI lower bound | -1.9 | % | table |
| R-llm-07-30 | the Braliram 2023 study / Kabaso prompting: 95% CI upper bound | 1.6 | % | table |
| R-llm-07-31 | the Rothihen 2023 study / Thoradram retrieval: baseline accuracy | 65.8 | % | table |
| R-llm-07-32 | the Rothihen 2023 study / Thoradram retrieval: accuracy with the method | 72.1 | % | table |
| R-llm-07-33 | the Rothihen 2023 study / Thoradram retrieval: accuracy | 6.3 | % | table |
| R-llm-07-34 | the Rothihen 2023 study / Thoradram retrieval: 95% CI lower bound | 4.9 | % | table |
| R-llm-07-35 | the Rothihen 2023 study / Thoradram retrieval: 95% CI upper bound | 7.7 | % | table |
| R-llm-07-36 | the Vomobral 2025 study / Thoradram retrieval: baseline accuracy | 35.3 | % | table |
| R-llm-07-37 | the Vomobral 2025 study / Thoradram retrieval: accuracy with the method | 44.5 | % | table |
| R-llm-07-38 | the Vomobral 2025 study / Thoradram retrieval: accuracy | 9.2 | % | table |
| R-llm-07-39 | the Vomobral 2025 study / Thoradram retrieval: 95% CI lower bound | 7.4 | % | table |
| R-llm-07-40 | the Vomobral 2025 study / Thoradram retrieval: 95% CI upper bound | 11.0 | % | table |
| R-llm-07-41 | the Togobe 2022 study / Thoradram retrieval: baseline accuracy | 52.1 | % | table |
| R-llm-07-42 | the Togobe 2022 study / Thoradram retrieval: accuracy with the method | 52.3 | % | table |
| R-llm-07-43 | the Togobe 2022 study / Thoradram retrieval: accuracy | 0.2 | % | table |
| R-llm-07-44 | the Togobe 2022 study / Thoradram retrieval: 95% CI lower bound | -2.3 | % | table |
| R-llm-07-45 | the Togobe 2022 study / Thoradram retrieval: 95% CI upper bound | 2.8 | % | table |
| R-llm-07-46 | the Mopel 2025 study / Thoradram retrieval: baseline accuracy | 71.4 | % | table |
| R-llm-07-47 | the Mopel 2025 study / Thoradram retrieval: accuracy with the method | 71.9 | % | table |
| R-llm-07-48 | the Mopel 2025 study / Thoradram retrieval: accuracy | 0.5 | % | table |
| R-llm-07-49 | the Mopel 2025 study / Thoradram retrieval: 95% CI lower bound | -0.8 | % | table |
| R-llm-07-50 | the Mopel 2025 study / Thoradram retrieval: 95% CI upper bound | 1.7 | % | table |
| R-llm-07-51 | the Rothihen 2023 study / Kabaso prompting: baseline accuracy | 40.8 | % | table |
| R-llm-07-52 | the Rothihen 2023 study / Kabaso prompting: accuracy with the method | 40.9 | % | table |
| R-llm-07-53 | the Rothihen 2023 study / Kabaso prompting: accuracy | 0.1 | % | table |
| R-llm-07-54 | the Rothihen 2023 study / Kabaso prompting: 95% CI lower bound | -1.3 | % | table |
| R-llm-07-55 | the Rothihen 2023 study / Kabaso prompting: 95% CI upper bound | 1.5 | % | table |
| R-llm-07-56 | mean gain (inverse-variance) for Kabaso prompting (2 studies): estimate | 0.0 | % | table |
| R-llm-07-57 | mean gain (inverse-variance) for Kabaso prompting (2 studies): 95% CI lower bound | -1.1 | % | table |
| R-llm-07-58 | mean gain (inverse-variance) for Kabaso prompting (2 studies): 95% CI upper bound | 1.1 | % | table |
| R-llm-07-59 | mean gain (inverse-variance) for Kabaso prompting (2 studies): heterogeneity I² | 0.0 | % | table |
| R-llm-07-60 | mean gain (inverse-variance) for Thoradram retrieval (4 studies): estimate | 4.0 | % | table |
| R-llm-07-61 | mean gain (inverse-variance) for Thoradram retrieval (4 studies): 95% CI lower bound | 3.2 | % | table |
| R-llm-07-62 | mean gain (inverse-variance) for Thoradram retrieval (4 studies): 95% CI upper bound | 4.8 | % | table |
| R-llm-07-63 | mean gain (inverse-variance) for Thoradram retrieval (4 studies): heterogeneity I² | 96.3 | % | table |

## 5. Tables to build (exactly 2; this paper's own designs)
* Table 1, in section "Where the studies part": Setup of each study (one row per study). Layout: one column per study (the items are the rows). Numbers rows ending in: 01, 06, 11, 16, 21, 02, 07, 12, 17, 22, 03, 08, 13, 18, 23, 04, 09, 14, 19, 24, 05, 10, 15, 20, 25.
* Table 2, in section "The studies compared > Evaluation Measures": accuracy with 95% CI. Layout: one row per study and object; the estimate and the two CI bounds in three columns. Numbers rows ending in: 26, 27, 28, 29, 30, 51, 52, 53, 54, 55, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 56, 57, 58, 59, 60, 61, 62, 63.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Rothihen 2023 study on Kabaso prompting.
* **Introduction**: the question (Whether fine-tuning or few-shot prompting is more effective for retrieval-based methods.); the finding of the Rothihen 2023 study on Thoradram retrieval, as a sentence that first gives the setup, then the finding.
* **Previous work**: the finding of the Rothihen 2023 study on Kabaso prompting, as a clause inside a longer sentence about that study.
* **Where the studies part**: Table 1; the finding of the Braliram 2023 study on Kabaso prompting, as a sentence in a list-like run of studies (still prose).
* **What the studies show**: the finding of the Vomobral 2025 study on Thoradram retrieval, as a short sentence of context; the finding of the Togobe 2022 study on Thoradram retrieval, as the last sentence of a paragraph, as its point.
* **The studies compared > Evaluation Measures**: Table 2.
* **The studies compared > Error Analysis**: the finding of the Mopel 2025 study on Thoradram retrieval, as a clause in a sentence about a neighbouring study.
* **Discussion and Conclusion**: the conclusion (Thoradram retrieval yields gains in few-shot QA but fails to improve fine-tuned arithmetic performance.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
