---
title: "LOCAL: Local-Curvature Advantage Logit Regression for Scalable Policy Optimization"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.04462"
authors: ["Yingxiao Huo, Yihe Zhou, Adrian Mircea Nenu, Wendelin B\\\"ohmer, Mingfei Sun"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.04462v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

Policy optimization should account for how parameter updates change the policy distribution rather than their magnitude in parameter space. Natural policy gradient (NPG) and policy mirror descent (PMD) achieve this through parameter-space and state-wise curvature, respectively, and yield the same Boltzmann policy update for tabular softmax policies. This update determines the target logits only up to a state-dependent offset (SDO), since adding a common constant to all logits leaves the policy unchanged. While therefore negligible in the tabular setting, we show that the SDO becomes consequential under function approximation: fixing it during target fitting alters the curvature beyond the local Fisher geometry. We introduce LOCAL (Local-Curvature Advantage Logit Regression), which analytically profiles out the SDO and regresses only the policy-relevant relative logit changes. We show that the resulting objective preserves the local Fisher curvature in logit space and that its local linearization recovers NPG. We further derive a first-order implementation and a Top-$K$ approximation that makes the method practical for very large action spaces. LOCAL outperforms strong baselines on Atari and Procgen and performs comparably to PPO and GRPO in LLM post-training with RLHF and RLVR, showing that properly handling this seemingly redundant degree of freedom is important for policy learning with function approximation.
