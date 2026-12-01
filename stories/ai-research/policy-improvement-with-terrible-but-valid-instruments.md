---
title: "Policy Improvement with Terrible but Valid Instruments"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38506"
authors: ["Shiangyi Lin, Vasilis Syrgkanis"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2611.38506v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

We study first-order local policy improvement with an endogenous continuous treatment and access to an instrument, when the instrumental-variable moment restrictions only partially identify the structural response. Both treatment and instrument are allowed to be multidimensional. We show that among all responses consistent with the moments, the gradient of the one with minimum gradient $L^2$ norm (gradient energy) always yields a (weak) policy-improving direction, whereas the gradient of the typically used minimum function $L^2$ norm solution can be harmful. The minimum gradient energy, which we call the identified gradient energy, is the identifiable local improvement that the instrument can support. We provide a finite sample analog of this selection procedure in the form of a moment-constrained, minimum empirical gradient energy estimator. We show that the estimator satisfies a lower bound on policy improvement under weak assumptions (e.g., no source condition or well-specified hypothesis class). Under further conditions, we also show that the improvement lower bound approaches the identified gradient energy as the sample size increases and the approximation and optimization errors vanish. We specialize the theory to (sparse) high-dimensional linear function spaces. Our estimator depends on a hyperparameter that requires an upper bound on the degree of misspecification and on the Rademacher complexity of the instrument test class. We also show how to select an improving direction without the need for any hyperparameter tuning, based on a simple procedure that essentially only requires estimating the covariance of the most outcome-informative instrument with a flexible set of features of the treatment.
