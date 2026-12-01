---
title: "Ratio-Free Policy Optimization: A Bias-Variance View of On-Policy Fine-Tuning"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38446"
authors: ["Xiaohu Xie, Shahin Boluki, Ketan Ramaneti, Apoorva Kumar, Benjamin Z. Yao"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 45
guid: "oai:arXiv.org:2611.38446v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Practical LLM reinforcement learning is never strictly on-policy: each batch of rollouts is reused for many optimizer steps, and rollouts come from a separate inference engine. We show that GRPO degrades under both drifts, and collapses on coding, and explain why. We formalize on-policy fine-tuning (OPFT), updating a model on its own rollouts, as a loop of which GRPO and iterative rejection-sampling SFT are realizations, and propose Ratio-Free Policy Optimization (RFPO), which optimizes the surrogate $J_{\text{RF}}(\pi_\theta) = E_{\pi_{\text{old}}}[A \log \pi_\theta]$, a reward-weighted maximum-likelihood objective with no importance ratio. Three mechanisms make this surrogate stable: z-score advantages, negative samples, and a per-token trust region; the analysis also explains the collapse of iterative rejection-sampling SFT. A bias-variance analysis, checked by measuring both gradient estimators against a fresh on-policy gradient, shows that the importance-weighted estimator's error grows with drift while the ratio-free one pays a small surrogate bias, so RFPO has the lower MSE once drift is large. On Qwen3-4B trained on POLARIS (math) and DeepCoder (coding), as optimizer steps per batch grow from 1 to 8 to 32, GRPO degrades from 0.879 to 0.861 to 0.824 on MATH-500 and collapses on LiveCodeBench-v6 (0.67 to 0.38 to 0.24), while RFPO stays at 0.873-0.875 and 0.67, matching strict on-policy GRPO. Under rollout-engine drift (8 steps per batch), GRPO collapses (MATH-500 0.861 to 0.718, coding 0.38 to 0.04) while RFPO is nearly unaffected (0.866 / 0.67). Needing no reference model, KL term or importance ratio, RFPO is also 1.4x faster per step than KL-free GRPO at the same mini-batch size on math.
