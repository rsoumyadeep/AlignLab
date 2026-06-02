# evaluation/

This module handles measuring model quality at each stage of the pipeline:

- **perplexity.py** — Perplexity on held-out evaluation sets
- **win_rate.py** — LLM-as-judge pairwise comparisons between model outputs
- **reward_scoring.py** — Scoring generated responses using the trained reward model
- **benchmarks.py** — Adapters for standard benchmarks (MT-Bench, AlpacaEval)

## Inputs
Model, tokenizer, evaluation dataset.

## Outputs
Scalar metrics, comparison tables, leaderboard-style summaries.
