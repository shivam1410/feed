---
title: "ProtoCIL: Class-Incremental Learning for Protein Representations with Adaptive Prototypes"
category: "Genetics & Biology"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38469"
authors: ["Ziyuan Gao"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 50
guid: "oai:arXiv.org:2612.38469v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Protein function annotations continually expand as new enzyme classes are discovered, requiring models to incorporate new classes without retraining from scratch. Yet class-incremental learning for protein function prediction remains underexplored, especially under frozen protein encoders with highly heterogeneous embedding geometries. We present the first systematic benchmark for protein class-incremental learning, covering two enzyme datasets, five frozen protein encoders, and thirteen representative CIL baselines. Our benchmark reveals that no fixed-granularity approach, whether shared covariance, random projection, or learned subspace, scales reliably across encoders and class counts. We propose ProtoCIL, a training-free prototype method that adaptively decides how many covariance groups to share over frozen protein embeddings for Mahalanobis classification. ProtoCIL derives its target group count from intrinsic rank and sample size, then refines groups incrementally through validation-based splits as new classes arrive. ProtoCIL achieves the highest average accuracy on both datasets, 74.9% on Enzyme Reaction and 72.9% on EC Number. These results demonstrate that adapting the number of shared covariance groups to each encoder provides an effective principle for protein class-incremental learning.
