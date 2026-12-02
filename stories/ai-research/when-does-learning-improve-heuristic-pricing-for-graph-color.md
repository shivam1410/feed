---
title: "When Does Learning Improve Heuristic Pricing for Graph Coloring? From Static to Dynamic Vertex Scoring"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00430"
authors: ["Nikolai Antonov, P\\v{r}emysl \\v{S}\\r{u}cha, Broos Maenhout, Mikol\\'a\\v{s} Janota"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2612.00430v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

In this paper, we consider branch-and-price (B&P) for graph coloring and focus on heuristic pricing in column generation (CG). A state-of-the-art pricing heuristic, MLPH, uses a machine learning (ML) model to assign vertex scores that guide the randomized construction of independent sets. Our main question is when using ML in this role improves the overall algorithm's performance and when it actually adds no value. We first consider static scoring, in which vertex scores remain fixed during the construction of each independent set. Within a unified CG and B&P framework, we show that a training-free heuristic outperforms MLPH by using the dual values of the restricted master problem directly as vertex scores. Our analysis helps to explain this result: the dual values already distinguish well between vertices inside and outside high-quality pricing solutions, so a learned static scorer must improve on a strong ranking available at negligible computational cost. Rather than treating these findings as evidence against using ML for pricing, we turn to dynamic scoring, in which vertex scores are updated after each selection. We propose three learned pricing heuristics that rank the available vertices using dual values and features of the current residual graph. Trained and evaluated separately on several distinct families of random graphs, all three heuristics outperform both static and non-learned dynamic baselines in root-node CG and reduce the mean final B&P optimality gap.
