---
title: "Beyond Isotropic Radii: Granular-Ball Clustering via Directional Quantile Support"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.06820"
authors: ["Chuyi Dai, Suping Xu, Witold Pedrycz, Ding Liu, Keyu Liu, Hengrong Ju"]
date: "Mon, 07 Dec 2026 00:00:00 -0500"
score: 10
guid: "oai:arXiv.org:2612.06820v1"
image: ""
generated: "2026-12-07T19:23:50+05:30"
---

Granular-ball clustering summarizes local samples into granular balls and forms clusters at this coarse granularity rather than over individual points. However, most methods measure inter-ball proximity through each ball's center and an isotropic radius set by the farthest member. This radius can grow with spread in other directions and with one outlying sample, so separate clusters may be falsely merged. To overcome this limitation, this article proposes directional-support granular-ball clustering (DS-GBC), based on a pair-facing quantile relation. DS-GBC projects the members of two balls onto the line joining their centers and measures the gap between facing boundaries placed at an upper quantile of the projections. The originality of this study lies in computing the relation between two balls from the distribution of each ball's members toward the other. Every ball thus has a separate boundary toward each neighbor, and this boundary is less sensitive to outlying samples than the radius. To preserve informative local distributions, DS-GBC builds the cover by energy-distance bisection, merges balls in nearest-neighbor rounds, and refines clusters using member distributions. We prove that the quantile boundary can reverse a cross-cluster link caused by an isolated member. With the balls fixed, it raises clustering accuracy (ACC) by 12.8 percentage points on ten held-out real-world datasets. Across 41 benchmarks, DS-GBC achieves the best mean rank among twelve methods in both ACC and the adjusted Rand index, and leads all granular-ball baselines on the held-out datasets without retuning.
