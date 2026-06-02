# data/

This module handles all data concerns:

- **tokenization.py** — Wrapping tokenizers, encoding/decoding, chat template application
- **sft_dataset.py** — Building prompt-completion pairs for supervised fine-tuning
- **preference_dataset.py** — Building chosen/rejected pairs for reward modeling and DPO
- **data_utils.py** — Collation, padding, batching, and shuffle utilities

## Inputs
Raw text datasets from HuggingFace Hub or local disk.

## Outputs
`torch.utils.data.Dataset` objects ready to feed into training loops.
