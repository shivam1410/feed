---
title: "Bilevel Optimization of Acyclicity Penalties for DAG Learning"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00293"
authors: ["Ali Azizpour, Gonzalo Mateos, Santiago Segarra"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2612.00293v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

Continuous directed acyclic graph (DAG) structure learning replaces the combinatorial acyclicity constraint by a smooth, nonconvex penalty. The penalty's function family and hyperparameters weight closed walks of varying lengths differently, and thereby induce a broad swath of optimization geometries and failure modes. However, these are typically prescribed a priori rather than learned from data. To fully unlock this untapped potential, here we put forth a bilevel framework that treats the coefficients of an exact trace-polynomial acyclicity penalty as dataset-specific hyperparameters. An inner problem estimates a weighted adjacency matrix by penalized least squares for fixed coefficients, while an outer criterion tunes those coefficients using held-out fit, a complexity penalty, and a resampling-stability term. The latter measures disagreement between DAGs recovered from two independent subsamples, and we show it is an unbiased estimate of the subsampling dispersion. Because exact acyclicity holds for every positive coefficient vector, adaptivity never alters the feasible set; only the optimization landscape changes. Reproducible experiments on synthetic linear structural equation models show that the learned geometry recovers the best fixed coefficient profile across the tested benchmarks.
