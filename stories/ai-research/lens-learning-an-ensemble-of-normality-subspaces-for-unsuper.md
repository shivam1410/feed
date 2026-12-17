---
title: "LENS: Learning an Ensemble of Normality Subspaces for Unsupervised Anomaly Detection"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25968"
authors: ["Myeongchun Kim, Susik Yoon"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 48
guid: "oai:arXiv.org:2612.25968v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Unsupervised anomaly detection is critical in real-world applications where labels are scarce, and dimensionality reduction has been widely employed. However, compressing data into a latent space may discard diverse aspects of normality, and existing ensemble methods do not explicitly address normality missed by a single space. This paper presents LENS, a boosting-based ensemble framework that focuses subsequent latent spaces on data points with high reconstruction errors. LENS uses contribution-aware filtering to exclude points that dominate individual latent spaces and reliability-aware weighting to suppress points whose contributions are unstable across consecutive spaces. In comprehensive experiments on 57 datasets, LENS achieved higher average detection performance than the compared methods. It also trained in seconds and provided fast, memory-efficient inference by compressing its ensemble into a single interpretable scoring function whose inference cost is independent of ensemble size. The source code and supplementary material are available at https://myeongchun.github.io/LENS/.
