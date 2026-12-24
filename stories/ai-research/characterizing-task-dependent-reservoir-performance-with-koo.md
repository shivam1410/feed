---
title: "Characterizing task-dependent reservoir performance with Koopman-based descriptors"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38073"
authors: ["Yamato Sakurai, Jun Ohkubo"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.38073v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Reservoir computing requires sufficiently rich dynamics, but increasing dynamical complexity does not necessarily improve performance. Quantifying task-relevant complexity is therefore important for understanding and comparing different reservoirs. We propose two complementary descriptors derived using kernel extended dynamic mode decomposition with a Nystr\"om approximation: angular-frequency entropy $H_{\omega}$, measuring frequency diversity in the approximate spectrum, and retained rank $r_{\mathrm{ret}}$, measuring the effective dimension of the resolved kernel feature space. We investigate their relationships with performance through numerical parameter sweeps of a mixed echo state network and an optoelectronic oscillator reservoir model on Mackey--Glass, Lorenz, R\"ossler, and tenth-order nonlinear autoregressive moving-average (NARMA10) tasks. We find that high-performing reservoirs exhibit characteristic, task-dependent combinations of effective feature dimension and temporal-frequency diversity. Across both reservoir models, good performance is associated with task-specific ranges of these descriptors, rather than with a general trend toward higher rank or greater frequency diversity.
