---
title: "Safety-Aware Multi-Objective GIT-BO for High-Dimensional Treatment-Protocol Optimization"
category: "Health & Medicine"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38472"
authors: ["Aidos Taiyr, Ramazan Nabidolla, Hari Mohan Rai"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2612.38472v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Insulin-pump settings for type 1 diabetes are tuned by slow trial and error, and a wrong setting can cause hypoglycaemia. We treat the tuning of 32 pump settings as a constrained two-objective black-box problem: maximise time in range, minimise glycaemic variability, and keep time below range at or under 4%. Our method, SAMO-GIT-BO, extends GIT-BO, a high-dimensional Bayesian optimiser built on the tabular foundation model TabPFN v2, with Chebyshev scalarisation, a subspace from both objectives, and a TabPFN safety classifier that weights and filters candidates. In the simglucose simulator (three virtual adults, five seeds each), SAMO-GIT-BO makes $4.5 \pm 1.4$ unsafe evaluations per 100-step run against $16.0 \pm 5.1$ for unconstrained GIT-BO, a 3.6-fold reduction ($p_{\mathrm{Holm}} < 0.001$) at the same hypervolume. The GP baselines qNEHVI and qParEGO remain stronger at this dimension. As a classifier, the TabPFN safety model reaches ROC-AUC $0.941 \pm 0.036$ on unseen patients and is the best of five models with 20-100 training points, but at a 0.5 threshold it still misses 42% of unsafe protocols (mean over the three held-out patients). All results come from simulation.
