---
title: "The geometry of forgetting and plasticity in continual learning: A boundary-anchored three-protocol analysis framework"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38487"
authors: ["Songhan Li, Jiaxin Qi, Chunguo Wu, Bo Yang"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2611.38487v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Deep neural networks in continual learning face a fundamental dilemma: sequential training unavoidably trades off the retention of prior knowledge against the ability to acquire new knowledge. Conventional evaluation relies on coarse scalar metrics that obscure the geometric reorganization of internal representations, i.e., the way feature representations and classifier weights rearrange in their geometric structure across tasks. Here, we establish a boundary-anchored three-protocol analysis framework, encompassing independent, continual, and joint training, to evaluate continual learning algorithms against two interpretable extremes: independent training defines an idealized neural-collapse bound free from cross-task interference; joint training establishes an empirical structural ceiling attainable when all data are available simultaneously. Anchored against these two boundaries, we introduce a multidimensional geometric metric suite adapted from Neural Collapse criteria (NC1~NC4), with NC2 decomposed into Equiangularity (EA) and Equinormality (EN). Systematic evaluation of Classical BP, L2, Continual Backpropagation (CBP), and Elastic Weight Consolidation (EWC) reveals that continual learning universally perturbs representational geometry, most notably through the progressive decoupling of classifier weights and class means captured by NC3. By transforming continual learning evaluation from scalar performance tracking into a rigorous, mechanism-level structural diagnosis, this work furnishes a principled geometric foundation for the mechanistic design of future continual learners.
