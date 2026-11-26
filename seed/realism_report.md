# Realism check: real vs synthetic review papers

Made by `python -m paperfactory.realism real`. Per body paragraph. Each row: the means, then the effect size (KS D; Cramér's V for fact kinds) and the Holm-corrected p beside them, the raw p and n. Real side: generic name masking; synthetic side: world masking (as in realism_synth.json). Paragraph-level p-values are optimistic (paragraphs of one paper are not independent). Real-paper fact-kind shares are Haiku-judged, no seed to check.

## medicine (bench_medicine): n = 49 real, 49 synthetic papers

| property | real mean | synthetic mean | KS D / Cramér's V | p (Holm) | p raw | n papers real / synth | n real / synth |
|---|---|---|---|---|---|---|---|
| sent_len | 25.75 | 20.79 | D = 0.271 | 1.5e-39 | 5.1e-40 | 49 / 49 | 1682 / 968 paragraphs |
| hedges | 0.73 | 0.65 | D = 0.096 | 2.4e-05 | 2.4e-05 | 49 / 49 | 1682 / 968 paragraphs |
| cites | 1.16 | 0.04 | D = 0.472 | 1.3e-119 | 2.7e-120 | 49 / 49 | 1682 / 968 paragraphs |
| numbers | 5.48 | 2.79 | D = 0.189 | 1.8e-19 | 9.2e-20 | 49 / 49 | 1682 / 968 paragraphs |
| fact kinds (real: Haiku-judged, no seed to check) | add_attr 0.20, add_custom 0.47, add_effect 0.12, add_pool 0.09, add_relation 0.12 | add_attr 0.33, add_custom 0.27, add_effect 0.08, add_pool 0.05, add_relation 0.27 | V = 0.273 | 1.9e-54 | 4.8e-55 | 49 / 49 | 2414 / 1078 facts |

Fact-kind sample (Haiku-judged), synthetic side by writer: claude-haiku-5-5: 6 papers (same model as writer); qwen (orch-model): 9 papers.

Same with generic masking on both sides (n = 49 real papers):

| property | real mean | synthetic mean | KS D / Cramér's V | p (Holm) | p raw | n papers real / synth | n real / synth |
|---|---|---|---|---|---|---|---|
| sent_len | 25.75 | 21.21 | D = 0.249 | 2.9e-33 | 9.8e-34 | 49 / 49 | 1682 / 968 paragraphs |
| hedges | 0.73 | 0.63 | D = 0.096 | 2.4e-05 | 2.4e-05 | 49 / 49 | 1682 / 968 paragraphs |
| cites | 1.16 | 0.04 | D = 0.472 | 1.1e-119 | 2.7e-120 | 49 / 49 | 1682 / 968 paragraphs |
| numbers | 5.48 | 2.69 | D = 0.194 | 2.6e-20 | 1.3e-20 | 49 / 49 | 1682 / 968 paragraphs |

Invented-world sentences (detector hits): real 0, synthetic 8.

## law (bench_law): n = 24 real, 54 synthetic papers — small sample

| property | real mean | synthetic mean | KS D / Cramér's V | p (Holm) | p raw | n papers real / synth | n real / synth |
|---|---|---|---|---|---|---|---|
| sent_len | 28.66 | 21.91 | D = 0.344 | 5.4e-54 | 1.3e-54 | 24 / 54 | 924 / 1188 paragraphs |
| hedges | 1.06 | 0.41 | D = 0.313 | 8.4e-45 | 3e-45 | 24 / 54 | 924 / 1188 paragraphs |
| cites | 1.23 | 0.74 | D = 0.314 | 8.4e-45 | 2.8e-45 | 24 / 54 | 924 / 1188 paragraphs |
| numbers | 0.80 | 1.34 | D = 0.243 | 2e-27 | 2e-27 | 24 / 54 | 924 / 1188 paragraphs |
| fact kinds (real: Haiku-judged, no seed to check) | add_attr 0.14, add_custom 0.83, add_effect 0.00, add_relation 0.02 | add_attr 0.30, add_custom 0.49, add_effect 0.00, add_relation 0.21 | V = 0.396 | 1e-108 | 2e-109 | 24 / 54 | 2186 / 1036 facts |

Fact-kind sample (Haiku-judged), synthetic side by writer: claude-haiku-5-5: 6 papers (same model as writer); qwen (orch-model): 9 papers.

Same with generic masking on both sides (n = 24 real papers — small sample):

| property | real mean | synthetic mean | KS D / Cramér's V | p (Holm) | p raw | n papers real / synth | n real / synth |
|---|---|---|---|---|---|---|---|
| sent_len | 28.66 | 21.78 | D = 0.355 | 3.2e-57 | 8.1e-58 | 24 / 54 | 924 / 1188 paragraphs |
| hedges | 1.06 | 0.42 | D = 0.313 | 8.4e-45 | 3e-45 | 24 / 54 | 924 / 1188 paragraphs |
| cites | 1.23 | 0.75 | D = 0.314 | 8.4e-45 | 2.8e-45 | 24 / 54 | 924 / 1188 paragraphs |
| numbers | 0.80 | 1.39 | D = 0.250 | 6.8e-29 | 6.8e-29 | 24 / 54 | 924 / 1188 paragraphs |

Invented-world sentences (detector hits): real 0, synthetic 62.

## materials (bench_materials): n = 35 real, 55 synthetic papers

| property | real mean | synthetic mean | KS D / Cramér's V | p (Holm) | p raw | n papers real / synth | n real / synth |
|---|---|---|---|---|---|---|---|
| sent_len | 24.98 | 20.88 | D = 0.316 | 1.6e-53 | 5.4e-54 | 35 / 55 | 1302 / 1160 paragraphs |
| hedges | 0.41 | 0.68 | D = 0.163 | 9.5e-15 | 9.5e-15 | 35 / 55 | 1302 / 1160 paragraphs |
| cites | 1.81 | 1.20 | D = 0.317 | 5.3e-54 | 1.3e-54 | 35 / 55 | 1302 / 1160 paragraphs |
| numbers | 2.13 | 1.55 | D = 0.282 | 4.7e-43 | 2.3e-43 | 35 / 55 | 1302 / 1160 paragraphs |
| fact kinds (real: Haiku-judged, no seed to check) | add_attr 0.16, add_custom 0.69, add_effect 0.08, add_pool 0.00, add_relation 0.08 | add_attr 0.17, add_custom 0.40, add_effect 0.07, add_pool 0.05, add_relation 0.32 | V = 0.349 | 4.5e-145 | 9e-146 | 35 / 55 | 4703 / 870 facts |

Fact-kind sample (Haiku-judged), synthetic side by writer: claude-haiku-5-5: 5 papers (same model as writer); qwen (orch-model): 10 papers.

Same with generic masking on both sides (n = 35 real papers):

| property | real mean | synthetic mean | KS D / Cramér's V | p (Holm) | p raw | n papers real / synth | n real / synth |
|---|---|---|---|---|---|---|---|
| sent_len | 24.98 | 21.00 | D = 0.308 | 5.9e-51 | 2e-51 | 35 / 55 | 1302 / 1160 paragraphs |
| hedges | 0.41 | 0.68 | D = 0.163 | 9.5e-15 | 9.5e-15 | 35 / 55 | 1302 / 1160 paragraphs |
| cites | 1.81 | 1.19 | D = 0.317 | 5.3e-54 | 1.3e-54 | 35 / 55 | 1302 / 1160 paragraphs |
| numbers | 2.13 | 1.54 | D = 0.282 | 4.7e-43 | 2.3e-43 | 35 / 55 | 1302 / 1160 paragraphs |

Invented-world sentences (detector hits): real 3, synthetic 1.

## llm (bench_llm): n = 45 real, 57 synthetic papers

| property | real mean | synthetic mean | KS D / Cramér's V | p (Holm) | p raw | n papers real / synth | n real / synth |
|---|---|---|---|---|---|---|---|
| sent_len | 21.74 | 20.82 | D = 0.081 | 0.00033 | 0.00016 | 45 / 57 | 1736 / 1195 paragraphs |
| hedges | 0.45 | 0.69 | D = 0.127 | 5.3e-10 | 1.8e-10 | 45 / 57 | 1736 / 1195 paragraphs |
| cites | 2.15 | 1.36 | D = 0.230 | 1.5e-32 | 3.8e-33 | 45 / 57 | 1736 / 1195 paragraphs |
| numbers | 0.82 | 1.27 | D = 0.062 | 0.0089 | 0.0089 | 45 / 57 | 1736 / 1195 paragraphs |
| fact kinds (real: Haiku-judged, no seed to check) | add_attr 0.14, add_custom 0.78, add_effect 0.04, add_pool 0.00, add_relation 0.04 | add_attr 0.20, add_custom 0.40, add_effect 0.07, add_pool 0.05, add_relation 0.28 | V = 0.421 | 1.4e-162 | 2.8e-163 | 45 / 57 | 3433 / 865 facts |

Fact-kind sample (Haiku-judged), synthetic side by writer: claude-haiku-5-5: 5 papers (same model as writer); qwen (orch-model): 10 papers.

Same with generic masking on both sides (n = 45 real papers):

| property | real mean | synthetic mean | KS D / Cramér's V | p (Holm) | p raw | n papers real / synth | n real / synth |
|---|---|---|---|---|---|---|---|
| sent_len | 21.74 | 21.28 | D = 0.056 | 0.024 | 0.024 | 45 / 57 | 1736 / 1195 paragraphs |
| hedges | 0.45 | 0.67 | D = 0.126 | 7.2e-10 | 2.4e-10 | 45 / 57 | 1736 / 1195 paragraphs |
| cites | 2.15 | 1.32 | D = 0.230 | 1.5e-32 | 3.8e-33 | 45 / 57 | 1736 / 1195 paragraphs |
| numbers | 0.82 | 1.25 | D = 0.061 | 0.021 | 0.01 | 45 / 57 | 1736 / 1195 paragraphs |

Invented-world sentences (detector hits): real 7, synthetic 8.

## Writer targets for the next build (real-paper means)

Saved in `services/paper-factory/src/paperfactory/packs/targets/realism.json`. Mean per body paragraph with a paper-bootstrap 95% interval.

| field | n real papers | sentence length (words) | citations / 100 words | numbers / 100 words |
|---|---|---|---|---|
| medicine | 49 | 25.75 [24.58, 27.16] | 1.16 [0.95, 1.36] | 5.48 [4.66, 6.37] |
| law (small sample) | 24 | 28.66 [26.82, 30.70] | 1.23 [1.06, 1.40] | 0.80 [0.61, 1.02] |
| materials | 35 | 24.98 [24.17, 25.81] | 1.81 [1.63, 2.04] | 2.13 [1.80, 2.51] |
| llm | 45 | 21.74 [21.19, 22.35] | 2.15 [1.89, 2.42] | 0.82 [0.64, 1.02] |
