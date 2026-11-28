# Karpathy LLM Wiki Blueprint

A ready-to-use scaffold for the **LLM Wiki** pattern described in
[Andrej Karpathy's idea file](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
(copy kept in [`docs/llm-wiki-idea.md`](docs/llm-wiki-idea.md)).

Instead of RAG, the LLM incrementally builds and maintains a persistent, interlinked
markdown wiki between you and your raw sources. You curate sources and ask questions;
the LLM does the bookkeeping.

## Layout

| Path | Layer | Owner |
|---|---|---|
| `raw/` | Raw sources (immutable) | You |
| `wiki/` | Generated markdown wiki | The LLM |
| `CLAUDE.md` / `AGENTS.md` | Schema: conventions and workflows | You + LLM |
| `tools/` | Small helper CLIs (search, lint) | Either |

Inside `wiki/`: `index.md` (catalog), `log.md` (append-only timeline), `overview.md`
(evolving synthesis), plus `sources/`, `entities/`, `concepts/`, `analyses/`.

## Quick start

1. Open this repo in Claude Code (or Codex etc.; `AGENTS.md` points to `CLAUDE.md`).
2. Drop a document into `raw/` (images go in `raw/assets/`).
3. Say: *"Ingest raw/my-article.md"*.
4. Ask questions; good answers get filed under `wiki/analyses/`.
5. Periodically say: *"Lint the wiki"*.
6. Browse `wiki/` in Obsidian (open the repo folder as a vault).

## Tools

```bash
python3 tools/search.py "query terms"   # simple ranked keyword search over wiki/
python3 tools/lint.py                   # broken links, orphans, index gaps
```

Both are dependency-free. For larger wikis consider [qmd](https://github.com/tobi/qmd).

Customise `CLAUDE.md` for your domain; the schema is meant to co-evolve.
