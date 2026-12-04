# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

Demonstrations of LLM inference algorithms taken from research papers (e.g. decoding, sampling, and serving techniques), implemented as runnable Jupyter notebooks. The sibling repo `../llm-inference-notes` holds the user's written notes on the same papers; this repo is the code companion.

The repo is at an early stage: the uv project, the Zotero MCP config (`.mcp.json`) and the notebooks `notebooks/typical_sampling.ipynb` (locally typical sampling; Qwen2.5-1.5B on `mps`, ipywidgets), `notebooks/beam_search_regularized_map.ipynb` (beam search vs exact MAP and UID regularizers; MarianMT `opus-mt-de-en`, not Qwen: the small Qwen2.5 models showed no MAP degradation, see the intro cell) `notebooks/astar_lookahead.ipynb` (NeuroLogic A*esque lookahead heuristic, unconstrained part only, on beam search and top-k sampling; Qwen2.5-0.5B base, story continuation) and `notebooks/fudge_topic_control.ipynb` (FUDGE topic control: an exact-discriminator toy, then GPT-2 medium with the authors' pretrained future-word predictor, not Qwen, because that predictor reads GPT-2 token ids; the first run downloads it into the git-ignored `data/fudge/`, see the notebook's data cell), exist. There is no shared package yet: the notebooks are deliberately self-contained, with all code inline, and share only the widget/plot conventions, not code. Extract a package once a notebook needs code that another one already has. Update this file as the real structure appears.

## Tooling

- **Dependencies: `uv`.** Use `uv add <pkg>` / `uv add --dev <pkg>` and `uv sync`, not `pip`. Run things with `uv run ...`. Commit `pyproject.toml` and `uv.lock`.
- **Demo code: Jupyter notebooks.** Each algorithm or paper gets a notebook. Keep notebooks runnable top to bottom, and put code reused across notebooks in a small importable package rather than copy-pasting it.
- **Papers: Zotero via MCP**, same setup as `../llm-inference-notes`:
  - The `zotero` server is [zotero-mcp](https://github.com/54yyyu/zotero-mcp), configured in `.mcp.json` as `uvx --from 'zotero-mcp-server[semantic,pdf]' zotero-mcp serve` with `ZOTERO_LOCAL=true`, and exposed as `mcp__zotero__*` tools. `.mcp.json` is copied from the notes repo; each machine enables the server via `enabledMcpjsonServers` in the git-ignored `.claude/settings.local.json`.
  - It uses the Zotero local API, so the Zotero desktop app must be running with "Allow other applications on this computer to communicate with Zotero" enabled.
  - Use `zotero_semantic_search` for topic discovery and `zotero_search_items` for short author/title/year lookups. The semantic index is not auto-updated; refresh it with `zotero_update_search_database` after the user adds papers.
  - Treat Zotero as read-only unless the user asks otherwise.
- When implementing an algorithm from a paper, read the paper through Zotero first and cite it (citekey or title) in the notebook's intro cell. The matching note, if any, is in `../llm-inference-notes/notes/papers/<citekey>.md`.

## Commands

- `uv sync`: create `.venv` and install everything, including the dev group (JupyterLab, ipykernel, nbstripout, ruff).
- `uv run jupyter lab`: launch notebooks.
- `uv run ruff check .` / `uv run ruff format .`: lint and format.
- `uv run nbstripout --install`: one-time per clone, strips notebook outputs on commit (writes to `.git/config`).

- `uv run jupyter nbconvert --to notebook --execute notebooks/<name>.ipynb --output-dir <dir> --output executed.ipynb`: run a notebook headlessly (widget output is not saved, so render figures separately to inspect them). The first run downloads the model from Hugging Face.

No tests are defined yet. Algorithms are verified against the Hugging Face reference during development with throwaway scripts, not shipped in the notebook (e.g. `typical_filter` was checked against `transformers.TypicalLogitsWarper`, which requires `0 < mass < 1`, hence the τ slider max of 0.99; the A*esque beam search with λ=0 was checked against `model.generate(num_beams=k, suppress_tokens=...)` at fixed length). For `fudge_topic_control.ipynb`: the toy's FUDGE with the exact discriminator equals the enumerated `P(X | a)` (printed by the notebook); `generate` was compared token by token against a port of the authors' `predict_topic.py:predict` (24/24 identical over λ ∈ {0, 4, 8}, 4 topics, 2 seeds); the einsum attention in `FutureWordPredictor` matches the authors' 4-D formulation to 1e-5 (theirs needs ~4 GB per step for the 231-word religion bag and thrashed memory here); and the metric code reproduces the paper's Table 4 numbers on the authors' released generations (0.21 / 0.13 / 0.57 against 0.22 / 0.14 / 0.59). The authors' archive has wrapped 32-bit zip offsets, and its two big files are pickles, so the notebook corrects the offsets and loads them with `weights_only=True` and an allow-listed unpickler; keep it that way and never run the authors' scripts. Installed ML dependencies: torch, transformers, ipywidgets, matplotlib, numpy; add more with `uv add` as notebooks need them.
