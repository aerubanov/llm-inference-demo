# llm-inference-demo

Demonstrations of different LLM inference algorithms from research papers, implemented as runnable Jupyter notebooks.

## Setup

Requirements: [uv](https://docs.astral.sh/uv/) and Python 3.12 or newer (uv can install it for you).

```bash
git clone <repo-url>
cd llm-inference-demo

# create .venv and install all dependencies, including the dev group (JupyterLab, ipykernel, nbstripout, ruff)
uv sync

# one-time per clone: strip notebook outputs on commit (writes to .git/config)
uv run nbstripout --install

# launch notebooks
uv run jupyter lab
```

Then open a notebook from the `notebooks/` directory and run it top to bottom.

Notes:

- Notebooks that use a language model download it from Hugging Face on first run, so the first run needs network access
  and some disk space (see the notebook's description below for the model size).
- Notebooks pick the device automatically: Apple-silicon `mps` when available, otherwise `cpu`.
- Lint and format with `uv run ruff check .` and `uv run ruff format .`.
- To run a notebook headlessly (widget output is not saved):
  `uv run jupyter nbconvert --to notebook --execute notebooks/<name>.ipynb --output-dir <dir> --output executed.ipynb`.

## Notebooks

Each notebook covers one algorithm or paper and is self-contained. Its first cell cites the paper.

| Notebook | Topic | Description | Paper |
| --- | --- | --- | --- |
| [`typical_sampling.ipynb`](notebooks/typical_sampling.ipynb) | Decoding / sampling | Sample only tokens whose information content is close to the distribution's entropy; compared with greedy on a coin, a die and Qwen2.5-1.5B. | Meister et al., *Locally Typical Sampling* ([arXiv:2202.00666](https://arxiv.org/abs/2202.00666)) |
| [`beam_search_regularized_map.ipynb`](notebooks/beam_search_regularized_map.ipynb) | Decoding / search | Beam search versus exact MAP search and uniform-information-density regularizers, on German→English translation with MarianMT (~300 MB). | Meister et al., *If Beam Search is the Answer, What was the Question?* ([arXiv:2010.02650](https://arxiv.org/abs/2010.02650)) |
| [`astar_lookahead.ipynb`](notebooks/astar_lookahead.ipynb) | Decoding / search | A\*-style lookahead: rank each candidate token by its log-probability plus the likelihood of a short rollout (greedy, beam or sampled), added to beam search and top-k sampling; story continuation with Qwen2.5-0.5B (~1 GB). Unconstrained part only. | Lu et al., *NeuroLogic A\*esque Decoding: Constrained Text Generation with Lookahead Heuristics* ([arXiv:2112.08726](https://arxiv.org/abs/2112.08726)) |
| [`fudge_topic_control.ipynb`](notebooks/fudge_topic_control.ipynb) | Controlled generation | Reweight a language model's next-token probabilities with a discriminator that predicts whether the finished text will have an attribute. A toy chain where the discriminator is exact, then topic control on GPT-2 medium with the authors' pretrained future-word predictor, against weighted decoding. First run downloads about 1.2 GB (predictor) plus GPT-2 medium (~1.4 GB) into the git-ignored `data/fudge/`; the download can take from 15 minutes to an hour. | Yang & Klein, *FUDGE: Controlled Text Generation With Future Discriminators* ([arXiv:2104.05218](https://arxiv.org/abs/2104.05218)) |
| [`self_refine.ipynb`](notebooks/self_refine.ipynb) | Refinement | Generate, critique and rewrite with the same model: constrained generation (20 to 30 concepts per sentence, CommonGen-Hard) with Qwen2.5-3B-Instruct (~6 GB), step by step and over a small set, comparing the model's own feedback with generic, no and oracle feedback. First run downloads the data into the git-ignored `data/commongen_hard/`; decoding takes about 2 minutes. Constrained generation only. | Madaan et al., *Self-Refine: Iterative Refinement with Self-Feedback* ([arXiv:2303.17651](https://arxiv.org/abs/2303.17651)) |

More notebooks for other inference methods will be added to this table.
