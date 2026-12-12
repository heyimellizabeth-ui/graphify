# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Graphify (PyPI package `graphifyy`, CLI `graphify`) turns a folder of code, docs, papers, images or video into a queryable knowledge graph. It ships as an AI-assistant skill (`/graphify`) backed by a standalone Python library. `CONTRIBUTING.md` and `ARCHITECTURE.md` are the authoritative guides; read them before non-trivial changes.

## Commands

```bash
uv sync --all-extras            # matches CI; without extras, tests needing optional grammars/SDKs are skipped
uv run pre-commit install       # skillgen --check + ruff

uv run pytest tests/ -q                                   # full suite
uv run pytest tests/ -q -n auto -m "not serial"           # CI fast path (xdist)
uv run pytest tests/ -q -m serial                         # timing/concurrency-sensitive tests, run serially
uv run pytest tests/test_languages.py -q -k "rust"        # single file / filtered test

uv run ruff check .
uv run pyright

uv run python -m tools.skillgen --check    # are generated skill files up to date?
uv run python -m tools.skillgen --bless    # regenerate after editing a fragment
graphify update .                          # refresh graphify-out/ after code changes (AST-only, no API cost)
```

CI (`.github/workflows/ci.yml`) also runs `tools.skillgen --audit-coverage`, `--schema-singleton`, `--monolith-roundtrip` and `--always-on-roundtrip`.

## Architecture

Pipeline (each stage its own module under `graphify/`, communicating via plain dicts and NetworkX graphs):

```
detect() → extract() → build() → cluster() → analyze helpers → report.generate() → export.to_*()
```

- `detect.py` scans and categorizes the corpus; `extract.py` holds `extract()` + `collect_files()` and the suffix dispatch table. New language extractors go in their own module under `graphify/extractors/` (see `graphify/extractors/MIGRATION.md`); `extract.py` re-exports them. The `*_resolution.py` / `*_dispatch.py` modules do cross-file symbol resolution per language.
- `analyze.py` and `export.py` are sets of sibling functions, not single entry points. `wiki.py`, `serve.py` (MCP stdio/HTTP server, entry `graphify-mcp`), `watch.py`, `cache.py` (semantic cache), `security.py` (all URL/path/label validation) round it out.
- CLI entry: `graphify/__main__.py:main`.
- The module table in `ARCHITECTURE.md` is enforced by `tests/test_architecture_doc.py`, which imports every symbol named there; keep it in sync when renaming or changing signatures.
- Code is extracted deterministically via tree-sitter; docs/PDFs/images go through an LLM backend (`llm.py`, selected by API key or `GRAPHIFY_BACKEND`). Keep the two visibly separate: extracted fact vs. inference carry different confidence labels.

### Adding a language extractor
Add `extract_<lang>` in `graphify/extractors/`, register the suffix in `extract()`'s dispatch and `collect_files()`, add it to `CODE_EXTENSIONS` in `detect.py` and `_WATCHED_EXTENSIONS` in `watch.py`, add the tree-sitter dep to `pyproject.toml`, and add fixtures in `tests/fixtures/` plus tests in `tests/test_languages.py`.

### Generated skill files
The `skill-*.md` files and monoliths under `graphify/` are **generated** from `tools/skillgen/fragments/` (authoritative). Never hand-edit them: edit the fragment, then run `python -m tools.skillgen --bless`. CI and pre-commit fail on drift.

## Invariants (from CONTRIBUTING.md)

- A failed, partial, or smaller extraction must never overwrite valid persisted graph/cache state: zero-node guard and shrink guard run before writes; `to_json` runs before report side effects; cross-file edges survive incremental updates.
- Preserve provenance: a source-backed record must not lose to a richer sourceless stub.
- Deterministic passes must not depend on filesystem ordering, env vars, network, or model output. Tests must isolate env (e.g. clear `OPENAI_API_KEY`, `OLLAMA_HOST`).
- Bug fixes need a regression test that fails before the fix.
- Treat paths, source text, model output and URLs as untrusted; never interpolate them into shell or Python source. Route external input through `security.py`.
- Windows portability is first-class (separators, symlinks, abs/rel paths in caches).
- Reuse existing detection/ignore semantics (`.graphifyignore`) when walking project files; don't create a second corpus-boundary interpretation.
- `v8` is the upstream development branch. Commits use conventional prefixes (`fix:`, `feat(extract):`, …).

## Using the graph

`graphify-out/` holds this repo's own graph. Use `graphify-out/GRAPH_REPORT.md` for broad orientation and `graphify query "..."` / `graphify path A B` / `graphify explain X` for scoped questions; if `graphify-out/wiki/index.md` exists, navigate it instead of raw files. Do not use the graph as evidence when the task is about the graph's own correctness.
