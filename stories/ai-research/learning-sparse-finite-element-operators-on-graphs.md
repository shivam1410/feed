---
title: "Learning Sparse Finite Element Operators on Graphs"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35298"
authors: ["Stefanos Bakirtzis"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2611.35298v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

Finite element methods (FEM) inherently induce graph structures that provide a natural interface to message passing. We show that the principal operations of FEM admit a common graph interpretation: local element interactions define messages, assembly becomes routing and aggregation, and sparse operator application and iterative solution can be realized through message passing on a mesh-induced graph. Building on this observation, we introduce GranFEM, a graph-native framework that supports both classical numerical FEM simulations and physics-consistent neural operator learning within the same representation. For static PDEs, we demonstrate that GranFEM is numerically equivalent to conventional FEM while reducing parts of the solution pipeline cost. More importantly, this graph-native representation enables a hybrid operator-learning formulation for time-dependent problems, in which FEM-derived discrete operators define the graph connectivity and physics-consistent baseline dynamics, while learning is restricted to local corrections of their edge interactions. In these settings, GranFEM achieves accurate long-horizon rollouts and strong in- and out-of-distribution accuracy across three time-dependent PDE benchmarks, whilst, as shown for the wave equation, the learned operator transfers without fine-tuning across fine mesh resolutions and domain transformations, attaining substantial inference speedups over numerical simulation at large scale.
