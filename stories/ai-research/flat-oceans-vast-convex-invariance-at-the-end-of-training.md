---
title: "Flat oceans: vast convex invariance at the end of training"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35280"
authors: ["Giulia Lanzillotta, Thomas Hofmann"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2611.35280v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

Flatness plays a central role in neural network optimization, Bayesian inference and generalization, yet commonly used characterizations are numerically delicate and limited to local approximations. We discover and characterize flat oceans: large, high-dimensional convex regions in parameter space within which a network's outputs on a given dataset remain exactly or approximately constant. Our analysis starts from an exact decomposition of the non-linear terms in the network response into a polynomial capturing cross-layer interactions and an activation-dependent residual. Differently from prior work, we approach the question of functional invariance constructively. We design procedures to describe flat oceans around any parameter which run in polynomial-time and use simple linear algebra. Our construction is precise and works across several architectures and activation functions. Experiments show that large invariant spaces emerge and persist during training, with sampled directions remaining approximately invariant far beyond generic parameter directions.
