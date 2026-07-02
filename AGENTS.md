# AGENTS.md

## Cursor Cloud specific instructions

TopHumanWriting (`thw`) is a **backend-only Python package** (CLI + SDK) for exemplar-alignment
writing audits. There is **no web server, no database, and no long-running service** — everything
runs as one-shot CLI invocations (`thw ...`) or via the Python API. See `README.md` for the full
command reference and `pyproject.toml` for dependencies/entry points.

### Environment / running
- Dependencies live in a virtualenv at `.venv` (created by the startup update script). Activate it
  first: `source .venv/bin/activate`, or call binaries directly (`.venv/bin/thw`, `.venv/bin/pytest`).
- **Non-obvious dependency gotcha:** `pip install -e ".[all]"` installs Chroma but **not** FAISS,
  yet the citation bank (`aiwd/citation_bank.py`) and the default RAG path hardcode `import faiss`.
  A plain `thw run` therefore fails with `faiss import failed: No module named 'faiss'`. The update
  script installs `.[all,rag-faiss]` to cover this. Keep FAISS installed for any full `thw run`.
- `pytest` is not declared in `pyproject.toml`; the update script installs it separately for the suite.
- No linter/formatter is configured in the repo (`.gitignore` mentions `.ruff_cache`/`.mypy_cache`,
  but there is no ruff/mypy/black config). Use `python -m compileall tophumanwriting aiwd` as a
  lightweight syntax check.

### Models & network
- First semantic retrieval downloads a ~500 MB ONNX embedder from HuggingFace
  (`Xenova/paraphrase-multilingual-MiniLM-L12-v2`) into `TopHumanWriting_data/models/semantic`.
  Pre-fetch with `thw models download-semantic` (needs network the first time; cached afterward).
- All reusable artifacts (libraries, RAG/cite indexes, audit exports) are written under
  `TopHumanWriting_data/` (gitignored). Override with `TOPHUMANWRITING_DATA_DIR`.

### LLM (optional)
- LLM divide-and-conquer review and LLM-backed CiteCheck need an OpenAI-compatible API configured via
  env vars (`TOPHUMANWRITING_LLM_API_KEY`, `TOPHUMANWRITING_LLM_BASE_URL`, `TOPHUMANWRITING_LLM_MODEL`;
  fallbacks: `SKILL_LLM_*`, `OPENAI_*`). These are **not** set by default. Run with `--no-llm` to
  exercise the lexical/RAG/style core without a key; verify LLM connectivity with `thw llm test`.

### Quick end-to-end check
- Input must be **text-based** PDFs. A minimal run:
  `thw run --paper <target.pdf> --exemplars <folder_of_pdfs> --library-name demo --no-llm`
  writes an export bundle (`result.json` + `report.md`) whose path is printed at the end.
