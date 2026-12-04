---
title: "The Edge of Stability Modifies Non-Euclidean Mirror Descent Geometries"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.04880"
authors: ["Salah R. Chikhi"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2612.04880v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

When training neural networks with large step sizes, gradient descent typically operates at the edge of stability (EoS), where the sharpness of the loss remains close to $2/\eta$ and the loss oscillates while decreasing over longer timescales. In this paper, we investigate how the edge of stability affects mirror descent. We empirically observe that, across a range of mirror maps and neural network architectures, the largest eigenvalue of the Hessian preconditioned by the mirror metric approaches the same threshold $2/\eta$. We also characterize how the asymmetry of the Bregman divergence affects descent at large step sizes. Our main contribution is the empirical proof of an EoS and the derivation of a central flow for mirror descent, a differential equation approximating its time-averaged trajectory. Unlike in gradient descent, where the oscillations induce an implicit regularization of the loss, we find that in mirror descent they also modify the geometry of the optimizer itself. In particular, for separable mirror maps, the oscillations can either increase or decrease the effective learning rate of each coordinate, depending on the choice of mirror map. Our preliminary experiments show that the proposed central flow closely tracks the evolution of the training loss and generalized sharpness of mirror descent at the edge of stability.
