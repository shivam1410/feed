---
title: "Capturing High-Frequency Features Using HF-Boost Based Spectrally Adaptive Physics-Informed Neural Networks"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25426"
authors: ["Ridham Patel"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.25426v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Neural networks are known to exhibit spectral bias, often learning low-frequency components faster than high-frequency components. This limitation is especially important in scientific machine learning, where sharp gradients, boundary layers, shocks, and oscillatory solutions may carry substantial high-frequency content. We propose HF-Boost, a spectrally adaptive physics-informed neural network (PINN) training strategy that monitors the PDE residual in Fourier bands and increases the PDE-loss weight when high-frequency residual energy is prominent. On Burgers' equation and additional benchmark PDEs, the method improves high-frequency-region accuracy relative to fixed-weight PINN baselines.
