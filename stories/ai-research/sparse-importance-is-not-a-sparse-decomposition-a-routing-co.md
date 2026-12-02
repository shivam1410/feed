---
title: "Sparse Importance Is Not a Sparse Decomposition: A Routing-Consistency Check for Parameter Decomposition"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00458"
authors: ["Knud Rasmus S{\\o}nderbek, Danial Namazifard, Lukas Galke Poech"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.00458v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

Parameter decomposition methods aim to express a trained network as a sum of subcomponents, each corresponding to a distinct mechanism. Stochastic Parameter Decomposition (SPD) learns a causal importance function over rank-one subcomponents, and the sparsity of that assignment is read as evidence that a mechanism has been isolated. This evidence is never checked against the parameters it describes. We introduce an importance--routing consistency check, which tests an importance assignment against the learned weights by measuring what each subcomponent reads, writes, and routes into downstream subcomponents; the routing term needs only the weights and exposes cross-layer structure that SPD defers to post-hoc clustering. Alongside toy models, we evaluate it on the Toy Model of Geometry, a setting whose target function is determined by no one-dimensional projection of its inputs, so rank-one subcomponents are insufficient by construction. Across three importance functions, a relational Softmax--entropy variant produces near one-hot assignments over subcomponents remaining distributed across features: sparse importance does not entail a sparse decomposition, and only the check reveals it. Code: https://github.com/aisilab/spd-circuitry
