# models/

This module handles model definitions, loading, adapter attachment, and weight management:

- **base_model.py** — Loading and wrapping a pretrained LLM from HuggingFace
- **reward_model.py** — Adding a scalar regression head on top of an LLM backbone
- **lora_model.py** — Applying LoRA/QLoRA adapters using PEFT
- **reference_model.py** — Frozen copy of the policy for KL divergence computation in PPO

## Inputs
Model name or checkpoint path, adapter config, quantization config.

## Outputs
`torch.nn.Module` instances ready for training or inference.
