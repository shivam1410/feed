---
title: "How Anchoring Shapes Attribution in Additive Tropical-Cyclone Intensity Forecasting"
category: "Climate & Energy"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.06773"
authors: ["Clea Mehnia Laouar, Makoto Yamada"]
date: "Mon, 07 Dec 2026 00:00:00 -0500"
score: 50
guid: "oai:arXiv.org:2612.06773v1"
image: ""
generated: "2026-12-07T19:23:50+05:30"
---

Tropical cyclone intensity forecasts can draw on both a storm's recent pressure history and its surrounding environment. Yet adding environmental context, such as satellite imagery or reanalysis data, does not necessarily improve a forecasting model based on pressure alone. On two Western North Pacific tropical-cyclone datasets, standard early-concatenation and cross-attention fusion architectures degrade the shortest-lead predictions relative to pressure history alone, by up to 47% in MAE with no measurable benefit through 6h. We propose State-Correction Forecasting (StCF), which preserves an explicit pressure-history pathway and lets context act through a gated additive correction. On both datasets, StCF stays close to the pressure-history model at the shortest lead time and outperforms it at longer ones. Beyond accuracy, StCF exposes each forecast as a two-term decomposition that is inspectable but not identified: any function of recent pressure history representable by the correction pathway can be transferred between the two terms without changing the forecast. Anchoring favors decompositions that keep the history pathway close to a pressure-history-only reference, and varying the anchor strength changes the raw decomposition threefold while forecast skill changes by about 0.1hPa. At the reference anchor strength, 25-33% of the correction energy is predictable from pressure history alone over 12-24h. We therefore adopt an L2-orthogonal canonical decomposition and estimate it post-hoc by subtracting the part of the fitted correction that can be predicted from recent pressure history. This purification leaves every forecast unchanged. No tested linear or nonlinear probe recovers appreciable residual dependence on recent pressure history from the purified correction, and the strongest corrections retain their auditability pattern while overall attribution statistics decrease modestly.
