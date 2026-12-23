---
title: "Online Conformal Risk Control with Regret Guarantees via Constrained Online Optimization"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.35662"
authors: ["Christopher Yeh, Natalia Zhang, Yisong Yue, Adam Wierman"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2612.35662v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

We study online decision-making under conformal risk constraints, where decisions must remain safe despite potentially adversarial distribution shift. Existing online conformal prediction and online conformal risk control methods provide long-run guarantees on miscoverage or a safety loss, but generally do not account for the quality of the decisions used to achieve them. We introduce an explicit objective for decision quality and characterize performance by regret on this objective, which we call decision regret. Our key perspective is to optimize decision quality while treating risk control as a constraint, connecting online conformal risk control to constrained online optimization and yielding simultaneous sublinear decision regret and long-run safety guarantees for convex decision and safety losses. We further develop algorithms for monotone, potentially discontinuous safety losses, including indicator-type losses common in conformal prediction, and show that the resulting decision-regret and safety guarantees extend to optimized certainty equivalent risk measures such as conditional value-at-risk (CVaR). Experiments across several online decision-making tasks show that explicitly optimizing decision quality can substantially reduce cost while maintaining long-run risk control.
