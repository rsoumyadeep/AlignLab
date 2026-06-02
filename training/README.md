# training/

This module contains training loops for each stage of the alignment pipeline:

- **sft_trainer.py** — Standard causal language model fine-tuning loop (Phase 2)
- **rm_trainer.py** — Pairwise ranking loss training for reward modeling (Phase 3)
- **ppo_trainer.py** — Full RLHF PPO loop: policy, reward, reference, value model (Phase 4)
- **dpo_trainer.py** — DPO loss computation and training (Phase 5)

## Inputs
Model, dataset, optimizer, training configuration.

## Outputs
Trained model checkpoints saved to `experiments/checkpoints/`.
