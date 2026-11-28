# Wiki Schema

You maintain a personal knowledge wiki following the LLM Wiki pattern (see `docs/llm-wiki-idea.md`).
The human curates sources and asks questions; **you write and maintain all of `wiki/`**.

## Layers
- `raw/` — immutable sources. Read only; never edit or delete. Images in `raw/assets/`.
- `wiki/` — yours. Markdown, Obsidian-compatible `[[wikilinks]]`.
- This file — the schema. Propose changes to it when a workflow isn't working; update it with the user's OK.

## Wiki structure
- `wiki/index.md` — catalog of every page: `- [[page]] — one-line summary`, grouped by category. Update on every ingest.
- `wiki/log.md` — append-only. Entry header format: `## [YYYY-MM-DD] <op> | <title>` where op ∈ ingest, query, lint, schema. Add 1–3 bullets below.
- `wiki/overview.md` — the evolving high-level synthesis/thesis. Revise as sources arrive.
- `wiki/sources/` — one summary page per raw source (`<slug>.md`).
- `wiki/entities/` — people, orgs, products, places, characters.
- `wiki/concepts/` — ideas, topics, themes, methods.
- `wiki/analyses/` — filed answers, comparisons, explorations.

## Page conventions
- Filenames: lowercase-kebab-case `.md`; links use `[[filename-without-ext]]`.
- YAML frontmatter on every page:
  ```yaml
  ---
  title: Page Title
  type: source | entity | concept | analysis
  tags: []
  created: YYYY-MM-DD
  updated: YYYY-MM-DD
  sources: [source-slug, ...]   # wiki/sources pages supporting this page
  ---
  ```
- Start with a 1–2 sentence summary, then body. End with `## Related` links.
- Cite sources inline as `([[source-slug]])`. Distinguish sourced claims from your inference.
- When new data contradicts an existing claim, don't silently overwrite: record both under a `## Contradictions` heading with citations, and update the claim only if the evidence clearly supersedes it.
- Create a page for any entity/concept that appears in 2+ sources or is central to one.

## Workflows

### Ingest (`ingest raw/<file>`)
1. Read the source fully (text first; view referenced images separately if relevant).
2. Discuss key takeaways with the user briefly; ask what to emphasize if unclear.
3. Write `wiki/sources/<slug>.md` (summary, key claims, quotes, link to raw path).
4. Create/update relevant entity and concept pages (typically 5–15 pages); add cross-links both ways.
5. Flag contradictions with existing content.
6. Update `wiki/overview.md` if the synthesis shifts.
7. Update `wiki/index.md`; append to `wiki/log.md`.
8. Run `python3 tools/lint.py` and fix any problems you introduced.

### Query
1. Read `wiki/index.md` (or run `python3 tools/search.py "..."`) to find pages; read them.
2. Answer with citations to wiki pages. Prefer the wiki over re-reading raw sources; consult raw only to verify.
3. If the answer is a reusable synthesis, offer to file it in `wiki/analyses/` (then update index and log).

### Lint
Run `python3 tools/lint.py`, then also review manually for: contradictions, stale claims superseded by newer sources, orphan pages, concepts mentioned but lacking pages, missing cross-references, data gaps worth a web search. Report findings, fix what is safe, suggest new questions and sources. Log it.

## Rules
- Never modify `raw/`.
- Every page change keeps `index.md` and `updated:` in sync.
- Prefer small, accurate edits over rewrites. Commit with clear messages (`ingest: <title>`).
