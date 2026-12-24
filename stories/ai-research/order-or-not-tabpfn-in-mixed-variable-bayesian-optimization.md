---
title: "Order or Not: TabPFN in Mixed-Variable Bayesian Optimization for Engineering Design"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.37870"
authors: ["Christophe Hatterer, Rosen Ting-Ying Yu, Faez Ahmed"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2612.37870v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Bayesian optimization (BO) uses surrogate models to reduce the number of expensive evaluations in engineering design. These problems combine continuous geometry with ordered catalog levels or unordered material and component choices, but the benefit of pretrained tabular surrogates in these mixed spaces remains unclear. We compare frozen TabPFN and Gaussian process (GP) surrogates across 13 configurations on 33 analytical benchmarks: 8 ordinal engineering, 4 new categorical engineering and 21 synthetic problems. The categorical engineering constructions add material, cross-section or head-type choices to established design formulations. Each configuration is evaluated with 10 seeds and 200 sequential evaluations after initialization, using plain, trust-region or HEBO search. We assess the recorded benchmark penalty responses through shared empirical targets, paired final responses and problem-level uncertainty. Under plain search, TabPFN reaches the ordinal engineering target in 43 of 80 runs, compared with 25 for GP, and finishes with a lower response in 50 paired runs, versus 6 GP wins and 24 ties. Within HEBO, the corresponding target counts are 62 and 50, although the advantage depends on target construction and problem composition. On categorical engineering, each HEBO configuration improves the final response over its plain counterpart in 38 of 40 runs, while the surrogate preference remains unresolved. These results identify where TabPFN helps on the tested suite and show why surrogate choice must be assessed together with the search configuration. The benchmark constructions and evaluation protocol support further mixed-variable engineering comparisons.
