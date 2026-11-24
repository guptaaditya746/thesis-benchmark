# Experimental Log

## 1. Setting
* **Paper type:** a position paper backed by pooled evidence.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** The stability of retrieval and decoding method impacts across different evaluation settings.
* **Main conclusion to support:** There is a direct conflict in the literature regarding the impact of retrieval methods, with one study reporting a gain and another reporting no gain for the same method on the same benchmark.

## 2. Sources
### Study
| Name | Short names | Details |
|---|---|---|
| the Rokrar 2025 study | Rokrar 2025 | year: 2025; model: Thipom-7B; benchmark: the Vofal-Math benchmark; setting: zero-shot |
| the Tekos 2025 study | Tekos 2025 | year: 2025; model: Thipom-7B; benchmark: the Mupadem-QA benchmark; setting: zero-shot |
| the Grugofel 2025 study | Grugofel 2025 | year: 2025; model: Thipom-7B; benchmark: the Donar-Code benchmark; setting: few-shot |
| the Vomobral 2025 study | Vomobral 2025 | year: 2025; model: Thipom-7B; benchmark: the Donar-Code benchmark; setting: zero-shot |
| the Mopel 2025 study | Mopel 2025 | year: 2025; model: Thipom-7B; benchmark: the Mupadem-QA benchmark; setting: few-shot |

### Method
| Name | Short names | Details |
|---|---|---|
| Thoradram retrieval | Thoradram | family: retrieval |
| Ragrer decoding | Ragrer | family: decoding |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Mopel 2025 study | reported no gain from | Thoradram retrieval | Thoradram retrieval: what the studies show | a clause in a sentence about a neighbouring study |
| the Rokrar 2025 study | reported a drop with | Ragrer decoding | The studies compared > Datasets | a short sentence of context |
| the Tekos 2025 study | reported a gain from | Thoradram retrieval | The studies compared > Datasets | the last sentence of a paragraph, as its point |
| the Tekos 2025 study | reported a drop with | Ragrer decoding | The studies compared > Datasets | its own sentence |
| the Vomobral 2025 study | reported a gain from | Thoradram retrieval | Where the studies part | a clause in a sentence about a neighbouring study |
| the Grugofel 2025 study | reported no gain from | Thoradram retrieval | Thoradram retrieval: what the studies show | a sentence that first gives the setup, then the finding |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-04-01 | the Mopel 2025 study: seeds | 3 | n | table |
| R-llm-04-02 | the Mopel 2025 study: human raters | 4 | annotators | table |
| R-llm-04-03 | the Mopel 2025 study: maximum context | 4096 | tokens | table |
| R-llm-04-04 | the Mopel 2025 study: test items | 7000 | n | table |
| R-llm-04-05 | the Rokrar 2025 study: seeds | 3 | n | table |
| R-llm-04-06 | the Rokrar 2025 study: human raters | 2 | annotators | table |
| R-llm-04-07 | the Rokrar 2025 study: maximum context | 16384 | tokens | table |
| R-llm-04-08 | the Rokrar 2025 study: test items | 8600 | n | table |
| R-llm-04-09 | the Tekos 2025 study: seeds | 3 | n | table |
| R-llm-04-10 | the Tekos 2025 study: human raters | 2 | annotators | table |
| R-llm-04-11 | the Tekos 2025 study: maximum context | 16384 | tokens | table |
| R-llm-04-12 | the Tekos 2025 study: test items | 2000 | n | table |
| R-llm-04-13 | the Vomobral 2025 study: seeds | 3 | n | table |
| R-llm-04-14 | the Vomobral 2025 study: human raters | 7 | annotators | table |
| R-llm-04-15 | the Vomobral 2025 study: maximum context | 2048 | tokens | table |
| R-llm-04-16 | the Vomobral 2025 study: test items | 3700 | n | table |
| R-llm-04-17 | the Grugofel 2025 study: seeds | 5 | n | table |
| R-llm-04-18 | the Grugofel 2025 study: human raters | 4 | annotators | table |
| R-llm-04-19 | the Grugofel 2025 study: maximum context | 16384 | tokens | table |
| R-llm-04-20 | the Grugofel 2025 study: test items | 8800 | n | table |
| R-llm-04-21 | the Mopel 2025 study / Thoradram retrieval: baseline accuracy | 71.4 | % | table |
| R-llm-04-22 | the Mopel 2025 study / Thoradram retrieval: accuracy with the method | 71.9 | % | table |
| R-llm-04-23 | the Mopel 2025 study / Thoradram retrieval: accuracy | 0.5 | % | table |
| R-llm-04-24 | the Mopel 2025 study / Thoradram retrieval: 95% CI lower bound | -0.8 | % | table |
| R-llm-04-25 | the Mopel 2025 study / Thoradram retrieval: 95% CI upper bound | 1.7 | % | table |
| R-llm-04-26 | the Rokrar 2025 study / Ragrer decoding: baseline accuracy | 35.4 | % | table |
| R-llm-04-27 | the Rokrar 2025 study / Ragrer decoding: accuracy with the method | 33.3 | % | table |
| R-llm-04-28 | the Rokrar 2025 study / Ragrer decoding: accuracy | -2.1 | % | table |
| R-llm-04-29 | the Rokrar 2025 study / Ragrer decoding: 95% CI lower bound | -3.6 | % | table |
| R-llm-04-30 | the Rokrar 2025 study / Ragrer decoding: 95% CI upper bound | -0.7 | % | table |
| R-llm-04-31 | the Tekos 2025 study / Thoradram retrieval: baseline accuracy | 73.3 | % | table |
| R-llm-04-32 | the Tekos 2025 study / Thoradram retrieval: accuracy with the method | 80.0 | % | table |
| R-llm-04-33 | the Tekos 2025 study / Thoradram retrieval: accuracy | 6.7 | % | table |
| R-llm-04-34 | the Tekos 2025 study / Thoradram retrieval: 95% CI lower bound | 4.6 | % | table |
| R-llm-04-35 | the Tekos 2025 study / Thoradram retrieval: 95% CI upper bound | 8.8 | % | table |
| R-llm-04-36 | the Tekos 2025 study / Ragrer decoding: baseline accuracy | 38.1 | % | table |
| R-llm-04-37 | the Tekos 2025 study / Ragrer decoding: accuracy with the method | 31.0 | % | table |
| R-llm-04-38 | the Tekos 2025 study / Ragrer decoding: accuracy | -7.1 | % | table |
| R-llm-04-39 | the Tekos 2025 study / Ragrer decoding: 95% CI lower bound | -9.2 | % | table |
| R-llm-04-40 | the Tekos 2025 study / Ragrer decoding: 95% CI upper bound | -5.0 | % | table |
| R-llm-04-41 | the Vomobral 2025 study / Thoradram retrieval: baseline accuracy | 35.3 | % | table |
| R-llm-04-42 | the Vomobral 2025 study / Thoradram retrieval: accuracy with the method | 44.5 | % | table |
| R-llm-04-43 | the Vomobral 2025 study / Thoradram retrieval: accuracy | 9.2 | % | table |
| R-llm-04-44 | the Vomobral 2025 study / Thoradram retrieval: 95% CI lower bound | 7.4 | % | table |
| R-llm-04-45 | the Vomobral 2025 study / Thoradram retrieval: 95% CI upper bound | 11.0 | % | table |
| R-llm-04-46 | the Grugofel 2025 study / Thoradram retrieval: baseline accuracy | 41.3 | % | table |
| R-llm-04-47 | the Grugofel 2025 study / Thoradram retrieval: accuracy with the method | 41.6 | % | table |
| R-llm-04-48 | the Grugofel 2025 study / Thoradram retrieval: accuracy | 0.3 | % | table |
| R-llm-04-49 | the Grugofel 2025 study / Thoradram retrieval: 95% CI lower bound | -0.6 | % | table |
| R-llm-04-50 | the Grugofel 2025 study / Thoradram retrieval: 95% CI upper bound | 1.2 | % | table |
| R-llm-04-51 | mean gain (inverse-variance) for Thoradram retrieval (4 studies): estimate | 2.1 | % | table |
| R-llm-04-52 | mean gain (inverse-variance) for Thoradram retrieval (4 studies): 95% CI lower bound | 1.5 | % | table |
| R-llm-04-53 | mean gain (inverse-variance) for Thoradram retrieval (4 studies): 95% CI upper bound | 2.7 | % | table |
| R-llm-04-54 | mean gain (inverse-variance) for Thoradram retrieval (4 studies): heterogeneity I² | 97.0 | % | table |
| R-llm-04-55 | mean gain (inverse-variance) for Ragrer decoding (2 studies): estimate | -3.7 | % | table |
| R-llm-04-56 | mean gain (inverse-variance) for Ragrer decoding (2 studies): 95% CI lower bound | -4.9 | % | table |
| R-llm-04-57 | mean gain (inverse-variance) for Ragrer decoding (2 studies): 95% CI upper bound | -2.5 | % | table |
| R-llm-04-58 | mean gain (inverse-variance) for Ragrer decoding (2 studies): heterogeneity I² | 93.2 | % | table |

