---
title: "PIANO: Path-Integral Adaptive Neural ODEs on Graphs"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.29808"
authors: ["Wei Duan, Junyu Xuan, En Yu, Xiaoyu Yang, Jie Lu"]
date: "Mon, 21 Dec 2026 00:00:00 -0500"
score: ""
guid: "oai:arXiv.org:2612.29808v1"
image: ""
generated: "2026-12-22T15:39:23+05:30"
---

Many natural and engineered spatiotemporal processes evolve continuously over networks, with spatial interaction ranges that vary with the system state. Existing graph neural ODEs typically use a predetermined hop structure within each vector-field evaluation, limiting explicit adaptation of propagation mass across spatial orders to the evolving state. We introduce PIANO (Path-Integral Adaptive Neural ODE), whose instantaneous spatial operator is a state-adaptive path-integral propagator: an expected finite-step graph-walk propagator under a state-conditioned distribution over walk lengths. A lightweight topology-aware gate further enables node-wise modulation when structural roles are informative. The adaptive operator is implemented with sparse graph operations whose cost scales linearly with maximum propagation order, edge count, and feature dimension. We show that each realised spatial operator is non-expansive, establish well-posedness of the nonlinear flow, and, for a frozen linear surrogate, characterise how the maximum propagation order and integration horizon jointly determine a sufficient finite-hop approximation radius. Controlled experiments validate functional use and regime-dependent gating; matched Ocean controls show an additional benefit from evolving-state feedback. On ocean and severe-weather forecasting, PIANO achieves strong performance with a compact model and further extends effectively to large-scale sparse graph learning. Additional evaluations show competitive performance on PubMed and EngRAD, and on Peptides-func under established LRGB training rules.
