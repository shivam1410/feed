---
title: "Multi-layer displacement: interpolating moving fronts from few snapshots with low-rank neural representations"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38521"
authors: ["Swarup Dhar, Donsub Rim, Xiaoyue Yuan"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2611.38521v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Interpolating a parametrized family of fields $u(\cdot;\mu)$ from a few snapshots is difficult when its features move. When only a few snapshots are available, commonly used classical and neural methods, such as linear reduced bases, Hyper-SIRENs and DeepONets, interpolate such families by cross-fading. We show that low-rank neural representations (LRNRs) instead interpolate by multi-layer displacement, that is, by moving the level sets of their units, in the first layer and, where needed, in deeper layers. A LRNR is a network whose weights and biases are low-rank combinations of fixed bases, with coefficients produced by a hypernetwork of $\mu$. As a diagnostic, we define a fade ratio that compares an interpolant with the cross-fade of its neighboring snapshots. For seven one- and two-dimensional families (translating, splitting, spiraling and oscillatory features, and a control that does not move), we use it to determine the smallest number of snapshots $N^\ast$ from which a LRNR displaces rather than fades. At $N^\ast$ the LRNR is as accurate as or more accurate than the most accurate of eleven neural and classical baselines on every family with moving features, except two oscillatory families whose carriers dilate smoothly (rings and a wave packet), on which registration and sPOD given the exact shifts are more accurate. On the non-oscillatory families the LRNR also has the smallest worst-case error over these families. On a linear wave and a Burgers family, where the fade ratio is not informative, we compare held-out errors only, and the LRNR has the lowest mean held-out error on both. In the trained models the latent path is nearly straight, and on translating families 89-98% of the change with $\mu$ comes from the bias coefficients, most of it from the first layer.