## 5. Tables to build (exactly 2; this paper's own designs)
* Table 1, in section "Ragrer decoding": Characteristics of the studies. Layout: one row per study, sorted by year or size. Numbers rows ending in: 01, 05, 09, 13, 17, 02, 06, 10, 14, 18, 03, 07, 11, 15, 19, 04, 08, 12, 16, 20.
* Table 2, in section "Experiments": Results by study: accuracy. Layout: one row per study and object; one cell per estimate written as `estimate (lower to upper)`, with the word "to". Numbers rows ending in: 21, 22, 23, 24, 25, 31, 32, 33, 34, 35, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 26, 27, 28, 29, 30, 36, 37, 38, 39, 40, 51, 52, 53, 54, 55, 56, 57, 58.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Tekos 2025 study on Thoradram retrieval; the finding of the Tekos 2025 study on Ragrer decoding; the finding of the Grugofel 2025 study on Thoradram retrieval.
* **Thoradram retrieval: what the studies show**: the question (The stability of retrieval and decoding method impacts across different evaluation settings.); the finding of the Mopel 2025 study on Thoradram retrieval, as a clause in a sentence about a neighbouring study; the finding of the Grugofel 2025 study on Thoradram retrieval, as a sentence that first gives the setup, then the finding.
* **Ragrer decoding**: Table 1.
* **The studies compared > Datasets**: the finding of the Rokrar 2025 study on Ragrer decoding, as a short sentence of context; the finding of the Tekos 2025 study on Thoradram retrieval, as the last sentence of a paragraph, as its point; the finding of the Tekos 2025 study on Ragrer decoding, as its own sentence.
* **Where the studies part**: the finding of the Vomobral 2025 study on Thoradram retrieval, as a clause in a sentence about a neighbouring study.
* **Experiments**: Table 2.
* **Conclusion**: the conclusion (There is a direct conflict in the literature regarding the impact of retrieval methods, with one study reporting a gain and another reporting no gain for the same method on the same benchmark.).

## 7. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
