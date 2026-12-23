---
title: "Graph-Informed MLPs: Exploring the Utility-Verifiability Trade-off in Graph Learning"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.35751"
authors: ["Qinwen Ge, Ping He, Anne Tumlin, Soheil Kolouri, Taylor Johnson, Tyler Derr"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.35751v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

Many real-world systems are inherently relational. Graph neural networks (GNNs) exploit these relationships to improve predictive utility, but their message-passing operations introduce dependencies that make formal verification computationally expensive or even infeasible. Conversely, conventional multilayer perceptrons (MLPs) are generally easier to verify but sacrifice predictive utility by ignoring graph structure. In this work, we investigate whether graph-informed MLPs can provide a favorable balance by retaining relational information without requiring message passing in the learned prediction architecture. We examine two complementary approaches: (i) GNN-to-MLP knowledge distillation, which transfers graph-informed knowledge through training, and (ii) graph feature precomputation, which decouples graph aggregation from learned nonlinear transformations. For the latter, we develop an exact projection-composition formulation that enables formal verification against perturbations of the original node features. Using CORA, we systematically evaluate predictive utility, certified robustness, and verification efficiency across five graph-learning benchmarks. Graph feature precomputation can substantially improve predictive utility while retaining efficient verification under localized perturbations. On CiteSeer, for example, SIGN achieves 71.8\% accuracy with a 96.0\% certified rate, compared with 55.2\% accuracy for a conventional MLP. However, knowledge distillation provides substantial predictive improvements on four of the five benchmarks but yields lower certified rates than conventional MLPs at $\varepsilon=0.01$, while all-node perturbations reveal significant verification challenges for SIGN arising from input dimensionality. These findings demonstrate that the benefits depend on how relational information is incorporated and the perturbations being verified.
