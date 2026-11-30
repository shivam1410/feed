---
title: "Error Bounds and Periodic-Point Approximation in Autonomous Echo State Networks"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35155"
authors: ["Taheer Jooma Abbajee, Keegan Doig Anderson, Muaaz Bhamjee, Maria Vivien Visaya"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 10
guid: "oai:arXiv.org:2611.35155v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

A reservoir computer trained only to predict one step of a dynamical system can be run autonomously by feeding its own prediction back as input. Its multistep predictions then approximate iterates of the map, although the reservoir is never trained on them. We establish explicit bounds on what these predictions inherit from the iterated map. If the reservoir has just received a periodic point of the map, its autonomous prediction one period later returns within a computable distance of that point. A global bound on the multistep prediction error depends on the Lipschitz constant of the map, a sharper local bound depends on the Jacobians along the orbit, and a residual bound shows that a periodic point of the autonomous reservoir is an approximate periodic point of the map. A Lyapunov-rate heuristic defines a practical prediction horizon. We validate the framework on the logistic map, the H\'enon map, and a time-discretized Lorenz system, with 50 reservoirs per system. No proven bound is violated in 3.5 million admissible checks, whereas a negative control with reduced constants fails in 91% of its checks. The local bound remains informative for 1.8 to 3.3 times as many steps as the median global bound. For the two maps, the periodic orbits of the autonomous reservoir match every true periodic point of period at most four, with none spurious. For the Lorenz system, reservoir orbits of period 16 lie within $8 \times 10^{-4}$ of the shortest periodic orbit of the discretized flow.
