# RAG Control Architecture

This project implements a Retrieval-Augmented Generation (RAG) workflow to discover and propose typical control architectures for a given dynamic system from a Python (.py) file.

## Features
- Parse a Python system file to extract metadata (states, inputs, outputs, inferred type).
- Retrieve web references about common control architectures (DuckDuckGo by default; optional Tavily).
- Synthesize a grounded proposal (loops, PID placements, mappings) via LangChain/LangGraph.
- Output a structured JSON proposal with metadata, references, architecture, and rationale.

## Quickstart
1) Python 3.10+
2) Optionally create a virtualenv
3) Install deps:
   pip install -r requirements.txt
4) Run with the example system:
   python scripts/run.py --system-file examples/quadrotor_system.py --out proposal.json

Environment variables:
- RAG_SEARCH_PROVIDER=duckduckgo|tavily (default: duckduckgo)
- TAVILY_API_KEY=... (only if using Tavily)
- OPENAI_API_KEY=... (optional, improves synthesis; otherwise a heuristic fallback is used)

## Project layout
- src/rag_control_architecture: core package
- scripts/run.py: CLI entry point
- examples/: sample system files
- tests/: basic smoke tests

## Notes
- Internet access is required for live web retrieval.
- The synthesis step prefers an LLM via LangChain; without it, a conservative heuristic proposal is produced.
