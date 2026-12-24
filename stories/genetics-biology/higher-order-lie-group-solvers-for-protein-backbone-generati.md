---
title: "Higher-order Lie group solvers for protein backbone generative models"
category: "Genetics & Biology"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.37989"
authors: ["Barbora Barancikova, Cristopher Salvi"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 60
guid: "oai:arXiv.org:2612.37989v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Samples from flow matching models of protein backbones are obtained by evaluating a large network repeatedly along the solution of an ODE on a Lie group. In Euclidean diffusion and flow matching models, higher-order solvers are widely used to reduce the number of network evaluations. Motivated by this, we study higher-order Lie group solvers for pretrained backbone models, namely Runge-Kutta-Munthe-Kaas methods, two new exponential versions of them, and Lie group Adams-Bashforth methods. We measure the per-sample convergence of these solvers on five pretrained models. A higher-order solver is however only useful in practice if it also reaches the distribution of converged samples with fewer function evaluations, which we measure with FrameSig-MMD. We study each solver on the ODE as trained and under inference annealing of the rotations, the inference-time modification which these models currently need to reach a competitive designability, at the cost of skewing the sampled distribution towards fewer and more regular backbone shapes. On the ODE as trained, the best of the Adams-Bashforth and exponential methods match converged samples in distribution with typically several times fewer evaluations than first-order Lie-Euler steps on the same ODE. Under inference annealing, the ODE is harder to integrate accurately for every method, and the advantage is smaller on most models. Multistep and exponential Lie group solvers therefore bring a sampling speed-up similar to the one observed for Euclidean diffusion models, though it is likely to be most beneficial upon the natural reduction or elimination of inference-time modifications as backbone models improve.
