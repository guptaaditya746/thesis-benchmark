# Experimental Log

## 1. Setting
* **Paper type:** a position paper backed by pooled evidence.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** The reliability of graph-based keyword extraction methods compared to statistical baselines in zero-shot settings.
* **Main conclusion to support:** While early studies suggest graph-based methods like Trasor extraction outperform statistical baselines, subsequent re-evaluations indicate that these gains may not be statistically significant, highlighting the instability of such methods in zero-shot scenarios.

## 2. Sources
### Study
| Name | Short names | Details |
|---|---|---|
| the Braliram 2021 study | Braliram 2021 | year: 2021; model: Kolal-7B; benchmark: the Togobe-KW benchmark; setting: zero-shot; summary: evaluates the graph-based method on scientific abstracts, finding it outperforms the statistical baseline by 4.2 F1 points |
| the Femem 2023 study | Femem 2023 | year: 2023; model: Kolal-7B; benchmark: the Togobe-KW benchmark; setting: zero-shot; summary: re-evaluates the graph-based method with a different random seed, finding no statistically significant difference from the statistical baseline |
| the Lomakra 2022 study | Lomakra 2022 | year: 2022; model: Stosa-13B; benchmark: the Vidra-MS benchmark; setting: fine-tuned; summary: tests the neural method on multi-document news sets, reporting a significant improvement in ROUGE-L over extractive baselines |

### Method
| Name | Short names | Details |
|---|---|---|
| Gragol ranking | Gragol | family: statistical; summary: scores terms using inverse document frequency and term frequency within the document |
| Steferis summarization | Steferis | family: neural; summary: uses a sequence-to-sequence model to generate a summary and extracts the most frequent terms from it |
| Trasor extraction | Trasor | family: graph-based; summary: builds a co-occurrence graph of terms and ranks them by centrality to select keywords |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Lomakra 2022 study | reported a gain from | Trasor extraction | Experiments | a contrast with one of the main findings |
| the Lomakra 2022 study | reported a gain from | Steferis summarization | What the studies show | a sentence that first gives the setup, then the finding |
| the Femem 2023 study | reported no gain from | Gragol ranking | Studies on Trasor extraction | a short sentence of context |
| the Braliram 2021 study | reported a gain from | Trasor extraction | Experiments | a sentence in a list-like run of studies (still prose) |
| the Femem 2023 study | reported no gain from | Trasor extraction | What the studies show | the first sentence of a paragraph |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-03-01 | the Lomakra 2022 study: evaluation examples | 5600 | n | table |
| R-llm-03-02 | the Lomakra 2022 study: maximum context | 4096 | tokens | table |
| R-llm-03-03 | the Lomakra 2022 study: models compared | 8 | models | table |
| R-llm-03-04 | the Lomakra 2022 study: runs per setting | 1 | n | table |
| R-llm-03-05 | the Lomakra 2022 study: annotators | 5 | annotators | table |
| R-llm-03-06 | the Femem 2023 study: evaluation examples | 600 | n | table |
| R-llm-03-07 | the Femem 2023 study: maximum context | 32768 | tokens | table |
| R-llm-03-08 | the Femem 2023 study: models compared | 2 | models | table |
| R-llm-03-09 | the Femem 2023 study: runs per setting | 3 | n | table |
| R-llm-03-10 | the Femem 2023 study: annotators | 7 | annotators | table |
| R-llm-03-11 | the Braliram 2021 study: evaluation examples | 6900 | n | table |
| R-llm-03-12 | the Braliram 2021 study: maximum context | 32768 | tokens | table |
| R-llm-03-13 | the Braliram 2021 study: models compared | 8 | models | table |
| R-llm-03-14 | the Braliram 2021 study: runs per setting | 5 | n | table |
| R-llm-03-15 | the Braliram 2021 study: annotators | 6 | annotators | table |
| R-llm-03-16 | the Lomakra 2022 study / Trasor extraction: baseline accuracy | 74.5 | % | table |
| R-llm-03-17 | the Lomakra 2022 study / Trasor extraction: accuracy with the method | 76.5 | % | table |
| R-llm-03-18 | the Lomakra 2022 study / Trasor extraction: accuracy | 2.0 | % | table |
| R-llm-03-19 | the Lomakra 2022 study / Trasor extraction: 95% CI lower bound | 0.7 | % | table |
| R-llm-03-20 | the Lomakra 2022 study / Trasor extraction: 95% CI upper bound | 3.2 | % | table |
| R-llm-03-21 | the Lomakra 2022 study / Steferis summarization: baseline accuracy | 62.2 | % | table |
| R-llm-03-22 | the Lomakra 2022 study / Steferis summarization: accuracy with the method | 67.2 | % | table |
| R-llm-03-23 | the Lomakra 2022 study / Steferis summarization: accuracy | 5.0 | % | table |
| R-llm-03-24 | the Lomakra 2022 study / Steferis summarization: 95% CI lower bound | 3.8 | % | table |
| R-llm-03-25 | the Lomakra 2022 study / Steferis summarization: 95% CI upper bound | 6.3 | % | table |
| R-llm-03-26 | the Femem 2023 study / Gragol ranking: baseline accuracy | 69.6 | % | table |
| R-llm-03-27 | the Femem 2023 study / Gragol ranking: accuracy with the method | 69.9 | % | table |
| R-llm-03-28 | the Femem 2023 study / Gragol ranking: accuracy | 0.3 | % | table |
| R-llm-03-29 | the Femem 2023 study / Gragol ranking: 95% CI lower bound | -2.9 | % | table |
| R-llm-03-30 | the Femem 2023 study / Gragol ranking: 95% CI upper bound | 3.5 | % | table |
| R-llm-03-31 | the Braliram 2021 study / Trasor extraction: baseline accuracy | 77.3 | % | table |
| R-llm-03-32 | the Braliram 2021 study / Trasor extraction: accuracy with the method | 83.3 | % | table |
| R-llm-03-33 | the Braliram 2021 study / Trasor extraction: accuracy | 6.0 | % | table |
| R-llm-03-34 | the Braliram 2021 study / Trasor extraction: 95% CI lower bound | 4.7 | % | table |
| R-llm-03-35 | the Braliram 2021 study / Trasor extraction: 95% CI upper bound | 7.3 | % | table |
| R-llm-03-36 | the Femem 2023 study / Trasor extraction: baseline accuracy | 34.4 | % | table |
| R-llm-03-37 | the Femem 2023 study / Trasor extraction: accuracy with the method | 34.7 | % | table |
| R-llm-03-38 | the Femem 2023 study / Trasor extraction: accuracy | 0.3 | % | table |
| R-llm-03-39 | the Femem 2023 study / Trasor extraction: 95% CI lower bound | -2.9 | % | table |
| R-llm-03-40 | the Femem 2023 study / Trasor extraction: 95% CI upper bound | 3.5 | % | table |
| R-llm-03-41 | mean gain (inverse-variance) for Trasor extraction (3 studies): estimate | 3.7 | % | table |
| R-llm-03-42 | mean gain (inverse-variance) for Trasor extraction (3 studies): 95% CI lower bound | 2.8 | % | table |
| R-llm-03-43 | mean gain (inverse-variance) for Trasor extraction (3 studies): 95% CI upper bound | 4.5 | % | table |
| R-llm-03-44 | mean gain (inverse-variance) for Trasor extraction (3 studies): heterogeneity I² | 91.5 | % | table |

