---
title: "Shot-budgeted Gibbs objective function-based training for QAOA as a sampler"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35118"
authors: ["Aur\\'elien Commans, J\\'er\\emie Messud"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 10
guid: "oai:arXiv.org:2611.35118v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

An increasingly studied feature of the QAOA is its ability to serve as a sampler. Given a pragmatic shot budget K, the objective is to use QAOA to return with high probability at least one bitstring that improves upon a reference bitstring "to beat" obtained classically. From this perspective, the goal is not to train the QAOA output probability distribution until full concentration on the optimal bitstring(s), but to shape the distribution so that sufficient probability mass is assigned to bitstrings whose energies lie below the energy of the reference bitstring. The standard (mean energy) QAOA objective function is not the best suited for such a task as it does not place a higher "weight" on the low-energy tail of the distribution. The conditional value at risk (CVaR) and Gibbs objective functions are recognized as better-suited but depend on hyper-parameters, $\alpha$ and $\eta$ respectively, whose values can strongly influence the efficiency of the training. Fixing automatically these hyper-parameters from sound theoretical foundations represents an open question, and connecting these hyper-parameters to the given shot budget $K$ represents another one, both being crucial for QAOA as a sampler. In this article, we propose a method that resolves both problems, which is especially well suited to the Gibbs objective function (we also propose a first application to CVaR but the method is less adapted). It allows one to set $\eta$ automatically and robustly, at each optimizer call, without any prior knowledge of the problem. The method explicitly considers the given shot budget K and allows one to control the accuracy of the objective function estimator (or equivalently the effective sample size).
