---
title: "Beyond Uniform Fisher Non-Degeneracy: Exploratory Compatible Regression for Policy Optimization"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38297"
authors: ["Ankur Naskar, Naman Saxena, Swetha Ganesh, Washim Uddin Mondal, Vaneet Aggarwal"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.38297v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Global convergence analyses of policy gradient methods often rely on uniform Fisher non-degeneracy and strong function approximation assumptions. We show that a widely used combination of these assumptions, when imposed at every parameter, restricts the objective landscape and forces the objective to be constant when approximation error is zero. We relax these requirements by controlling average underestimation rather than mean-squared approximation error, and requiring the update estimation problem to remain well-conditioned under a separate action-sampling distribution. Based on these conditions, we modify natural policy gradient by sampling actions from a separate behavior policy when estimating updates, while retaining the current policy's state distribution and advantage function. The resulting direction can remain nonzero at suboptimal stationary points where conventional natural policy gradient stalls. For fixed problem parameters, the method reaches $\epsilon$ accuracy up to an additive approximation error using $O(\epsilon^{-2}\log^2(1/\epsilon))$ expected transitions for discounted reward with restarts and $O(\epsilon^{-2}\log^4(1/\epsilon))$ transitions for average reward on one continuing trajectory. We verify the conditions for several policy classes, including continuous-space and neural policies, and demonstrate the benefits of the modified updates in numerical experiments.
