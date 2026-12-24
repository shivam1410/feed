---
title: "A two-stage MCTS framework for multi-vibrator routing and activation-time scheduling under TD rule constraints"
category: "Robotics & Engineering"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38432"
authors: ["Li Long, Chunxia Zhang, Shangyi Gao, Jiangshe Zhang, Yan Wang, Long Wu"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2612.38432v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Efficient vibrator routing and activation-time scheduling are central to improving the productivity of vibroseis acquisition. In this problem, the required temporal separation between activations depends on the spatial distance between source points, leading to tightly coupled routing and scheduling decisions. The resulting problem can be viewed as a variant of the multi-depot open vehicle routing problem with additional disjunctive constraints on activation start times. This paper investigates the multi-vibrator routing and activation-time scheduling problem in vibroseis acquisition and formulates a mixed-integer linear programming model to minimize the makespan. To address the computational complexity arising in large-scale scenarios, we develop a two-stage optimization framework. In the first stage, a constrained deterministic annealing (CDA) algorithm is used to decompose the original problem into depot-oriented and workloadbalanced clusters. In the second stage, Monte Carlo tree search (MCTS) is employed to construct localized vibrator routes. To evaluate candidate routes, a TD-aware activation-time scheduling subproblem is solved, and the resulting makespan is incorporated into the MCTS reward function to guide route exploration. Experimental results on field vibroseis acquisition datasets show that the proposed framework significantly reduces both route length and completion time compared with expert-designed routes, demonstrating its effectiveness for large-scale vibroseis acquisition operations.
