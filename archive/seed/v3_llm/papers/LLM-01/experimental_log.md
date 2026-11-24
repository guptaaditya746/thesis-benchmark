# Experimental Log

## 1. Setting
* **Paper type:** an empirical comparison of reported results.
* **Setting:** Invented methods for large language models, tested on invented models and invented benchmarks in invented evaluation studies. Tasks, metrics and evaluation settings (zero-shot, few-shot, fine-tuned) are real concepts; model names, method names, benchmark names, authors and results are invented.
* **Question:** The reliability of decoding strategies for morphological consistency and the reproducibility of prompting gains in low-resource translation settings.
* **Main conclusion to support:** Constrained decoding provides consistent improvements in translation quality, whereas previously reported gains from chain-of-thought prompting are not replicable under identical conditions.

## 2. Sources
### Method
| Name | Short names | Details |
|---|---|---|
| Kabaso prompting | Kabaso | family: prompting; summary: uses a chain-of-thought prompt to break down the translation of a sentence into word-by-word alignment steps before generating the target language output |
| Ragrer decoding | Ragrer | family: decoding; summary: applies constrained beam search that enforces morphological consistency rules during the generation of the target sentence |
| Thetran adapter | Thetran | family: fine-tuning; summary: inserts small trainable adapter layers into a frozen multilingual model to specialize it for low-resource language pairs without updating the base weights |

### Study
| Name | Short names | Details |
|---|---|---|
| the Donar 2025 study | Donar 2025 | year: 2025; model: Tedroso-7B; benchmark: the Gofabran-MT benchmark; setting: few-shot, 5 examples; summary: re-runs the prompting setup from the 2022 study to verify the reported gains in translation quality |
| the Nodrana 2022 study | Nodrana 2022 | year: 2022; model: Tedroso-7B; benchmark: the Gofabran-MT benchmark; setting: few-shot, 5 examples; summary: tests whether chain-of-thought prompting improves translation quality by forcing the model to align words before generating the target sentence |
| the Vofal 2024 study | Vofal 2024 | year: 2024; model: Thoradram-13B; benchmark: the Gofabran-MT benchmark; setting: zero-shot; summary: applies constrained beam search to ensure morphological consistency in the generated translations, comparing against standard beam search |

## 3. Findings (data; state each in your own words)
Result meanings: reported a gain from = the study reports that the method raised the model's score on the benchmark over the baseline; reported no gain from = the study reports no clear difference from the baseline score on the benchmark for the method; reported a drop with = the study reports that the method lowered the model's score on the benchmark below the baseline; failed to replicate = the study re-ran an earlier study's setup and did not get its reported result.

| Study | Result | Source | State it first in | As |
|---|---|---|---|---|
| the Donar 2025 study | reported a drop with | Ragrer decoding | Related Work | a sentence that first gives the setup, then the finding |
| the Vofal 2024 study | reported a gain from | Ragrer decoding | Evidence on Kabaso prompting | a sentence that first gives the setup, then the finding |
| the Donar 2025 study | reported no gain from | Kabaso prompting | Introduction | a clause inside a longer sentence about that study |
| the Nodrana 2022 study | reported a gain from | Ragrer decoding | Experiments | a sentence in a list-like run of studies (still prose) |
| the Donar 2025 study | failed to replicate | the Nodrana 2022 study | Introduction | the first sentence of a paragraph |
| the Vofal 2024 study | reported a gain from | Kabaso prompting | Evidence on Kabaso prompting | its own sentence |
| the Vofal 2024 study | reported a gain from | Thetran adapter | Evidence on Kabaso prompting | a short sentence of context |

