---
title: "Improving and Learning to Guide Heuristics for 2-Edge-Connectivity Augmentation: Efficient, Lightweight, and Generalizable"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.06338"
authors: ["Kristijan Verovi\\'c, Adrian Satja Kurdija, Stjepan Po\\v{z}gaj, Marin \\v{S}ili\\'c"]
date: "Mon, 07 Dec 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2612.06338v1"
image: ""
generated: "2026-12-07T19:23:50+05:30"
---

In recent years, improving combinatorial optimization with machine learning has become an active area of research and experimentation. The 2-Edge-Connectivity Augmentation problem, which asks for a minimum-cost subset of candidate edges to add to a graph so that it becomes 2-edge-connected, is a fundamental NP-hard problem with important applications in network reliability and infrastructure design. In this paper, we first improve upon an existing heuristic by integrating structural reductions directly into the solving process while also significantly reducing the time complexity of the reductions. We then introduce the first machine learning approach for this problem, training a lightweight Graph Neural Network (GNN) on 30-node graphs and using its outputs to guide this improved heuristic toward better edge selections. On the unweighted instances, our improved and GNN-guided heuristic reduces the average optimality gap by 68--100\% on out-of-distribution instances of varying sizes for which optima are known, and shows similarly strong empirical improvements over greedy baselines on graphs with millions of nodes. Tests on weighted instances using the reduction-based heuristic guided by the GNN have shown comparable qualitative improvements. We also derive an unsupervised loss function for use in both learning and per-instance optimization, further improving performance. This combination of learned guidance and an improved algorithm establishes a new state-of-the-art heuristic for the 2-Edge-Connectivity Augmentation problem. These results confirm the utility of machine learning in combinatorial optimization and motivate its continued application to classical algorithms.
