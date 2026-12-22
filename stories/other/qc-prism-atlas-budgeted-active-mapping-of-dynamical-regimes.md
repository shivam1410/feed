---
title: "QC PRISM Atlas: Budgeted Active Mapping of Dynamical Regimes and Transition Boundaries"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.29736"
authors: ["Harsh Milind Tirhekar, Chandrajit Bajaj"]
date: "Mon, 21 Dec 2026 00:00:00 -0500"
score: ""
guid: "oai:arXiv.org:2612.29736v1"
image: ""
generated: "2026-12-22T15:39:23+05:30"
---

Charting the phase map of a nonlinear dynamical system means finding its long-time behaviors across control parameters and locating the sharp boundaries between them. Unlike our companion paper (QC PRISM Search), which stops after one verified hit, mapping the full domain must certify broad interiors, narrow thin transitions, and bound unresolved regions. Doing so under a tight compute budget is difficult when each black-box trajectory is seen only through partial or noisy sensors. Short runs misclassify slow transients near bifurcations, longer confirmations are expensive, and splitting an adaptive grid separates opposite-regime points into different boxes. Here we introduce QC PRISM Atlas and the classical Budgeted Evidence Atlas algorithm. We prove that finding regime families, predicting interiors, and localizing boundaries are independent goals, so no single score can judge a map reliably. Each step prices three actions per measured second: screening a new point, checking an uncertain one over longer horizons, or bisecting a boundary bracket. An adaptive box tree maps interiors while a separate witness ledger keeps confirmed opposite-regime pairs together across every split. Once sampling stops, uniform holdout draws bound unresolved volume and prediction error on the frozen atlas. Across eight nonlinear oscillators and a ten-policy comparison, interior-filling and boundary-tracking methods trade places across objectives. Only our witness ledger keeps boundary brackets intact across splits. Continued bisection then narrows transition bands, so separate smooth branches avoid artificial spikes near sharp jumps.
