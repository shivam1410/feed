---
title: "Optimal Regret-Inference Tradeoffs in Bandits: A Geometric Characterization"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.06557"
authors: ["Wanteng Ma, T. Tony Cai, Yuting Wei"]
date: "Mon, 07 Dec 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2612.06557v1"
image: ""
generated: "2026-12-07T19:23:50+05:30"
---

In online decision-making problems, regret minimization and uncertainty quantificationvplace competing demands on the same policy: low regret favors near-optimal actions, whereas short confidence intervals require information along inferential directions that may incur large regret. While this tension has been observed in several settings, a general characterization has remained elusive. This paper provides the first unified characterization of this tradeoff under the general stochastic bandit framework. We establish a geometric lower bound on the product of the square root of expected regret and the expected length of confidence intervals with specified coverage. For linear functionals of the reward function, this bound is determined by a regret-priced separation coefficient, which measures how much the target can vary under local perturbations that are difficult to distinguish given the policy's regret budget. We instantiate this lower bound for two-armed and K-armed bandits, fixed-action evaluation, and linear bandits, and its extension to H\"older-smooth nonparametric bandits yields a smoothness-dependent power of regret in the corresponding product bound. In each setting, we construct procedures that attain these lower bounds over explicit ranges of target interval lengths, up to constants and confidence-level factors. Together, these results show how the geometry of the action space, the reward class, and the inferential target jointly determine the regret required for valid uncertainty quantification.
