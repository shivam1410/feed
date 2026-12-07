---
title: "Revisiting Doob's Lagrangian for Underdamped Langevin Dynamics"
category: "Chemistry & Materials"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.06495"
authors: ["Trung Nguyen, Chandrajit Bajaj"]
date: "Mon, 07 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.06495v1"
image: ""
generated: "2026-12-07T19:23:50+05:30"
---

The Transition Path Sampling (TPS) problem in computational chemistry asks for the most probable transition paths between two molecular conformations. Du et. al. (2024) show that TPS is equivalent to a variational problem that can be solved approximately and efficiently using a Gaussian parameterization. However, under underdamped Langevin dynamics (ULD), their parameterization violates both the kinematic constraint (velocities equal the derivatives of positions) and the boundary constraints (transition paths start and end at given conformations). These violations, in turn, might affect the quality of the output paths. Building on Du et. al. (2024)'s construction, we develop a parameterization that retains efficiency and respects constraints. Our key innovations are necessary and sufficient conditions for a parameterization to be a feasible candidate solution of the variational problem. For practitioners, our construction eliminates the need to choose two hyperparameters: the covariance floor and the artificial spatial diffusion coefficient. Our construction generalizes to mixture-of-Gaussian approximations. Numerical examples agree with the theory and demonstrate improvements of the new construction.
