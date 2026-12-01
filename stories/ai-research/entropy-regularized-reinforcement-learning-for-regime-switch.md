---
title: "Entropy-Regularized Reinforcement Learning for Regime-Switching Stochastic Control: A Study on Distributional Classes"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38448"
authors: ["Congde Hu, Danping Li, Xun Li, Yijie Zeng"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 18
guid: "oai:arXiv.org:2611.38448v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

We study entropy-regularized reinforcement learning for finite-horizon stochastic control with Markov regime switching, emphasizing the benefits of distributional structure priors. The action domain and the action dependence of the exploratory Hamiltonian identify explicit policy families, including Gaussian, Gamma, Beta, Dirichlet, Weibull, Pareto, and log-normal distributions. These analytical relations guide a structure-informed continuous-time $q$-learning method: the policy respects the prescribed action support, shares parameters with a normalized $q$-function, and incorporates known distributional parameters before learning. This construction avoids numerical action-space normalization and reduces the number of parameters requiring estimation. In a consumption-investment application, finiteness of the optimized HJB Hamiltonian implies positive marginal value and strictly negative wealth curvature for any smooth finite-valued solution, yielding independent Gamma consumption and Gaussian investment policies. A logarithmic terminal-utility benchmark permits independent assessment of learning accuracy and discretization error. Across ten paired random seeds, fixing the known consumption-shape parameter reduces the mean number of updates required to reach a specified policy-error threshold by 12.6\%, with comparable final accuracy. A separate mesh study identifies first-order discretization error. These results illustrate how distributional information can simplify policy learning while retaining flexibility in the unknown parameter functions.
