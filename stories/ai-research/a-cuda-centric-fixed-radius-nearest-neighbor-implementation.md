---
title: "A CUDA-centric fixed-radius nearest-neighbor implementation for point clouds"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.35755"
authors: ["Debashish Ratnam, Xiangyang Ju"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.35755v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

Fixed-radius nearest-neighbor (FRNN) search is a basic operation in scientific computing and in graph-based machine learning, where it builds the neighborhood graph that downstream models operate on. Existing GPU implementations, such as the widely used uniform-grid FRNN library for PyTorch, are fast, but their performance degrades as the dimension grows. We present libFRNN, an exact, standalone C++/CUDA FRNN library that is substantially faster than this baseline on point clouds with ten to thirty dimensions and a large cap on the number of neighbors per point. Its kernels were optimized with an AI-driven workflow described in a companion paper. Here we describe the resulting implementation, including the application of a principal-axis basis to the uniform grid: a principal component analysis (PCA) rotation aligns the grid axes with the highest-variance directions. The rotation is used only to assign and prune grid cells, and distances are evaluated in the original coordinates, so the output remains exact. On simulated ATLAS Inner Tracker (ITk) events, libFRNN builds identical graphs with a median speedup of 2.98x (up to 3.5x) and reduces peak GPU memory by 44%. Disabling only the rotation makes it 1.43x slower on these events and 1.3-1.6x slower on synthetic inputs with 12 to 32 dimensions and at least $5\times10^5$ points. On isotropic or uniform data, where no direction dominates, the rotation does not help; at 24 dimensions both grid libraries then scan nearly all points, and libFRNN is up to 1.2x slower than the original library at $10^5$ points and 1.2-1.8x faster at larger point counts. Below about $10^4$ points a tiled brute force is faster than either grid library. libFRNN can replace the original library in the graph-construction step of tracking pipelines based on graph neural networks (GNNs).
