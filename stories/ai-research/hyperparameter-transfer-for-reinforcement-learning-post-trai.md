---
title: "Hyperparameter Transfer For Reinforcement Learning Post-Training"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.02728"
authors: ["Yihe Dong, Gage DeZoort, Mufan Li"]
date: "Thu, 03 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2612.02728v1"
image: ""
generated: "2026-12-03T19:04:10+05:30"
---

Reinforcement learning (RL) post-training of language models can be unstable and sensitive to hyperparameter choices, requiring extensive tuning that is particularly costly for larger models. We investigate whether hyperparameters selected on a smaller model can transfer to wider and deeper models during RL post-training, with a focus on learning rates transfer. We show the Group Relative Policy Optimization (GRPO) objective is compatible with the CompleteP feature-learning scaling prescription. Across diverse verifiable-reward tasks and models with up to 3.6 billion parameters, the scaled parameterization supports more reliable learning rate transfer than the standard parameterization, with a wider shared range of high performing rates across widths. These results support tuning on smaller models as a practical approach to reducing the hyperparameter search cost of RL post-training.
