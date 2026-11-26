# Realism check: real vs synthetic review papers

Made by `python -m paperfactory.realism real`. Per body paragraph; effect size first (KS D; Cramer's V for fact kinds), then the means, raw p and Holm-corrected p. Real side: generic name masking; synthetic side: world masking (as in realism_synth.json). Paragraph-level p-values are optimistic (paragraphs of one paper are not independent).

## medicine (bench_medicine): 49 real, 49 synthetic papers

| property | effect | real mean | synthetic mean | p | p (Holm) | n paragraphs real / synth |
|---|---|---|---|---|---|---|
| sent_len | D=0.271 | 25.75 | 20.79 | 5.1e-40 | 1.5e-39 | 1682 / 968 |
| hedges | D=0.096 | 0.73 | 0.65 | 2.4e-05 | 2.4e-05 | 1682 / 968 |
| cites | D=0.472 | 1.16 | 0.04 | 2.7e-120 | 1.3e-119 | 1682 / 968 |
| numbers | D=0.189 | 5.48 | 2.79 | 9.2e-20 | 1.8e-19 | 1682 / 968 |
| fact kinds (judge claude-haiku-5-5) | V=0.273 | add_attr 0.20, add_custom 0.47, add_effect 0.12, add_pool 0.09, add_relation 0.12 | add_attr 0.33, add_custom 0.27, add_effect 0.08, add_pool 0.05, add_relation 0.27 | 4.8e-55 | 1.9e-54 | 2414 / 1078 facts |

Fact-kind sample by writer: claude-haiku-5-5: 6 papers (same model as writer); qwen (orch-model): 9 papers.

Same with generic masking on both sides: sent_len D=0.249 (Holm p 2.9e-33); hedges D=0.096 (Holm p 2.4e-05); cites D=0.472 (Holm p 1.1e-119); numbers D=0.194 (Holm p 2.6e-20).

Invented-world sentences (detector hits): real 0, synthetic 8.

## law (bench_law): 24 real, 54 synthetic papers — pending: only 24 real papers (< 25)

| property | effect | real mean | synthetic mean | p | p (Holm) | n paragraphs real / synth |
|---|---|---|---|---|---|---|
| sent_len | D=0.344 | 28.66 | 21.91 | 1.3e-54 | 5.4e-54 | 924 / 1188 |
| hedges | D=0.313 | 1.06 | 0.41 | 3e-45 | 8.4e-45 | 924 / 1188 |
| cites | D=0.314 | 1.23 | 0.74 | 2.8e-45 | 8.4e-45 | 924 / 1188 |
| numbers | D=0.243 | 0.80 | 1.34 | 2e-27 | 2e-27 | 924 / 1188 |
| fact kinds (judge claude-haiku-5-5) | V=0.396 | add_attr 0.14, add_custom 0.83, add_effect 0.00, add_relation 0.02 | add_attr 0.30, add_custom 0.49, add_effect 0.00, add_relation 0.21 | 2e-109 | 1e-108 | 2186 / 1036 facts |

Fact-kind sample by writer: claude-haiku-5-5: 6 papers (same model as writer); qwen (orch-model): 9 papers.

Same with generic masking on both sides: sent_len D=0.355 (Holm p 3.2e-57); hedges D=0.313 (Holm p 8.4e-45); cites D=0.314 (Holm p 8.4e-45); numbers D=0.250 (Holm p 6.8e-29).

Invented-world sentences (detector hits): real 0, synthetic 62.

## materials (bench_materials): 35 real, 55 synthetic papers

| property | effect | real mean | synthetic mean | p | p (Holm) | n paragraphs real / synth |
|---|---|---|---|---|---|---|
| sent_len | D=0.316 | 24.98 | 20.88 | 5.4e-54 | 1.6e-53 | 1302 / 1160 |
| hedges | D=0.163 | 0.41 | 0.68 | 9.5e-15 | 9.5e-15 | 1302 / 1160 |
| cites | D=0.317 | 1.81 | 1.20 | 1.3e-54 | 5.3e-54 | 1302 / 1160 |
| numbers | D=0.282 | 2.13 | 1.55 | 2.3e-43 | 4.7e-43 | 1302 / 1160 |
| fact kinds (judge claude-haiku-5-5) | V=0.349 | add_attr 0.16, add_custom 0.69, add_effect 0.08, add_pool 0.00, add_relation 0.08 | add_attr 0.17, add_custom 0.40, add_effect 0.07, add_pool 0.05, add_relation 0.32 | 9e-146 | 4.5e-145 | 4703 / 870 facts |

Fact-kind sample by writer: claude-haiku-5-5: 5 papers (same model as writer); qwen (orch-model): 10 papers.

Same with generic masking on both sides: sent_len D=0.308 (Holm p 5.9e-51); hedges D=0.163 (Holm p 9.5e-15); cites D=0.317 (Holm p 5.3e-54); numbers D=0.282 (Holm p 4.7e-43).

Invented-world sentences (detector hits): real 3, synthetic 1.

## llm (bench_llm): 45 real, 57 synthetic papers

| property | effect | real mean | synthetic mean | p | p (Holm) | n paragraphs real / synth |
|---|---|---|---|---|---|---|
| sent_len | D=0.081 | 21.74 | 20.82 | 0.00016 | 0.00033 | 1736 / 1195 |
| hedges | D=0.127 | 0.45 | 0.69 | 1.8e-10 | 5.3e-10 | 1736 / 1195 |
| cites | D=0.230 | 2.15 | 1.36 | 3.8e-33 | 1.5e-32 | 1736 / 1195 |
| numbers | D=0.062 | 0.82 | 1.27 | 0.0089 | 0.0089 | 1736 / 1195 |
| fact kinds (judge claude-haiku-5-5) | V=0.421 | add_attr 0.14, add_custom 0.78, add_effect 0.04, add_pool 0.00, add_relation 0.04 | add_attr 0.20, add_custom 0.40, add_effect 0.07, add_pool 0.05, add_relation 0.28 | 2.8e-163 | 1.4e-162 | 3433 / 865 facts |

Fact-kind sample by writer: claude-haiku-5-5: 5 papers (same model as writer); qwen (orch-model): 10 papers.

Same with generic masking on both sides: sent_len D=0.056 (Holm p 0.024); hedges D=0.126 (Holm p 7.2e-10); cites D=0.230 (Holm p 1.5e-32); numbers D=0.061 (Holm p 0.021).

Invented-world sentences (detector hits): real 7, synthetic 8.
