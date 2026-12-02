---
title: "Espalier: Sparse Causal Interfaces from Joint First-Order Geometry"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00450"
authors: ["August Willoughby"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.00450v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

Circuit discovery is conventionally evaluated by whether an ablated subgraph reproduces a behaviour on its own. Yet the machinery used to find circuits, including activation patching and its gradient-based approximations, measures something else: whether a retained set transmits a specified counterfactual change. We formalise transmission as a finite direct-mediation defect. Espalier scores sparse interfaces with the first-order limit of this defect, using the joint geometry of promptwise contribution vectors. On GPT-2 Small IOI and Acronym Prediction, Espalier has lower held-out direct-mediation point estimates than EAP, EAP-IG and AtP* in all 14 matched task-budget cells and than AtP in 13/14, with one identical-selection tie. The primary assay measures the target underlying Espalier's selection objective. Results on aggregate model distance are more mixed. Holding the contribution matrix and search fixed, retaining cross-candidate terms lowers held-out defect at 8/8 IOI and 8/9 Acronym budgets. The surrogate ranks finite defect across broad fixed-cardinality swap clouds ($\rho \geq 0.988$ with anchors excluded). Among eight single-swap interfaces per task, 27 of 28 pair orderings agree, but even these interfaces span 3.5-4.0 times in calibration defect, leaving resolution of near ties open. Under IOI standalone mean ablation, Espalier ranks fifth of five selectors. Which criterion a discovery method should optimise, and which reference distribution operationalises it, is an empirical commitment rather than a definitional one.
