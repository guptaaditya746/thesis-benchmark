# Experimental Log

## 1. Setting
* **Paper type:** an empirical comparison of reported results.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** Does the Rothetro prompting method consistently improve topic classification performance, or are earlier gains artifacts of small sample sizes?
* **Main conclusion to support:** The initial reported gain from Rothetro prompting in the Grokre 2021 study is not robust; a full-scale re-evaluation in the Fatha 2023 study shows no significant improvement, suggesting the method's effectiveness is context-dependent or negligible.

## 2. Sources
### Study
| Name | Short names | Details |
|---|---|---|
| the Fatha 2023 study | Fatha 2023 | year: 2023; model: Vetraser-7B; benchmark: the Stukavir-Topic benchmark; setting: zero-shot; summary: re-evaluates the theme probability scoring method on the full test set, finding no significant improvement over the baseline |
| the Fohor 2026 study | Fohor 2026 | year: 2026; model: Takron-13B; benchmark: the Buzobrer-Theme benchmark; setting: zero-shot; summary: attempts to replicate the findings of the 2022 study on retrieval-augmented theme extraction but fails to observe the same performance gains |
| the Grokre 2021 study | Grokre 2021 | year: 2021; model: Vetraser-7B; benchmark: the Stukavir-Topic benchmark; setting: zero-shot; summary: evaluates the effectiveness of theme probability scoring on a small subset of the topic classification benchmark |

### Method
| Name | Short names | Details |
|---|---|---|
| Thohethi retrieval | Thohethi | family: retrieval; summary: retrieves similar documents from a corpus to provide context for the model to infer the underlying topics of the target text |
| Thezestel decoding | Thezestel | family: decoding; summary: uses a constrained decoding strategy that forces the model to output only words from a predefined vocabulary of topic labels |
| Rothetro prompting | Rothetro | family: prompting; summary: instructs the model to identify the main themes in a document and assign a probability score to each theme before generating the final topic list |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Grokre 2021 study | reported a gain from | Rothetro prompting | Introduction | a sentence that first gives the setup, then the finding |
| the Grokre 2021 study | reported a gain from | Thohethi retrieval | Limitations | a contrast with one of the main findings |
| the Fatha 2023 study | reported no gain from | Thezestel decoding | Limitations | a contrast with one of the main findings |
| the Fatha 2023 study | reported no gain from | Rothetro prompting | Discussion | a clause inside a longer sentence about that study |
| the Fatha 2023 study | failed to replicate | the Grokre 2021 study | Thohethi retrieval: what the studies show | the first sentence of a paragraph |
| the Fohor 2026 study | reported no gain from | Rothetro prompting | The Grokre 2021 study | a clause in a sentence about a neighbouring study |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-42-01 | the Grokre 2021 study: evaluation examples | 7300 | n | table |
| R-llm-42-02 | the Grokre 2021 study: compute | 736 | GPU-h | table |
| R-llm-42-03 | the Fatha 2023 study: evaluation examples | 4100 | n | table |
| R-llm-42-04 | the Fatha 2023 study: compute | 348 | GPU-h | table |
| R-llm-42-05 | the Fohor 2026 study: evaluation examples | 1000 | n | table |
| R-llm-42-06 | the Fohor 2026 study: compute | 160 | GPU-h | table |
| R-llm-42-07 | the Grokre 2021 study / Rothetro prompting: baseline accuracy | 79.4 | % | table |
| R-llm-42-08 | the Grokre 2021 study / Rothetro prompting: accuracy with the method | 82.1 | % | table |
| R-llm-42-09 | the Grokre 2021 study / Rothetro prompting: accuracy | 2.7 | % | table |
| R-llm-42-10 | the Grokre 2021 study / Rothetro prompting: 95% CI lower bound | 1.6 | % | table |
| R-llm-42-11 | the Grokre 2021 study / Rothetro prompting: 95% CI upper bound | 3.9 | % | table |
| R-llm-42-12 | the Grokre 2021 study / Thohethi retrieval: baseline accuracy | 35.1 | % | table |
| R-llm-42-13 | the Grokre 2021 study / Thohethi retrieval: accuracy with the method | 40.0 | % | table |
| R-llm-42-14 | the Grokre 2021 study / Thohethi retrieval: accuracy | 4.9 | % | table |
| R-llm-42-15 | the Grokre 2021 study / Thohethi retrieval: 95% CI lower bound | 3.7 | % | table |
| R-llm-42-16 | the Grokre 2021 study / Thohethi retrieval: 95% CI upper bound | 6.0 | % | table |
| R-llm-42-17 | the Fatha 2023 study / Thezestel decoding: baseline accuracy | 42.1 | % | table |
| R-llm-42-18 | the Fatha 2023 study / Thezestel decoding: accuracy with the method | 42.2 | % | table |
| R-llm-42-19 | the Fatha 2023 study / Thezestel decoding: accuracy | 0.1 | % | table |
| R-llm-42-20 | the Fatha 2023 study / Thezestel decoding: 95% CI lower bound | -1.8 | % | table |
| R-llm-42-21 | the Fatha 2023 study / Thezestel decoding: 95% CI upper bound | 2.0 | % | table |
| R-llm-42-22 | the Fatha 2023 study / Rothetro prompting: baseline accuracy | 73.8 | % | table |
| R-llm-42-23 | the Fatha 2023 study / Rothetro prompting: accuracy with the method | 73.4 | % | table |
| R-llm-42-24 | the Fatha 2023 study / Rothetro prompting: accuracy | -0.4 | % | table |
| R-llm-42-25 | the Fatha 2023 study / Rothetro prompting: 95% CI lower bound | -2.3 | % | table |
| R-llm-42-26 | the Fatha 2023 study / Rothetro prompting: 95% CI upper bound | 1.5 | % | table |
| R-llm-42-27 | the Fohor 2026 study / Rothetro prompting: baseline accuracy | 64.3 | % | table |
| R-llm-42-28 | the Fohor 2026 study / Rothetro prompting: accuracy with the method | 63.7 | % | table |
| R-llm-42-29 | the Fohor 2026 study / Rothetro prompting: accuracy | -0.6 | % | table |
| R-llm-42-30 | the Fohor 2026 study / Rothetro prompting: 95% CI lower bound | -4.9 | % | table |
| R-llm-42-31 | the Fohor 2026 study / Rothetro prompting: 95% CI upper bound | 3.8 | % | table |
| R-llm-42-32 | mean gain (inverse-variance) for Rothetro prompting (3 studies): estimate | 1.7 | % | table |
| R-llm-42-33 | mean gain (inverse-variance) for Rothetro prompting (3 studies): 95% CI lower bound | 0.8 | % | table |
| R-llm-42-34 | mean gain (inverse-variance) for Rothetro prompting (3 studies): 95% CI upper bound | 2.7 | % | table |
| R-llm-42-35 | mean gain (inverse-variance) for Rothetro prompting (3 studies): heterogeneity I² | 76.9 | % | table |

