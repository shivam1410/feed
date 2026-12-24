---
title: "Diversity-Preserving RLVR via Information Projection"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38168"
authors: ["Yunlong Hou, Xintian Pan, Fengzhuo Zhang, Jiachun Pan, Zhichao Hou, Dirk Bergemann, Zhuoran Yang"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2612.38168v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Reinforcement Learning with Verifiable Rewards (RLVR), exemplified by Group Relative Policy Optimization (GRPO), is widely used for post-training of modern generative models. Although GRPO improves reasoning accuracy, it can also over-sharpen model output distributions, suppressing alternative correct responses and reducing solution diversity. We mitigate this issue through information projection, seeking the policy that best preserves the response diversity of the base model at a target expected reward. Divergence from the base policy serves as a proxy for diversity loss. To this end, we propose $\beta$-Bregman Policy Optimization ($\beta$BPO), a family of representation-based policy updates derived from information-projection dynamics under $\beta$-Bregman divergences. In a tabular model, we characterize the resulting projection flow and prove that it minimizes the corresponding divergence from the base policy at every attained reward level. Experiments on the Hyper-Grid task and HypoSpace benchmark illustrate that $\beta$BPO attains a reward-maximizing policy while preserving diversity among high-reward actions. Extensive experiments on mathematical reasoning further show that $\beta$BPO maintains competitive Pass@1 while improving Pass@$k$ at large sampling budgets, and achieves the $KL$-divergence-accuracy Pareto frontier, supporting information projection as a principled framework for mitigating over-sharpening during RLVR.
