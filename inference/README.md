# inference/

This module handles text generation, rollout collection, and sampling strategies:

- **generator.py** — Top-k, top-p, temperature, and greedy sampling implementations
- **rollout.py** — Generating (prompt, response) pairs for PPO training rollouts
- **batch_inference.py** — Efficient batched generation for evaluation pipelines

## Inputs
Model, tokenizer, list of prompts, sampling configuration.

## Outputs
Generated token sequences (as IDs or decoded strings).
