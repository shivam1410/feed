---
title: "Efficient Bandit Convex Optimization on the Euclidean Ball via Shared Orthogonal Basis Maintenance"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.04942"
authors: ["Linzhe He, Lijun Zhang"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 10
guid: "oai:arXiv.org:2612.04942v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

One-point bandit convex optimization against an adaptive adversary admits optimal dimension dependence in regret with second-order exploration, yet existing Newton-type methods incur high per-round computational cost due to dense matrix factorizations and constrained quadratic projections. On a $d$-dimensional Euclidean ball, we address this bottleneck by maintaining a single orthogonal basis in which the diagonal of the accumulated Hessian approximates the full matrix up to a constant factor. Using this shared basis, Gaussian sampling avoids matrix inversion, one round-robin matching of Jacobi rotations restores approximate diagonality in $\mathcal{O}(d^2)$ operations, and a diagonally preconditioned ball step contracts the quadratic optimality gap in $\mathcal{O}(d)$ operations. Combined with a single scalar curvature test for epoch restarts, the algorithm achieves a high-probability regret bound of $\mathcal{O}(\min\{T, d L_0 \sqrt{L(d+L)T}\})$ under conditionally centered subgaussian noise while using $\mathcal{O}(d^2)$ operations and $\mathcal{O}(d^2)$ memory per round, where $L_0 = \log(edT)$ and $L = C_0 \log(edT/\delta)$.
