---
title: "EnergyCast: Forecasting with Random Cut Forests"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00334"
authors: ["Sudipto Guha"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2612.00334v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

A forecast on a fast stream must arrive at the lead a decision needs, come with a reason to trust it, and improve from its own errors. In classical pipelines these needs form a circle: cleaning needs a model, fitting a model needs clean data, and finding a period is no easier than forecasting. We observe that a forecasting stream labels itself. A history is available the moment it ends, and the value it should have predicted arrives h steps later. EnergyCast uses the two in that order and never in reverse. A random cut forest maintained over shingles of the stream localizes retained histories without a model of the dynamics. Masked completion repairs a flagged query and issues an anchor forecast. Laplace weights on matched histories read their observed continuations, and the partition mass of those weights certifies the forecast error at the query from quantities available at issuance. A Corrector then combines the reading with the anchor using only errors whose targets have matured, and an absolute-loss correction bounds the influence of contaminated continuations. A decomposition of forecast risk into new disturbance, unrecovered state and excess assigns each stage its term. For a finite alphabet with order-k dependence every term is exact, and the state term vanishes once the history reaches length k. In streaming replays of taxi demand, seasonal series and the Lorenz systems, autoregressive and seasonal models remain best for the next value, while local Laplace readings are most accurate a day ahead on taxi demand and forest readings improve on the unrepaired kernel forecast under recurring spikes.
