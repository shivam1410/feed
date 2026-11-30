---
title: "Adelic Neural Network Architectures via Universal Approximation"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35077"
authors: ["Maxime Guigon, Lucas Dixon, Julien Randon-Furling, Micha\\\"el E. Sander"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 10
guid: "oai:arXiv.org:2611.35077v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

Real and $p$-adic spaces offer complementary inductive biases for machine learning: $\mathbb{R}$ naturally represents smooth variations of magnitude, whereas the ultrametric tree structure of $\mathbb{Q}_p$ naturally captures hierarchies and modular arithmetic. Combining both in a single neural network is not straightforward because $\mathbb{R}$ is connected whereas $\mathbb{Q}_p$ is totally disconnected, so naive cross-field layers either break continuity or discard the ultrametric geometry. In this paper, we derive a new universal approximator on the proxi-adelic space $\mathbb{R}^{d_0}\times\prod_{i=1}^{M}\mathbb{Q}_{p_i}^{d_i}$, which combines real coordinates with $p$-adic coordinates for finitely many distinct primes. For continuous maps on $K_{\mathbb{R}}\times\prod_{i}\mathbb{Z}_{p_i}^{d_i}$, with $K_{\mathbb{R}}$ compact and connected, we show that the topology of the space largely constrains the form of an approximator. A real-valued output is approximated by finitely many real networks, each switched on by the indicator of a ball in the $p$-adic coordinates. A $p_i$-adic-valued output cannot depend on the real input at all, and depends on the other primes only through ball indicators. The result holds for any choice of universal real and $p$-adic approximators; instantiated with perceptrons and $p$-adic character networks, it yields an explicit universal layer. We then show that universality is preserved under two relaxations: replacing partitions by covers, which gives a successive refinement along the $p$-adic tree, and replacing ball indicators by their Fourier expansion, which turns the gating into a modulation by cosines of $p$-adic fractional parts.