## 5. Tables to build (exactly 2; this paper's own designs)
* Table 1, in section "Methods": Setup and results side by side. Layout: one row per study: its setup columns, then its effect; one cell per estimate written as `estimate (lower to upper)`, with the word "to". Numbers rows ending in: 01, 03, 05, 02, 04, 06, 07, 08, 09, 10, 11, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21.
* Table 2, in section "Methods": Pooled estimates and heterogeneity. Layout: one row per pooled object. Numbers rows ending in: 32, 33, 34, 35.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Fatha 2023 study on Rothetro prompting.
* **Introduction**: the question (Does the Rothetro prompting method consistently improve topic classification performance, or are earlier gains artifacts of small sample sizes?); the finding of the Grokre 2021 study on Rothetro prompting, as a sentence that first gives the setup, then the finding.
* **Methods**: Table 1; Table 2.
* **Thohethi retrieval: what the studies show**: the finding of the Fatha 2023 study on the Grokre 2021 study, as the first sentence of a paragraph.
* **The Grokre 2021 study**: the finding of the Fohor 2026 study on Rothetro prompting, as a clause in a sentence about a neighbouring study.
* **Discussion**: the finding of the Fatha 2023 study on Rothetro prompting, as a clause inside a longer sentence about that study.
* **Limitations**: the finding of the Grokre 2021 study on Thohethi retrieval, as a contrast with one of the main findings; the finding of the Fatha 2023 study on Thezestel decoding, as a contrast with one of the main findings; the conclusion (The initial reported gain from Rothetro prompting in the Grokre 2021 study is not robust; a full-scale re-evaluation in the Fatha 2023 study shows no significant improvement, suggesting the method's effectiveness is context-dependent or negligible.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
