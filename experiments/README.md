# experiments/

This directory contains all experiment management artifacts:

```
experiments/
├── configs/        # YAML configs for each training run
├── logs/           # Training curves, loss plots, metrics (gitignored)
├── checkpoints/    # Saved model weights (gitignored)
└── notes/          # Experiment observations, hypotheses, conclusions
```

## Notes
- `checkpoints/` and `logs/` are excluded from version control via `.gitignore`
- `configs/` and `notes/` are tracked — they document what was run and why
- Every experiment should have a corresponding entry in `notes/`
