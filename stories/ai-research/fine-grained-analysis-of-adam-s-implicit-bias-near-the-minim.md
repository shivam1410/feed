---
title: "Fine-Grained Analysis of Adam's Implicit Bias Near the Minimizer Manifold"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00236"
authors: ["Kaixin Zhang, Haodong Wen, Xinghan Li, Kaifeng Lyu"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.00236v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

The implicit bias of stochastic gradient descent (SGD) has been widely studied. But the implicit bias of Adam, one of the most widely used adaptive gradient methods (AGMs), remains less well understood. A key difficulty is that the model parameters and the adaptive preconditioner evolve on different timescales, depending on how $1-\beta_2$ scales with the learning rate $\eta$, where $\beta_2$ is the second-moment decay coefficient. Under the scaling $1-\beta_2=\Theta(\eta^2)$, termed the "2-scheme", Li et al. (2025) characterized Adam's dynamics near a manifold of loss minimizers and showed that Adam implicitly reduces a form of sharpness different from that associated with SGD. In practice, however, $1-\beta_2$ can be much larger than $\eta^2$, motivating the study of the scaling $1-\beta_2=\Theta(\eta^\alpha)$ with $\alpha < 2$. In this work, we resolve the case where $1 \leq \alpha < 2$. We derive the limiting dynamics of AGMs, including Adam, over $O(\eta^{-2})$ iterations and characterize the resulting implicit bias with $1 \leq \alpha < 2$, along with the convergence guarantees for approaching and remaining near the minimizer manifold. Under label noise, we recover the sharpness characterization of the 2-scheme for $1 < \alpha < 2$, while an additional drift arising from third-order terms leads to a different implicit bias at $\alpha=1$. To obtain these results, we develop a new framework for analyzing coupled stochastic dynamics with multiple timescales near a manifold. Technically, this framework generalizes the ideas of Katzenberger (1991) and sheds light on the limiting behavior characterization of a broader class of stochastic processes.
