---
title: "Noise Warm-up and Confidence Calibration in Residual Networks"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25978"
authors: ["Yuzhong Cheng"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 42
guid: "oai:arXiv.org:2612.25978v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Noise warm-up can improve calibration after supervised training, yet directly rescaling the initial output head can yield a larger gain. We study finite residual networks trained by population gradient flow, first on noise with uniform class targets and then on the task. Under local smoothness, we expand the expected calibration error in the scale of a bounded, centered, row-exchangeable random head with isotropic second moment. At second order, head contraction and representation displacement contribute separately. In a tanh network initialized with zero branch output matrices and scaled identity inner maps, Gaussian, uniform and Rademacher product laws with matching means and covariances induce the same leading contraction. Assume compact task support, uniform score and posterior margins and a positive feature signal. For a small activation scale, short supervised time and sufficiently small head, all three warm-ups reduce expected error relative to training without warm-up. They increase mean confidence in an underconfident regime while preserving predicted classes almost surely for each head in the support. Relative to direct rescaling by the common contraction factor, representation displacement raises expected error, least for Gaussian noise and most for Rademacher noise. Arbitrarily small smooth perturbations at fixed mean and covariance can further improve on Gaussian warm-up.
