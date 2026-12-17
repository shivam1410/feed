---
title: "Beyond Gaussian and Dirichlet $\\beta$-VAEs: Critical Thresholds for the Local Stability of Posterior Collapse"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25602"
authors: ["Delphine Doutsas, Bruno Figliuzzi"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2612.25602v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Posterior collapse hinders the ability of variational autoencoders (VAEs) to learn informative latent representations. Although previous works have established its link to the regularization strength $\beta$, existing characterizations remain largely confined to Gaussian models, with a recent extension to Dirichlet latents. We derive a general critical threshold $\beta_c$ separating saddle-point and local-minimum regimes of jointly stationary collapsed configurations in VAEs with affine decoders. Its spectral expression separates the contributions of the latent distribution, likelihood, and data distribution, allowing the threshold to be computed before training and recovering previously established thresholds. We further show that replacing the KL regularizer with a sufficiently regular $f$-divergence with $f''(1)>0$ rescales the threshold without eliminating the local-minimum regime. Experiments on existing VAEs demonstrate the predictive power of this threshold under standard training conditions, while revealing its sensitivity to influential observations and its limitations with alternative regularizers. Our findings provide a theoretically grounded reference scale for choosing $\beta$ across VAE models and datasets.
