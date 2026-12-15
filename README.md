```
ml-masters/
├── _docs-space/        cards, phases, work items (the study loop)
├── _docs/              your approved notes ("the textbook you wrote")
├── src/mlm/            your own code: autograd/, optim/, nn/, transformer/, probabilistic/, rl/
├── tests/              pytest: gradient checks and property tests (they show you understand it)
├── exercises/          your proofs and derivations, in Markdown with LaTeX
└── notebooks/          experiments and plots
```

# Curriculum: Master's level, in work-item order
- Math foundations. Linear algebra (Axler; matrix calculus from The Matrix Cookbook), probability and statistics (Casella & Berger), convex optimization (Boyd & Vandenberghe), information theory (Cover & Thomas, chapters 2–8).
- Learning theory. Understanding Machine Learning (Shalev-Shwartz & Ben-David) for PAC learning, VC dimension and generalization. ESL for the classical methods.
- Probabilistic ML. Bishop's PRML or Murphy's PML 1 & 2: Gaussians, EM, graphical models, variational inference, MCMC.
- Deep learning. Prince's Understanding Deep Learning and Bishop's Deep Learning: Foundations and Concepts. Build autograd from scratch, then MLPs, CNNs and optimizers (SGD → Adam), with gradient-check tests.
- LLMs. Transformers from scratch, tokenization (BPE), pretraining a small GPT, scaling laws, fine-tuning, RLHF/DPO, KV-cache inference, evaluation, interpretability. Stanford CS336 (Language Modeling from Scratch) and Karpathy's Zero to Hero are good spines.
- Generative models. VAEs, normalizing flows, diffusion. Each one is one derivation note plus one implementation.
- RL. Sutton & Barto, then policy gradients as the bridge back to RLHF.
