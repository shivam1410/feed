---
title: "Reinforcement Learning by Change of Measure: A BSDE Perspective for Generative Policies"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.06512"
authors: ["Zihao Wang"]
date: "Mon, 07 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.06512v1"
image: ""
generated: "2026-12-07T19:23:50+05:30"
---

Online reinforcement learning with generative policies requires translating scalar critic values into changes in the multi-step stochastic dynamics that generate actions. Existing online generative-policy methods typically focus on actor-side objectives based on value reweighting, importance sampling, or critic action gradients. We seek a unified formulation that also identifies the soft continuation value used in the Bellman update. We introduce a BSDE-based actor--critic formulation for online RL with generative policies. An offline generative policy defines a fixed reference process, and critic-induced improvement is recast as a controlled change of its path law toward the desired Gibbs endpoint distribution. Under the reference law, the Gibbs endpoint tilt defines a positive martingale whose logarithm satisfies a quadratic backward stochastic differential equation (QBSDE). This QBSDE couples the soft Bellman continuation with the actor's Doob--Girsanov drift correction. This equivalence converts Boltzmann policy improvement into a QBSDE estimation problem under the reference process. Building on this principle, we develop Value-Only BSDE-Controlled Diffusion Policies (VBCDP), which learns the value and policy drift directly from scalar critic evaluations without requiring critic action gradients. Controlled experiments recover analytic Gibbs--Doob solutions, while results on six DeepMind Control Suite tasks show consistent improvement over matched frozen references, with mean gains of $13.5\%$-$63.2\%$, and competitive performance against modern generative-policy baselines.
