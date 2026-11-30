---
title: "Counterfactual Debugging the World Model Transfer Gap"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35226"
authors: ["Mingxuan Li, Kai-Zhan Lee, Michael Dennis, Elias Bareinboim"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2611.35226v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

Policies achieving strong performance in simulators or learned world models can fail when deployed into the real environment. While there must be environmental differences that account for these failures, not all differences are equally responsible. A benign error of irrelevant visual details may co-exist with a failure to predict a single critical transition causing an inevitable catastrophic failure. In this paper, we introduce counterfactual debugging as an approach for world model transfer gap attribution to identify the time steps whose transition or reward errors are causally responsible for a performance degradation exhibited in a real trajectory, rather than only visually or statistically different. We develop a scalable algorithm for computing these attributions that exploits the sparsity of causal errors by recursively divide-and-conquer, significantly reducing computational costs, achieving an exponential speedup while maintaining a high attribution quality. Experiments across distinct environments with various common world model failures (observation corruption, reward misprediction, and physics violations) demonstrate that counterfactual debugging correctly identifies the errors that cause the transfer gap, providing principled, actionable insights for continual learning in world models. Project Page: mingxuan.me/debugwm.html
