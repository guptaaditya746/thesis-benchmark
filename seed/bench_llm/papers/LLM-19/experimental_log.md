# Experimental Log

## 1. Setting
* **Paper type:** an empirical comparison of reported results.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** The performance of Gofabran decoding and Thoradram retrieval in zero-shot settings on Thipom-7B and Nimel-13B.
* **Main conclusion to support:** Gofabran decoding shows no gain in zero-shot settings on both Thipom-7B and Nimel-13B, while Thoradram retrieval also fails to show gains in these specific zero-shot evaluations.

## 2. Sources
### Method
| Name | Short names | Details |
|---|---|---|
| Thoradram retrieval | Thoradram | family: retrieval |
| Ragrer decoding | Ragrer | family: decoding |
| Kabaso prompting | Kabaso | family: prompting |
| Gofabran decoding | Gofabran | family: decoding |

### Study
| Name | Short names | Details |
|---|---|---|
| the Putrus 2022 study | Putrus 2022 | year: 2022; model: Thipom-7B; benchmark: the Vofal-Math benchmark; setting: zero-shot |
| the Logrim 2022 study | Logrim 2022 | year: 2022; model: Nimel-13B; benchmark: the Vofal-Math benchmark; setting: zero-shot |
| the Fastum 2022 study | Fastum 2022 | year: 2022; model: Thipom-7B; benchmark: the Mupadem-QA benchmark; setting: zero-shot |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Fastum 2022 study | reported no gain from | Kabaso prompting | Experiments | a clause in a sentence about a neighbouring study |
| the Fastum 2022 study | reported no gain from | Gofabran decoding | Related Work | a comparison with another study of the paper |
| the Logrim 2022 study | reported no gain from | Ragrer decoding | Introduction | a short sentence of context |
| the Putrus 2022 study | reported no gain from | Gofabran decoding | Studies on Ragrer decoding | a sentence in a list-like run of studies (still prose) |
| the Logrim 2022 study | reported no gain from | Gofabran decoding | Introduction | a clause inside a longer sentence about that study |
| the Fastum 2022 study | reported no gain from | Thoradram retrieval | Introduction | the first sentence of a paragraph |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-19-01 | the Fastum 2022 study: models compared | 3 | models | table |
| R-llm-19-02 | the Fastum 2022 study: test items | 6200 | n | table |
| R-llm-19-03 | the Fastum 2022 study: compute | 162 | GPU-h | table |
| R-llm-19-04 | the Fastum 2022 study: tasks | 4 | tasks | table |
| R-llm-19-05 | the Fastum 2022 study: human raters | 4 | annotators | table |
| R-llm-19-06 | the Logrim 2022 study: models compared | 7 | models | table |
| R-llm-19-07 | the Logrim 2022 study: test items | 3400 | n | table |
| R-llm-19-08 | the Logrim 2022 study: compute | 582 | GPU-h | table |
| R-llm-19-09 | the Logrim 2022 study: tasks | 9 | tasks | table |
| R-llm-19-10 | the Logrim 2022 study: human raters | 4 | annotators | table |
| R-llm-19-11 | the Putrus 2022 study: models compared | 6 | models | table |
| R-llm-19-12 | the Putrus 2022 study: test items | 5050 | n | table |
| R-llm-19-13 | the Putrus 2022 study: compute | 60 | GPU-h | table |
| R-llm-19-14 | the Putrus 2022 study: tasks | 3 | tasks | table |
| R-llm-19-15 | the Putrus 2022 study: human raters | 4 | annotators | table |
| R-llm-19-16 | the Fastum 2022 study / Kabaso prompting: baseline accuracy | 68.1 | % | table |
| R-llm-19-17 | the Fastum 2022 study / Kabaso prompting: accuracy with the method | 68.2 | % | table |
| R-llm-19-18 | the Fastum 2022 study / Kabaso prompting: accuracy | 0.1 | % | table |
| R-llm-19-19 | the Fastum 2022 study / Kabaso prompting: 95% CI lower bound | -1.2 | % | table |
| R-llm-19-20 | the Fastum 2022 study / Kabaso prompting: 95% CI upper bound | 1.5 | % | table |
| R-llm-19-21 | the Fastum 2022 study / Gofabran decoding: baseline accuracy | 32.1 | % | table |
| R-llm-19-22 | the Fastum 2022 study / Gofabran decoding: accuracy with the method | 32.3 | % | table |
| R-llm-19-23 | the Fastum 2022 study / Gofabran decoding: accuracy | 0.2 | % | table |
| R-llm-19-24 | the Fastum 2022 study / Gofabran decoding: 95% CI lower bound | -1.1 | % | table |
| R-llm-19-25 | the Fastum 2022 study / Gofabran decoding: 95% CI upper bound | 1.6 | % | table |
| R-llm-19-26 | the Logrim 2022 study / Ragrer decoding: baseline accuracy | 49.1 | % | table |
| R-llm-19-27 | the Logrim 2022 study / Ragrer decoding: accuracy with the method | 49.6 | % | table |
| R-llm-19-28 | the Logrim 2022 study / Ragrer decoding: accuracy | 0.5 | % | table |
| R-llm-19-29 | the Logrim 2022 study / Ragrer decoding: 95% CI lower bound | -1.0 | % | table |
| R-llm-19-30 | the Logrim 2022 study / Ragrer decoding: 95% CI upper bound | 1.9 | % | table |
| R-llm-19-31 | the Putrus 2022 study / Gofabran decoding: baseline accuracy | 39.0 | % | table |
| R-llm-19-32 | the Putrus 2022 study / Gofabran decoding: accuracy with the method | 39.2 | % | table |
| R-llm-19-33 | the Putrus 2022 study / Gofabran decoding: accuracy | 0.2 | % | table |
| R-llm-19-34 | the Putrus 2022 study / Gofabran decoding: 95% CI lower bound | -1.1 | % | table |
| R-llm-19-35 | the Putrus 2022 study / Gofabran decoding: 95% CI upper bound | 1.6 | % | table |
| R-llm-19-36 | the Logrim 2022 study / Gofabran decoding: baseline accuracy | 54.3 | % | table |
| R-llm-19-37 | the Logrim 2022 study / Gofabran decoding: accuracy with the method | 54.4 | % | table |
| R-llm-19-38 | the Logrim 2022 study / Gofabran decoding: accuracy | 0.1 | % | table |
| R-llm-19-39 | the Logrim 2022 study / Gofabran decoding: 95% CI lower bound | -1.3 | % | table |
| R-llm-19-40 | the Logrim 2022 study / Gofabran decoding: 95% CI upper bound | 1.5 | % | table |
| R-llm-19-41 | the Fastum 2022 study / Thoradram retrieval: baseline accuracy | 79.0 | % | table |
| R-llm-19-42 | the Fastum 2022 study / Thoradram retrieval: accuracy with the method | 78.9 | % | table |
| R-llm-19-43 | the Fastum 2022 study / Thoradram retrieval: accuracy | -0.1 | % | table |
| R-llm-19-44 | the Fastum 2022 study / Thoradram retrieval: 95% CI lower bound | -1.4 | % | table |
| R-llm-19-45 | the Fastum 2022 study / Thoradram retrieval: 95% CI upper bound | 1.3 | % | table |
| R-llm-19-46 | mean gain (inverse-variance) for Gofabran decoding (3 studies): estimate | 0.2 | % | table |
| R-llm-19-47 | mean gain (inverse-variance) for Gofabran decoding (3 studies): 95% CI lower bound | -0.6 | % | table |
| R-llm-19-48 | mean gain (inverse-variance) for Gofabran decoding (3 studies): 95% CI upper bound | 1.0 | % | table |
| R-llm-19-49 | mean gain (inverse-variance) for Gofabran decoding (3 studies): heterogeneity I² | 0.0 | % | table |

