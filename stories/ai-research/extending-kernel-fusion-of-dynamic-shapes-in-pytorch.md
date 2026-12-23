---
title: "Extending Kernel Fusion of Dynamic Shapes in PyTorch"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.35687"
authors: ["Joshveer Grewal, Cyrus Desai, Eric Ni, Sam Desai"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.35687v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

Machine learning workloads frequently encounter variable sequence lengths, batch sizes, and image resolutions. While PyTorch's torch.compile supports these dynamic shapes through symbolic dimensions, TorchInductor often generates more kernels than it does for equivalent static shapes, increasing memory traffic and kernel launch overhead. We traced these missed fusions and organized our fixes into a four-category taxonomy: equalities the compiler had already recorded but did not use, equalities that hold only for some inputs, operations that a shape fact proves trivial, and supporting infrastructure. For the first category, every fusion decision now goes through one check that consults the recorded shape facts. For the second, the scheduler guards the most profitable blocked fusion and keeps the unfused graph as a fallback. All 26 shape-proven rewrites reduced the number of Metal launches on an Apple M5, with speedups of up to $9.17\times$, and 23 of them also shortened compilation. On NVIDIA A40 and RTX PRO 6000 Blackwell GPUs, splitting a normalized tensor into attention heads ran $1.17$--$1.30\times$ faster for a medium-sized input tensor, and up to $2.32\times$ faster for a large input tensor size on Blackwell.
