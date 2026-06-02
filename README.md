# AlignLab 🧠

> A hands-on research and engineering project for building a complete **LLM alignment pipeline from scratch** — from transformer internals to RLHF and DPO.

---

## What is AlignLab?

AlignLab is a structured, learning-first project that walks through the full stack of modern LLM alignment:

- **Transformer internals** — understanding what you're fine-tuning before touching it
- **Supervised Fine-Tuning (SFT)** — instruction following with LoRA and QLoRA
- **Reward Modeling** — capturing human preferences into a scalar signal
- **RLHF with PPO** — the full reinforcement learning from human feedback loop
- **DPO** — direct preference optimization as an alternative to PPO

This is not a wrapper around HuggingFace APIs.  
Every component is built with the goal of **deep understanding** — motivated by math, implemented carefully, and connected to research.

---

## Project Philosophy

- **Build to understand**, not to ship fast
- **Learning-first**: concepts before code, intuition before formulas
- Rigorous **experimentation mindset**: hypothesis → metric → conclusion
- Simultaneously optimized for learning, engineering skill, and **interview preparation**

---

## Project Status

| Phase | Topic | Status |
|---|---|---|
| Phase 1 | Transformer Foundations & Language Modeling | 🔄 In Progress |
| Phase 2 | Supervised Fine-Tuning (SFT + LoRA/QLoRA) | ⏳ Planned |
| Phase 3 | Reward Modeling | ⏳ Planned |
| Phase 4 | RLHF with PPO | ⏳ Planned |
| Phase 5 | DPO + Alignment Evaluation | ⏳ Planned |

---

## Repository Structure

```
AlignLab/
├── data/               # Tokenization, dataset construction, preference pairs
├── models/             # Base LLM loading, LoRA, reward head, reference model
├── training/           # SFT, RM, PPO, and DPO training loops
├── inference/          # Generation, sampling strategies, PPO rollouts
├── evaluation/         # Perplexity, win rates, reward scoring, benchmarks
├── experiments/        # Configs, logs, checkpoints, experiment notes
└── notebooks/          # Exploration and visualization
```

---

## Roadmap

### Phase 1 — Transformer Foundations
**Goal**: Build deep intuition for how LLMs work before touching alignment.

Topics: Tokenization · Self-Attention · Causal Masking · Language Modeling Objective · Autoregressive Generation · Position Encodings (RoPE)

**Deliverable**: A minimal GPT-style language model trained on a small dataset.

---

### Phase 2 — Supervised Fine-Tuning
**Goal**: Learn how a pretrained LLM is adapted for instruction following.

Topics: SFT data formats · LoRA · QLoRA · Chat templates · Training stability

**Deliverable**: A LoRA fine-tuned open-source LLM on an instruction-following dataset.

---

### Phase 3 — Reward Modeling
**Goal**: Understand how human preferences are captured into a scalar signal.

Topics: Bradley-Terry model · Pairwise ranking loss · Reward model architecture · Reward hacking

**Deliverable**: A reward model trained on a human preference dataset.

---

### Phase 4 — RLHF with PPO
**Goal**: Implement the complete RLHF training loop.

Topics: Policy gradient · PPO · KL divergence regularization · Token-level rewards · TRL

**Deliverable**: A PPO-trained LLM using the SFT model as policy and the reward model as signal.

---

### Phase 5 — DPO and Evaluation
**Goal**: Understand DPO as an alternative to PPO, and rigorously evaluate aligned models.

Topics: DPO derivation · DPO vs. PPO tradeoffs · MT-Bench · AlpacaEval · Win rates

**Deliverable**: A DPO-trained model, evaluation harness, and experiment analysis comparing SFT → RLHF → DPO.

---

## System Architecture

```
data/ ──────────► models/ ──────────► training/
                                           │
                                           ▼
evaluation/ ◄───────────────────── inference/
                                           │
                                           ▼
                               experiments/ (configs, logs, checkpoints)
```

---

## Key Concepts Covered

| Area | Topics |
|---|---|
| Transformers | Attention, MLP, RMSNorm, Residual connections, RoPE |
| Fine-tuning | SFT, LoRA, QLoRA, PEFT |
| Alignment | RLHF, PPO, DPO, Reward Modeling |
| Evaluation | Perplexity, Win Rate, MT-Bench, AlpacaEval |
| Engineering | HuggingFace ecosystem, TRL, Accelerate, experiment tracking |

---

## Target Roles

This project directly prepares for:
- **ML Engineer** — training loops, optimization, scaling
- **AI Engineer** — LLM fine-tuning, deployment, evaluation
- **Applied Scientist** — reward modeling, alignment research, experimental design
- **LLM Engineer** — RLHF pipelines, preference learning, inference optimization

---

## Author

**Soumyadeep Roy**  
GitHub: [@rsoumyadeep](https://github.com/rsoumyadeep)  
Email: sdroy.csa.iisc@gmail.com

---

## License

MIT License — see [LICENSE](LICENSE) for details.
