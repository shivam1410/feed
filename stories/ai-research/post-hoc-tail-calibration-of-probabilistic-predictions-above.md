---
title: "Post-Hoc Tail Calibration of Probabilistic Predictions Above an Operational Threshold"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38213"
authors: ["Novin Shahroudi, Meelis Kull"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2611.38213v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Many operational decisions depend on whether an outcome exceeds a capacity, safety, or risk threshold, making reliable characterization of the tails of predictive distributions consequential. Common notions of reliability such as marginal quantile calibration and calibration of the probability integral transform (PIT) average over cases, allowing threshold-specific errors to cancel across heterogeneous predictions. We propose a model-agnostic post-hoc calibration method for models that produce univariate predictive distributions when a threshold of interest is known in advance. Using held-out calibration data, it separately recalibrates threshold exceedance probabilities and excess-PIT values, which represent the percentiles of observed exceedances within their predicted upper tails, before recombining the corrections into a complete predictive distribution. We show that the construction defines a valid distribution and, under population recalibration maps and stated regularity conditions, attains occurrence and excess-PIT calibration at the chosen threshold while preserving the normalized distribution below it. Controlled synthetic experiments examine targeted corrections and finite-sample estimation effects. Across eight UCI datasets, PostTail improves aggregate fixed-threshold calibration relative to unmodified predictions and global PIT recalibration, with trade-offs in proper scores and global calibration.