## 5. Tables to build (exactly 2; this paper's own designs)
* Table 1, in section "Gragol ranking": The studies at a glance. Layout: one column per study (the items are the rows). Numbers rows ending in: 01, 06, 11, 02, 07, 12, 03, 08, 13, 04, 09, 14, 05, 10, 15.
* Table 2, in section "What the studies show": Reported effects (accuracy). Layout: one row per study and object; one cell per estimate written as `estimate (lower to upper)`, with the word "to". Numbers rows ending in: 16, 17, 18, 19, 20, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 41, 42, 43, 44.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Lomakra 2022 study on Steferis summarization.
* **Studies on Trasor extraction**: the question (The reliability of graph-based keyword extraction methods compared to statistical baselines in zero-shot settings.); the finding of the Femem 2023 study on Gragol ranking, as a short sentence of context.
* **Gragol ranking**: Table 1.
* **What the studies show**: Table 2; the finding of the Lomakra 2022 study on Steferis summarization, as a sentence that first gives the setup, then the finding; the finding of the Femem 2023 study on Trasor extraction, as the first sentence of a paragraph.
* **Experiments**: the finding of the Lomakra 2022 study on Trasor extraction, as a contrast with one of the main findings; the finding of the Braliram 2021 study on Trasor extraction, as a sentence in a list-like run of studies (still prose).
* **Conclusion**: the conclusion (While early studies suggest graph-based methods like Trasor extraction outperform statistical baselines, subsequent re-evaluations indicate that these gains may not be statistically significant, highlighting the instability of such methods in zero-shot scenarios.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
