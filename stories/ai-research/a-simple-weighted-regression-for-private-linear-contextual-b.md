---
title: "A Simple Weighted Regression for Private Linear Contextual Bandits"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.04644"
authors: ["Xingyu Zhou"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2612.04644v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

We study linear contextual bandits with adversarial contexts under joint differential privacy (JDP), where both contexts and rewards are sensitive. We develop a simple weighted variant of LinUCB that achieves high-probability regret $\widetilde O(d\sqrt{T}+d^{5/2}\sqrt{\log(2/\delta)}/\varepsilon)$ under $(\varepsilon,\delta)$-JDP, where $d$ is the feature dimension and $T$ is the horizon. Thus, privacy incurs an additive cost that grows only polylogarithmically with $T$. Inspired by corruption-robust linear bandits, our key idea is to use uncertainty-dependent weights to control the sensitivity of regression statistics in the geometry relevant to prediction error. This allows us to keep the confidence radius at its nonprivate statistical scale and absorb the privacy cost through the regret associated with downweighting. We further develop a private rare-update mechanism that releases noisy regression increments over adaptively chosen disjoint blocks, avoiding tree-based continual release. The resulting algorithm maintains a single weighted ridge regression state, requires $O(d^2)$ storage beyond the current action set, and performs only $\widetilde O(d)$ regression updates with high probability.
