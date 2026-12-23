---
title: "One Model, Many Minds: Strategy-Diversified Reasoning Is a Cross-Model Ensemble in Disguise"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.35785"
authors: ["Ning Liu"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 50
guid: "oai:arXiv.org:2612.35785v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

The dominant recipe for test-time scaling is to sample more: draw many reasoning chains from one model and aggregate them. Yet chains from the same model under the same prompt share the same failure modes, so their errors are correlated and accuracy saturates well before the compute budget does. Cross-model ensembles break this correlation, but at the price of running several large models. We ask whether that diversity is genuinely architectural, or merely structural and reproducible within a single model. By forcing one model through deliberately distinct reasoning strategies (algebraic, geometric, backward, inductive, analogical), we decorrelate its errors partway toward switching models, although the effect depends on the model: on Claude Sonnet 4.6, strategy diversification drops the mean pairwise error correlation from 0.69 (temperature) to 0.60, against 0.43 for a five-model ensemble (0.62, 0.51 and 0.46 with a 30K-token cap), without lowering per-attempt accuracy. The resulting single-model ensemble, One Model, Many Minds (OMMM), is broadly comparable to self-consistency under majority voting, and with the same adjudication step applied to both it improves accuracy by 2.6 points on 290 competition-math problems, pooled over three models. The rate at which the strategies agree is also a free confidence signal for selective prediction. Our results suggest that, for some models, how differently a model reasons matters more for decorrelating its errors than how many times it answers.
