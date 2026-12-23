---
title: "Building Activity Representations with Pascal-Coded Signatures"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.35675"
authors: ["Erlend Aune, Fabian N. Harang"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.35675v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

Activity recordings combine static postures that persist across a window, transient movements distinguished by the ordering and spacing of displacements, and periodic motions concentrated in characteristic frequency bands. When such sequences are represented by path signatures for a linear readout, we ask what each discrete increment should represent and how to expose spacing across time steps or frequency bins without increasing truncation depth. We study a polynomial lift that weights copies of each increment by polynomials in its index before path accumulation, using a normalized Pascal basis. At depth two, the signed area between constant and linearly weighted copies sums products of increments over ordered pairs, weighted by their index separation, exposing movement spacing in time and recovering one quarter of the Gini mean difference on normalized power spectra. We develop the lift's basis and shift algebra, connecting binomial shift equivariance and twisted Chen concatenation to canonical QR orthogonalization and position-only Volterra signatures. We relate the lift to higher-depth ordinary signatures through a depth-three collision under simultaneous clock interpolation and an exact scalar staircase projection through depth $2P-1$ for $P$ polynomial copies. We also show why algebraic span alone does not determine regularized linear predictions. In exploratory experiments on the official subject-disjoint UCI HAR split, a 368-feature linear ridge model combining coded temporal and spectral logsignatures with scale and geometric summaries achieves 98.03% accuracy, essentially matching a 708-feature depth-four staircase control (98.00%). Additional studies on NATOPS gestures, eight-subject DSADS transfer, and single-thread CPU runtime examine how channel interactions, feature width, and regularization govern empirical behavior.