## 4. Numbers (data; every value exactly as written, in its placement)
| Row id | Item | Value | Unit | Placement |
|---|---|---|---|---|
| R-llm-01-01 | the Donar 2025 study: models compared | 8 | models | table |
| R-llm-01-02 | the Donar 2025 study: seeds | 5 | n | table |
| R-llm-01-03 | the Donar 2025 study: evaluation examples | 2450 | n | table |
| R-llm-01-04 | the Vofal 2024 study: models compared | 4 | models | table |
| R-llm-01-05 | the Vofal 2024 study: seeds | 1 | n | table |
| R-llm-01-06 | the Vofal 2024 study: evaluation examples | 6600 | n | table |
| R-llm-01-07 | the Nodrana 2022 study: models compared | 9 | models | table |
| R-llm-01-08 | the Nodrana 2022 study: seeds | 3 | n | table |
| R-llm-01-09 | the Nodrana 2022 study: evaluation examples | 5100 | n | table |
| R-llm-01-10 | the Donar 2025 study / Ragrer decoding: baseline accuracy | 78.8 | % | table |
| R-llm-01-11 | the Donar 2025 study / Ragrer decoding: accuracy with the method | 76.1 | % | table |
| R-llm-01-12 | the Donar 2025 study / Ragrer decoding: accuracy | -2.7 | % | table |
| R-llm-01-13 | the Donar 2025 study / Ragrer decoding: 95% CI lower bound | -5.0 | % | table |
| R-llm-01-14 | the Donar 2025 study / Ragrer decoding: 95% CI upper bound | -0.5 | % | table |
| R-llm-01-15 | the Vofal 2024 study / Ragrer decoding: baseline accuracy | 56.0 | % | table |
| R-llm-01-16 | the Vofal 2024 study / Ragrer decoding: accuracy with the method | 65.1 | % | table |
| R-llm-01-17 | the Vofal 2024 study / Ragrer decoding: accuracy | 9.1 | % | table |
| R-llm-01-18 | the Vofal 2024 study / Ragrer decoding: 95% CI lower bound | 7.9 | % | table |
| R-llm-01-19 | the Vofal 2024 study / Ragrer decoding: 95% CI upper bound | 10.3 | % | table |
| R-llm-01-20 | the Donar 2025 study / Kabaso prompting: baseline accuracy | 54.4 | % | table |
| R-llm-01-21 | the Donar 2025 study / Kabaso prompting: accuracy with the method | 55.0 | % | table |
| R-llm-01-22 | the Donar 2025 study / Kabaso prompting: accuracy | 0.6 | % | table |
| R-llm-01-23 | the Donar 2025 study / Kabaso prompting: 95% CI lower bound | -1.7 | % | table |
| R-llm-01-24 | the Donar 2025 study / Kabaso prompting: 95% CI upper bound | 2.8 | % | table |
| R-llm-01-25 | the Nodrana 2022 study / Ragrer decoding: baseline accuracy | 74.3 | % | table |
| R-llm-01-26 | the Nodrana 2022 study / Ragrer decoding: accuracy with the method | 77.4 | % | table |
| R-llm-01-27 | the Nodrana 2022 study / Ragrer decoding: accuracy | 3.1 | % | table |
| R-llm-01-28 | the Nodrana 2022 study / Ragrer decoding: 95% CI lower bound | 1.9 | % | table |
| R-llm-01-29 | the Nodrana 2022 study / Ragrer decoding: 95% CI upper bound | 4.3 | % | table |
| R-llm-01-30 | the Vofal 2024 study / Kabaso prompting: baseline accuracy | 48.3 | % | table |
| R-llm-01-31 | the Vofal 2024 study / Kabaso prompting: accuracy with the method | 54.0 | % | table |
| R-llm-01-32 | the Vofal 2024 study / Kabaso prompting: accuracy | 5.7 | % | table |
| R-llm-01-33 | the Vofal 2024 study / Kabaso prompting: 95% CI lower bound | 4.5 | % | table |
| R-llm-01-34 | the Vofal 2024 study / Kabaso prompting: 95% CI upper bound | 6.9 | % | table |
| R-llm-01-35 | the Vofal 2024 study / Thetran adapter: baseline accuracy | 49.4 | % | table |
| R-llm-01-36 | the Vofal 2024 study / Thetran adapter: accuracy with the method | 51.9 | % | table |
| R-llm-01-37 | the Vofal 2024 study / Thetran adapter: accuracy | 2.5 | % | table |
| R-llm-01-38 | the Vofal 2024 study / Thetran adapter: 95% CI lower bound | 1.3 | % | table |
| R-llm-01-39 | the Vofal 2024 study / Thetran adapter: 95% CI upper bound | 3.7 | % | table |
| R-llm-01-40 | mean gain (inverse-variance) for Ragrer decoding (3 studies): estimate | 5.0 | % | table |
| R-llm-01-41 | mean gain (inverse-variance) for Ragrer decoding (3 studies): 95% CI lower bound | 4.2 | % | table |
| R-llm-01-42 | mean gain (inverse-variance) for Ragrer decoding (3 studies): 95% CI upper bound | 5.8 | % | table |
| R-llm-01-43 | mean gain (inverse-variance) for Ragrer decoding (3 studies): heterogeneity I² | 98.0 | % | table |
| R-llm-01-44 | mean gain (inverse-variance) for Kabaso prompting (2 studies): estimate | 4.6 | % | table |
| R-llm-01-45 | mean gain (inverse-variance) for Kabaso prompting (2 studies): 95% CI lower bound | 3.5 | % | table |
| R-llm-01-46 | mean gain (inverse-variance) for Kabaso prompting (2 studies): 95% CI upper bound | 5.6 | % | table |
| R-llm-01-47 | mean gain (inverse-variance) for Kabaso prompting (2 studies): heterogeneity I² | 93.5 | % | table |