## 5. Tables to build (exactly 2; this paper's own designs)
* Table 1, in section "Experiments": Characteristics of the studies. Layout: one column per study (the items are the rows). Numbers rows ending in: 01, 06, 11, 02, 07, 12, 03, 08, 13, 04, 09, 14, 05, 10, 15.
* Table 2, in section "Experiments": Effect estimates: accuracy. Layout: one row per study and object; one cell per estimate written as `estimate (lower to upper)`, with the word "to". Numbers rows ending in: 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 26, 27, 28, 29, 30, 41, 42, 43, 44, 45, 46, 47, 48, 49.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Logrim 2022 study on Gofabran decoding; the finding of the Fastum 2022 study on Thoradram retrieval.
* **Introduction**: the question (The performance of Gofabran decoding and Thoradram retrieval in zero-shot settings on Thipom-7B and Nimel-13B.); the finding of the Logrim 2022 study on Ragrer decoding, as a short sentence of context; the finding of the Logrim 2022 study on Gofabran decoding, as a clause inside a longer sentence about that study; the finding of the Fastum 2022 study on Thoradram retrieval, as the first sentence of a paragraph.
* **Studies on Ragrer decoding**: the finding of the Putrus 2022 study on Gofabran decoding, as a sentence in a list-like run of studies (still prose).
* **Experiments**: Table 1; Table 2; the finding of the Fastum 2022 study on Kabaso prompting, as a clause in a sentence about a neighbouring study.
* **Related Work**: the finding of the Fastum 2022 study on Gofabran decoding, as a comparison with another study of the paper.
* **Conclusion**: the conclusion (Gofabran decoding shows no gain in zero-shot settings on both Thipom-7B and Nimel-13B, while Thoradram retrieval also fails to show gains in these specific zero-shot evaluations.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
