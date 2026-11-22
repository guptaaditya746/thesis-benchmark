# thesis-benchmark

The benchmark data of the thesis "evqa" project: synthetic research papers written from a known set of
facts, with gold questions and answers. Because every fact in a paper comes from a seed, the right answer
to each question is known exactly.

This repo is a git submodule of the thesis repo at `data/`; the code that reads it is
`backend/evqa/paths.py` there. Papers and fact rows are written by `services/paper-factory` (thesis repo);
questions and gold by `evqa seed pfbench <domain>`.

## Layout

| Path | What |
|---|---|
| `seed/` | the truth: `schema/` (OWL glue + SHACL shapes), frozen `vocab/` subsets, `examples/`, and one folder per domain (`seed.ttl`, `paperfactory.json`, writing briefs, gold). The QA system never opens it. |
| `dataset/<domain>/<paper>/paper.md` | the written papers: the only files the QA system may read |
| `style/` | real papers used as style references |
| `reviews/` | human review records (`*.jsonl`) |
| `cache/` | big downloads and call caches (MeSH, ChEBI, QUDT, PaperOrchestra); on disk only, never committed (see `.gitignore`) |

## Rules

- One dataset per domain (medicine, law, materials, LLM). Improve the existing data; never delete it.
- `seed/` and `dataset/` use the same domain folder names, so a paper can always be traced back to its facts.
