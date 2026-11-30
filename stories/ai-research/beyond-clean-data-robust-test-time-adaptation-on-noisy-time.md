---
title: "Beyond Clean Data: Robust Test-Time Adaptation on Noisy Time-Series Streams"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35072"
authors: ["Kaixin Wang, Jinping Wang, Zhiqiang Gao"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2611.35072v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

Test-time adaptation for time-series classification aims to address domain shifts at inference time using only streaming unlabeled target data. Although many time-series TTA methods have shown promise, some remain unstable under contaminated streaming conditions. However, existing time-series TTA protocols do not explicitly evaluate robustness under such conditions. To illustrate this limitation, we report the performance of existing methods under five contaminated-stream protocols involving near- and far-distribution OOD samples, adversarial samples, noise samples, and perturbation samples during adaptation, with performance measured on benign target samples. To improve robustness under these conditions, we propose a quality-weighted Global Gravitational Potential Loss (GGPot) that does not use class-valued pseudo labels to define sample relations. It models batch samples as interacting particles and optimizes a quality-weighted global potential through attraction and collapse-preventing repulsion. Comparisons with representative TTA approaches on real-world time-series datasets under five contaminated-stream settings show that ACCUP with GGPot improves the average performance over the original ACCUP and achieves the highest average performance among the evaluated methods, demonstrating the effectiveness of GGPot for robust time-series TTA.
