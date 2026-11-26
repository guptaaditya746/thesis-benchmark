# Realism check: candidate real papers (proposal only)

Status: PROPOSAL. No full text or PDF was downloaded. Aditya picks before any download (on the cluster).
Full list with title, year, source, URL, licence, reason and topic: `realism_candidates.json` (same folder).

| domain | n | source mix | licence mix |
|---|---|---|---|
| medicine | 50 | Europe PMC / PMC OA (review, systematic review, meta-analysis), 5 topics x 10 | CC-BY 39, CC-BY-NC 11 |
| law | 50 | OpenAlex, open/hybrid law journals (GLJ, IDPL, CLSR, IPR, J Law Biosci, ...), 4 privacy/data-protection topics | CC-BY 44, public domain 3, CC-BY-NC 2, CC-BY-NC-SA 1 |
| materials | 50 | Europe PMC reviews 35 (mostly MDPI) + arXiv cond-mat.mtrl-sci reviews 15 | CC-BY 45, CC-BY-NC-SA 4, CC-BY-NC 1 |
| llm | 50 | arXiv surveys, 8 topics (decoding, prompting, RAG, ICL, evaluation, reasoning, fine-tuning, hallucination) | CC-BY 39, CC-BY-NC-SA 8, CC-BY-SA 2, CC0 1 |

Notes
- Licences: Europe PMC licence field; arXiv licence from the OAI-PMH record (110 llm records checked, default
  arXiv licence and ND rejected); law licence from OpenAlex only, so it must be confirmed on the publisher page.
- Word counts are not in search metadata. Law has pages x 550 when page ranges exist. Typical length from donor
  papers of the same type: medicine ~4,800, llm ~6,100, materials ~7,200, law ~6,800 words.
- arXiv relevance search is loose: a few llm items are off-topic (e.g. music foundation models, "survey data" for
  opinion polls); some materials items are about machining or interatomic potentials. Prune before approval.
- Medicine is skewed to 2024-2025 (Europe PMC relevance order). Law covers privacy and data-protection doctrine,
  closest to the synthetic data-privacy court papers.
- None of the 200 candidates is a donor paper (donor IDs and titles excluded).

## Option: use the review-type donor papers instead

Donors live at `data/cache/donors/` and are already downloaded with checked licences. The rule says "form only,
never shown to a writer model, never benchmark items". A realism measurement uses none of these: no writer sees
them and no question is made from them. So using them looks allowed, but it is Aditya's call. One catch: the
writers do not see donors yet, but forms.py plans to use donor layouts as templates. If that happens, realism
measured on donors would be partly circular.

| domain | review-type donors | types | licences |
|---|---|---|---|
| medicine | 57 | narrative_review 29, systematic_review_meta_analysis 28 | CC-BY 47, CC-BY-NC 10 |
| llm | 37 | survey | CC-BY 28, CC-BY-NC-SA 5, CC-BY-SA 3, CC0 1 |
| materials | 60 | review | CC-BY 57, CC-BY-NC 3 |
| law | 75 (+25 empirical legal studies) | doctrinal 74, case_comment 1 | CC-BY 65, CC-BY-NC 8, CC-BY-NC-SA 2 |

Caveat for law donors: the JATS converter dropped footnotes, so citations per 100 words would be undercounted
for footnote-cited law articles. LLM has only 37 surveys (under 50).
