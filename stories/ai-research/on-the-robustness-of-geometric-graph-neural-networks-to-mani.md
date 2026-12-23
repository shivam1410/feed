---
title: "On the Robustness of Geometric Graph Neural Networks to Manifold Perturbations"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.35909"
authors: ["Caio F. Deberaldini Netto, Joshua Brown, Luana Ruiz"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.35909v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

When graph neural networks (GNNs) are trained on graphs built from embeddings of manifold-valued data, the graph operator is tied to the data itself, so that perturbing a handful of embeddings can reshape every edge of the underlying kernel. Whether this fragility propagates to the output of the trained GNN is the question we address in this paper. Starting from a perturbation model at the level of the embeddings, we derive deterministic, expected, and high-probability bounds on the induced Gaussian-kernel deviation, and propagate them through a GNN to obtain an end-to-end output-stability guarantee that makes explicit the roles of the kernel bandwidth, the embedding geometry, the perturbation energy, the sample size, and the network amplification factor. Across four image-classification benchmarks, the resulting bounds predict, both in shape and in relative magnitude, the output deviations we observe in practice.
