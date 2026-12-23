---
title: "Learning to Warm-Start the Network Pricing Problem"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.35705"
authors: ["Nazim Abdeerhmane Aouni"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 22
guid: "oai:arXiv.org:2612.35705v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

The Network Pricing Problem (NPP) is a bilevel problem in which a leader sets tolls on some arcs of a network and users respond by taking shortest paths. Exact mixed-integer linear programming (MILP) formulations become slow on large networks, and local search depends strongly on where it starts. Because operators often solve similar NPP instances repeatedly, we propose to learn good starting points from previously solved instances. An ensemble of graph neural networks, trained on solutions produced by heuristics, predicts toll vectors for a new instance. A breakpoint coordinate search then refines these predictions, evaluating each candidate with the exact response of the users. On 200 public benchmark instances, under a 60-second budget that includes inference, the learned starting points reach 93.5% of the best-known revenue, 1.5 percentage points above the best method without learning. This gain grows to 3.2 and 3.6 points on two classes of larger networks unseen during training, one of which has a topology absent from the training data, and all three gains are statistically significant. We also find that cheap heuristic labels train better starting points than time-limited MILP labels, and that high-revenue toll vectors are usually concentrated in a single region, so a point regressor is sufficient.