## 5. Tables to build (exactly 3; this paper's own designs)
* Table 1, in section "Related Work": Design of the studies compared. Layout: one row per study, sorted by year or size. Numbers rows ending in: 01, 04, 07, 02, 05, 08, 03, 06, 09.
* Table 2, in section "Evidence on Kabaso prompting": What each study reported (accuracy). Layout: one row per study and object; the estimate and the two CI bounds in three columns. Numbers rows ending in: 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 25, 26, 27, 28, 29, 20, 21, 22, 23, 24, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39.
* Table 3, in section "Experiments": Pooled estimates and heterogeneity. Layout: one row per pooled object. Numbers rows ending in: 40, 41, 42, 43, 44, 45, 46, 47.
* Write your own column headers from the item names; put each unit in its header.
* Row ids are for you only: never print a row id in the paper.

## 6. Conflict
* the Vofal 2024 study (reported a gain from) and the Donar 2025 study (reported no gain from) disagree about Kabaso prompting.

## 7. Outline (what goes in each section of this paper)
* **Abstract**: names the finding of the Donar 2025 study on the Nodrana 2022 study; the finding of the Vofal 2024 study on Kabaso prompting.
* **Introduction**: the question (The reliability of decoding strategies for morphological consistency and the reproducibility of prompting gains in low-resource translation settings.); the finding of the Donar 2025 study on Kabaso prompting, as a clause inside a longer sentence about that study; the finding of the Donar 2025 study on the Nodrana 2022 study, as the first sentence of a paragraph.
* **Related Work**: Table 1; the finding of the Donar 2025 study on Ragrer decoding, as a sentence that first gives the setup, then the finding.
* **Evidence on Kabaso prompting**: Table 2; the finding of the Vofal 2024 study on Ragrer decoding, as a sentence that first gives the setup, then the finding; the finding of the Vofal 2024 study on Kabaso prompting, as its own sentence; the finding of the Vofal 2024 study on Thetran adapter, as a short sentence of context.
* **Experiments**: Table 3; the finding of the Nodrana 2022 study on Ragrer decoding, as a sentence in a list-like run of studies (still prose).
* **Conclusion**: the conclusion (Constrained decoding provides consistent improvements in translation quality, whereas previously reported gains from chain-of-thought prompting are not replicable under identical conditions.).

## 8. Rules
* Do not invent evaluation studies and the methods and earlier studies they assess, findings, numbers, dates, designs or quotations.
* Keep the meaning of every result exact, but phrase it in your own words and vary the wording.
* State each finding first in the section its row names, in the form its row names. It may come up again elsewhere: at most 3 times in all.
* Copy every number exactly as the Numbers table gives it; pooled values are already computed.
* Report only the numbers of the Numbers table: this paper leaves the others out.
