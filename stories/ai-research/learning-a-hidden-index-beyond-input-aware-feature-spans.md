---
title: "Learning a Hidden Index Beyond Input-Aware Feature Spans"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25634"
authors: ["Rui Wang"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2612.25634v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Unlabeled covariate geometry can provide an informative initialization while leaving part of the supervised target unidentified. We study single-index models with rank-one spiked Gaussian covariates and a hidden target component orthogonal to the spike. For normalized degree-$k$ Hermite targets and general $L^2$ links $g = \sum_{m \geq 0} c_m h_m$, we compute the exact finite-dimensional target-covariance spectrum, including radial and lower-harmonic modes. It gives sharp population approximation bounds for label-independent function spans of rank $M$, including kernel ridge regression and pooled multi-kernel selectors with exact input-distribution knowledge. We analyze a PCA-initialized supervised moment learner with empirical or structured rank-one covariance correction and block-medoid or plain-mean aggregation. The finite-sample guarantees include polylogarithmic confidence dependence for the plain mean under Gaussian noise and a $\kappa$-independent structured-covariance bound. Exact proportional risk formulas cover $n_u < d$, and a minimax $\Theta(d/\epsilon)$ label bound gives a non-asymptotic $O(d)$-versus-$\Omega(d^k)$ separation. Higher Hermite modes contribute zero to the moment for unknown general links. Stein's lemma relates the moment to one preconditioned ReLU gradient step. Synthetic GPU experiments test the risk formulas and feature learners through $d = 512$.
