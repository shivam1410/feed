---
title: "GSETS: Gaussian Smoothed Efficient Transition Sampling for Data-Driven Digital Twin Models"
category: "Robotics & Engineering"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35186"
authors: ["Ahmad Al-Khateeb, Naheel Kamal, Eman Hammad, Sertac Bayhan, Haitham Abu-Rub"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2611.35186v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

Data-driven models and digital twins are fundamentally limited by the quality of their training data, and acquisition cost often constrains how much can be collected. Conventional one-shot methods such as uniform grid and random sampling determine where samples are placed in the operating space, but not the order in which they are visited, leaving the step transitions that dictate transient behavior unoptimized. Adaptive sampling partially addresses this, but only through a closed loop that retrains the surrogate at every step, which is impractical when data acquisition and training are structurally decoupled. This paper introduces Gaussian-Smoothed Efficient Transition Sampling (GSETS), a one-shot trajectory generation framework that maximizes transition diversity and information density per sample. Base GSETS performs a memory-augmented random walk over a discretized state space, tracking prior exploration in a global visitation heatmap updated by Gaussian penalties and selecting successive targets via a temperature-controlled Softmax. Hierarchical GSETS extends this from node-level to edge-level penalization using a 4D transition tensor and a dual-kernel update, steering neighboring states away from paths parallel to recently explored vectors. The framework is evaluated by training a DNN surrogate with multi-scale time-window features on parallel-connected, dual power-sharing T-type rectifiers. Hierarchical GSETS reduces DC-link voltage tracking RMSE by 21% relative to random sampling under an identical budget, and 350 GSETS samples outperform grid and random baselines allocated nearly three times the data (N = 1000).
