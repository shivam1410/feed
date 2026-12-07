---
title: "High-Probability Generalization Analysis of LoRA Training by SGD"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.06649"
authors: ["Cheng Shou, Yunwen Lei"]
date: "Mon, 07 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2612.06649v1"
image: ""
generated: "2026-12-07T19:23:50+05:30"
---

We study the optimization and generalization of low-rank adaptation (LoRA) when stochastic gradient descent updates both factors simultaneously on a finite training set. Smoothness of the loss in the weight matrix does not imply global smoothness in the factors, so the analysis must also control their growth during training. For nonnegative, smooth sample losses with bounded stochastic gradient variance, we establish a high-probability rate of $\widetilde{\mathcal O}(T^{-1/4})$ for the average squared empirical factor-gradient norm after $T$ iterations depending only logarithmically on the inverse failure probability. Under an additional bounded-sublevel-set condition, the rate improves to $\mathcal{O}\bigl(T^{-1/2}\log(4/\delta)\bigr)$ for sufficiently large training samples. To transfer these guarantees to the population gradients, we establish a uniform convergence bound that adapts to the empirical second moment of the factor gradients. Its dimension term reflects the parameter efficiency of LoRA: it depends on the $r(m+n)$ trainable entries of the two factors rather than the $mn$ entries of the full weight matrix. For a suitable training horizon, we obtain high-probability bounds on the average squared population factor-gradient norm of order $\widetilde{\mathcal O}\!\left(r^{3/2}\sqrt{(m+n)/N}\right)$ in the general case and $\widetilde{\mathcal O}\!\left(r(m+n)/N\right)$ under the additional uniform bounded-sublevel-set condition. We complement our theoretical analysis with experiments that illustrate factor growth and stationarity along LoRA-SGD trajectories.
