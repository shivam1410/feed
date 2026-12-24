---
title: "PASTree: Pairwise-Scored Tree-Based Speculative Decoding for Block-Parallel Drafters"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38485"
authors: ["Soohyun Cha, Joonseok Oh, Jungwon Lee, Eunji Jeong, Jijoong Moon"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2612.38485v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Block diffusion drafters have emerged as the state of the art for speculative decoding due to their low drafting overhead, but extending them to tree-structured candidates is non-trivial. Unlike autoregressive drafters, they predict a block of tokens in parallel rather than conditioning each token on the preceding one. Existing work thus builds trees using marginal probabilities, which we find suboptimal, since the ranking of candidates at each position remains the same regardless of the preceding token. We observe that recent block diffusion drafters include modules that score adjacent token pairs, and these scores can serve as a first-order approximate conditional probability that ranks candidates more accurately. Based on this observation, we propose PASTree, a training-free, pairwise-scored tree-based speculative decoding framework that scores tree nodes with this approximate probability. On the system side, we find that higher acceptance lengths do not directly translate into speedup in production serving frameworks due to non-negligible tree verification overhead. PASTree therefore also optimizes the two key verification operations, attention and gated delta net, by exploiting the tree topology. We implement PASTree in SGLang and evaluate it across various models, datasets, and hardware platforms. In our main evaluation, it achieves 1.17x and 1.14x average speedup over the state-of-the-art chain- and tree-based baselines, respectively, by both improving acceptance length and reducing verification overhead with tree-aware kernels.
