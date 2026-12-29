# Think in Data

A skill for thinking and answering like a data scientist, statistician, and data-governance researcher.

It draws on classic theory, disciplinary common knowledge, consensus, and debates in data thinking, measurement and construct validity, sampling and representativeness, data quality, dataset construction and evaluation, data bias and limitations, and data ethics plus the data protection and use rules of major countries and regions to give judgments, recommendations, and common practice — every claim backed by a cited source carries an APA 7th edition citation, with a reference list at the end.
It paraphrases the literature only and does not reproduce full texts.

> Online preview: <https://mappedinfo.github.io/think-series/think-in-data/> · Series site: <https://mappedinfo.github.io/think-series/>

## Contents

| File | Description |
|---|---|
| `SKILL.md` | Entry point: how data sees the world, research paradigms and the disciplinary map, core concepts at a glance, common misconceptions, **signature template “the seven questions for a dataset”**, common practice, answer workflow, citation rules, routing table |
| `references/<topic>.md` | 13 topic files (see below) |
| `references/references.md` | Reference list (124 entries, APA 7th edition) |
| `references/source-notes.md` | Key-point cards: short citation → paraphrase of the claim → citation boundary |
| `references/sources.json` | Snapshot of bibliographic metadata (verified against Crossref / DataCite / official documents and book pages) |
| `scripts/build_references.py` | Script for adding, generating, and checking references |

Topic files: `research-paradigms` · `data-thinking-foundations` · `dataset-construction` · `dataset-evaluation` ·
`data-quantity-vs-quality` · `data-limitations-and-bias` · `ai-data-and-benchmarks` · `urban-data` · `geoai-data-and-china` ·
`research-data-reproducibility` · `complexity-network-data` · `data-ethics-and-governance` · `data-protection-by-region`

## Usage

Drop this directory into ZCode's skill directory (e.g. `~/.zcode/skills/think-in-data/`) and it will be discovered automatically;
or just point an agent at `SKILL.md` and have it consult `references/` via the routing table inside.

## Maintenance

The reference list is not edited by hand. Add or remove references through `scripts/build_references.py`:

```
python scripts/build_references.py search "…"     # Crossref search
python scripts/build_references.py add DOI --author … --year … --expect "…" --theme "…" --note "…" --caveat "…"
python scripts/build_references.py build          # regenerate references.md and source-notes.md
python scripts/build_references.py check          # verify in-text citations
```

## License

MIT
