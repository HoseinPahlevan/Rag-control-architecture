# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

Project type: Python (src-layout). Requires Python 3.10+.

Commands
- Install dependencies
  ```bash path=null start=null
  pip install pydantic langgraph duckduckgo_search tavily langchain-openai pytest
  ```
- Run tests (ensure imports from src/ work)
  ```bash path=null start=null
  # bash/zsh
  PYTHONPATH=src pytest -q
  ```
  ```bash path=null start=null
  # PowerShell
  $env:PYTHONPATH = "src"; pytest -q
  ```
- Run a single test
  ```bash path=null start=null
  PYTHONPATH=src pytest tests/test_smoke.py::test_import_and_run -q
  ```
- Run the pipeline CLI
  ```bash path=null start=null
  PYTHONPATH=src python scripts/run.py --system-file examples/quadrotor_system.py --out proposal.json
  ```
- Build/lint
  - Build: N/A (no packaging configured)
  - Lint/typecheck: Not configured in-repo

Environment
- RAG_SEARCH_PROVIDER: duckduckgo (default) | tavily
- TAVILY_API_KEY: required if RAG_SEARCH_PROVIDER=tavily
- OPENAI_API_KEY: optional; if set (and langchain-openai installed), synthesis uses OpenAI; otherwise heuristic fallback

High-level architecture
- Pipeline orchestration (langgraph)
  - `src/rag_control_architecture/graph.py` builds a StateGraph with nodes: parse_system → retrieve → synthesize. The pydantic `PipelineState` carries `metadata`, `references`, and final `proposal`.
- System parsing
  - `src/rag_control_architecture/system_parser.py` loads a Python "system file" (example in `examples/quadrotor_system.py`), extracts `states/inputs/outputs` via AST, and infers a coarse `type` (e.g., "quadrotor") by keywords in docstrings/comments.
- Retrieval
  - `src/rag_control_architecture/search/providers.py` selects a web search provider: DuckDuckGo (no key) or Tavily (API key). `src/rag_control_architecture/search/retriever.py` forms type-specific queries, aggregates and deduplicates results.
- Synthesis
  - `src/rag_control_architecture/synthesis/synthesizer.py` produces a JSON "proposal". If `OPENAI_API_KEY` is available, it prompts `ChatOpenAI`; otherwise a deterministic heuristic assembles typical control loops and mappings based on the inferred system type.

Repository layout (key paths)
- `examples/quadrotor_system.py`: minimal system definition used by tests and CLI
- `scripts/run.py`: small CLI wrapper writing `proposal.json`
- `src/rag_control_architecture/*`: core modules (parser, retrieval providers, synthesizer, pipeline)
- `tests/test_smoke.py`: smoke test for `run_pipeline`
