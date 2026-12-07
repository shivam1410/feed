---
title: "Adversarial stability of null-space and residual networks"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.06333"
authors: ["Noah Keltsch, Johannes Schwab, Benjamin Walder, Simon G\\\"oppel, J\\\"urgen Frikel, Markus Haltmeier"]
date: "Mon, 07 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2612.06333v1"
image: ""
generated: "2026-12-07T19:23:50+05:30"
---

Null-space networks add a learned correction to a regularized reconstruction only in the null space of the forward operator, so their output is consistent with the data. We show that, under adversarial perturbations, the reconstruction error splits exactly into a range and a null-space component. The range component equals that of the pseudoinverse, and its worst case is computable for given noise; the null-space component is identical for a null-space network and a residual network when their inner networks have the same weights, and is bounded by a local cross-calmness constant of this network. Accurate null-space completion forces this constant to be large for images that differ mainly in the null space. Experiments in limited-angle CT illustrate these results: data consistency controls the range but not the null space; attacks on the total error mainly measure the pseudoinverse, and the network is only tested by attacks on the null-space error.
