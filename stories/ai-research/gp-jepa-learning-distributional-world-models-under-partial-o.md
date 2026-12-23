---
title: "GP-JEPA: Learning Distributional World Models under Partial Observability with Gaussian Processes"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.36031"
authors: ["Iain Rice, Finn Dudley"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 45
guid: "oai:arXiv.org:2612.36031v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

Partial observability creates two distinct challenges for a world model: preserving information about the system and predicting a distribution over its future given uncertain measurements. We introduce GP-JEPA, an action-free joint-embedding predictive architecture that propagates uncertainty from causal Gaussian process (GP) observation filtering through a shared deep GP encoder to probabilistic latent dynamics. The predictive objective matches the encoded future distribution by Kullback-Leibler (KL) divergence; an auxiliary observation likelihood anchors the representation without prescribing a population embedding density. On development validation partitions of RAPID paediatric ward monitoring and VitalDB surgical monitoring, the jointly trained GP model reduces latent prediction error relative to its own persistence reference by 9.3% and 7.0%, respectively, and reduces observed heart-rate MSE by 9.9% and 24.2% relative to the neural-stack control, with mixed results on other channels. A 160-fit frozen-representation benchmark and an 18-fit deep GP extension separate transition capacity from encoder adaptation. A matched objective ablation reduces expected negative log likelihood from .6813 to .4175 whilst increasing mean prediction error, and high-path inference diagnostics show comparable distributional scores for larger deep GPs and probabilistic neural predictors. The results establish complementary rather than interchangeable criteria for evaluating probabilistic representations: information retention, dynamical skill, distributional fit and realised surprise. We report held-out development validation, not independent clinical or confirmatory performance.
