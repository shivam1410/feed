---
title: "Conditional Projective Scenario Systems for Long-Horizon Joint Forecasting"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00100"
authors: ["Anurup Naskar, Pritthijit Nath, Paramita Koley, Niloy Ganguly"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2612.00100v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

Modern time-series foundation models (TSFMs) can estimate value distributions at individual future time steps, but these marginals do not specify which values are likely to occur together. This matters for quantities such as the future maximum, maximum one-step change, or time spent above a threshold, which depend on the complete forecast trajectory. In this study, we introduce the Conditional Projective Scenario System (CPSS), which transforms marginal forecasts from a frozen TSFM (TimesFM-2.5) into 64 weighted complete trajectories. CPSS first represents broad future alternatives and then introduces finer variations while preserving exact shared prefixes within each terminal forecast. When the forecast is truncated, identical prefixes merge and their probabilities are summed. Across eight datasets, CPSS achieves increasing gains over a closely matched 64-trajectory baseline as the forecast horizon grows. On a separate 12-domain, 128-step benchmark, CPSS reduces complete-trajectory error by 6.80% and error on path-dependent quantities by 16.80%. Additional matched experiments isolate a positive contribution from nested sharing, while exact prefix aggregation reduces scoring memory. Together, these results support CPSS as a compact representation for long-horizon joint and path-dependent forecasting.
