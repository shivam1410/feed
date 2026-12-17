---
title: "Neural Posterior Inference by Bayesian-Informed Losses"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25367"
authors: ["Adrian Schlosser, Maximilian Lewald, Adrian P. Schirra, Anton N\\\"obauer, Marie E. Diesenberger, Lion Niedermeier, Torsten Ensslin, Sebastian Dorn"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.25367v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Bayesian inverse problems provide principled image reconstruction together with posterior uncertainty estimates, but accurate inference often requires computationally expensive iterative solvers. We introduce a deterministic deeplearning framework that uses Bayesian-Informed losses during training and does not require precomputed reconstruction targets (ground truth). In the linear-Gaussian setting, our models learn both the Wiener posterior mean and posterior covariance vector actions. We further extend this principle beyond linear-Gaussian inference to MAP estimation for generic nonlinear inverse problems. Experiments on masking, convolutional responses, and lognormal signals show close agreement with conventional state-of-the-art reference solutions, achieving reconstruction peak signal-to-noise ratios (PSNRs) of approximately 60 dB, strong Fourier-domain agreement, and over 95% agreement for covariance-vector products. At 1024 x 1024 resolution, the learned inference operators provide speedups of up to 1000 compared with iterative reference inference. These results demonstrate that objective-driven neural networks can provide fast approximations of both Bayesian reconstruction and uncertainty while retaining the structure of the underlying inference problem.
