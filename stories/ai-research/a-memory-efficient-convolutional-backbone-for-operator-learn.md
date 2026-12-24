---
title: "A Memory-Efficient Convolutional Backbone for Operator Learning on Structured Grids"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38464"
authors: ["Kyoungjin Jung, Dongwook Shin"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.38464v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

We introduce a new convolutional backbone for memory-efficient operator learning on structured grids. Each block maintains a fixed hidden width through repeated cycles of standard, depthwise, and pointwise convolutions. A linear pointwise projection at the end of each block reduces its output to a single scalar field for the next block. With blockwise activation recomputation, the proposed backbone uses 96\% less peak memory than U-Net in the training benchmark on the finest two-dimensional grid tested. On a fixed two-dimensional grid, we show that a single local convolutional block can approximate a sparse layer with finite element connectivity uniformly on compact input sets and that the network satisfies a conditional stability bound. Ablation studies examine the convolution types, block count, hidden width, and number of cycles per block. In two-dimensional Poisson experiments, DeepONet with the proposed branch achieves the lowest relative $H^1$ error with the fewest parameters among the three models tested. As a coefficient predictor in NeuFENet and FE-CON, the backbone attains errors close to the finite element discretization error with substantially fewer parameters than U-Net. For a three-dimensional Poisson problem, the proposed model's error also closely follows the FE discretization error. A single coarse-grid Poisson model provides the initial parameters for deeper fine-grid models across four target problems, including the nonlinear Ginzburg--Landau equation. Parameter transfer reduces the estimated target training time to the baseline loss threshold by 26--70\% with comparable test errors.
