---
title: "Semantic Geometries of Data via Speciation Transitions in Diffusion Models"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25919"
authors: ["Tatum Middleton, Mert Okyay, Yifan F. Zhang, Xun Gao, Guangkuo Liu"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2612.25919v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Recent studies of speciation transitions show that diffusion models commit to semantic classes within narrow noise windows. Motivated by this phenomenon, we define a "semantic geometry" among classes from pairwise forward--backward transitions, in which an image is noised and then denoised: similar classes exchange at low noise, dissimilar ones at high noise. We theoretically show that this semantic geometry is naturally connected to the spacetime Fisher--Rao metric of diffusion dynamics, a principled but costly-to-compute geometry of the denoising process. On CIFAR-10, semantic geometry yields a reproducible leading hierarchy that is not ultrametric: categories do not nest cleanly, and some classes lie close to several groups at once. This structure persists across disjoint training on data subsets, distinct model architectures and noise schedules, and even the purely memorizing empirical posterior. Our results position forward--backward transitions as an operational probe of the semantic structure of a data distribution, one that is robust against architecture choice and data scarcity.
