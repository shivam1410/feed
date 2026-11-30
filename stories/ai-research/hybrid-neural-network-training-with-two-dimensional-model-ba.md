---
title: "Hybrid Neural Network Training with Two-Dimensional Model-Based Subspace Search"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35060"
authors: ["Churui Wang, Pengcheng Xie"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2611.35060v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

Training neural networks without derivatives is challenging because full-dimensional quadratic models require a number of coefficients that grows quadratically with the parameter dimension. We investigate 2D-MoSub, which constructs quadratic models in two-dimensional subspaces, as both a standalone optimizer and a complement to Adam. Two hybrid strategies are considered: periodic subspace interventions and an Adam phase followed by derivative-free refinement. In the reported noisy Ackley fitting experiment with 1,341 parameters, standalone 2D-MoSub reaches a lower mean squared error than finite-difference Adam. In a flow-matching experiment with 12,866 parameters, standalone search stagnates, whereas Adam and the hybrids reduce the loss; the available curves do not establish a consistent advantage of the hybrids over Adam. We analyze conditional unbiasedness and noise amplification for fixed-geometry stochastic quadratic models, characterize the limited guarantee provided by exact-loss acceptance, and derive stationarity bounds for randomized and deterministic hybrids with stochastic gradient steps. These bounds do not apply directly to Adam. The analysis also identifies the endpoint regularization needed for the reported flow-matching path and includes the cost of model construction and acceptance checks. Together, the results define conditions under which subspace training can be assessed without equating a small interpolation problem with dimension-independent training cost.
