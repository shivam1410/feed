---
title: "Born-FTT:Quantum-Inspired Density Estimation via Neural Functional Tensor Trains"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.04912"
authors: ["Yani Feng"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2612.04912v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

Generative modeling aims to learn high-dimensional probability distributions. Tensor train (TT) representations provide an efficient low-rank framework for modeling such distributions. Building on the probabilistic interpretation of quantum states, discrete TT-based generative models have been developed for high-dimensional discrete distributions, while their extension to continuous distributions remains less explored. We propose Born-FTT, a continuous quantum-inspired density estimation framework that represents a wavefunction as a neural functional tensor train (FTT), whose TT-core functions are parameterized by neural networks. The density is obtained by Born's rule: squaring the FTT representation and dividing by a normalization factor. This guarantees nonnegativity, tractable normalization, direct sampling and calculations of marginal distributions. We establish a Jensen-Shannon divergence bound that explicitly captures the dependence on the FTT rank, dimension, and smoothness through its TT-truncation term, along with an arbitrarily small network-approximation term. Experiments on density estimation, real-world data, PDEs, and statistical mechanics show that Born-FTT achieves competitive performance compared against related generative models.
