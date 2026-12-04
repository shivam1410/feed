---
title: "RoBlock: Wide and Deep Scaling of Recommender Systems via Embedding Collapse Mitigation"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.04890"
authors: ["Guoming Li, Jian Yang, Junwei Pan, Shangyu Zhang, Yi Yang, Chao Zhou, Shudong Huang, Haijie Gu, Yifei Zhang, Menglin Yang"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2612.04890v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

Modern industrial recommender systems rely on scaling model capacity to improve performance, yet their effectiveness is fundamentally limited by embedding rank collapse, where embedding matrices lose representational capacity as models grow. Existing solutions focus mainly on width-wise scaling via multi-embedding, which parallelizes multiple embedding tables and has shown success in alleviating collapse. However, these methods configure only the initial embedding layer and fail to address depth-wise embedding collapse, which intensifies with increasing model depth and restricts benefits of deeper architectures. We propose RoBlock, a stackable building block that delivers dimensionally-robust embeddings by mitigating collapse across width and depth. RoBlock integrates three key components: (1) spectrum rebalancing through rank-1 update normalization to restore the spectrum distribution of embeddings, (2) an embedding decoupler guided by the Hilbert-Schmidt Independence Criterion (HSIC) to extract independent components while preserving spectrum robustness, and (3) embedding regeneration via a field-wise multi-head router to regenerate non-collapsed embedding sets, achieving benefits of multi-embedding within each block. Theoretical analysis establishes sufficient conditions under which RoBlock mitigates both width- and depth-wise collapse, and extensive experiments confirm that RoBlock consistently alleviates embedding collapse across layers and delivers significant gains with notable efficiency, and that the gains amplify as model width and depth scale.
