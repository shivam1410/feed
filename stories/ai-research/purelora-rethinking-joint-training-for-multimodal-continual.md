---
title: "PureLoRA+: Rethinking Joint Training for Multimodal Continual Instruction Tuning"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00077"
authors: ["Huiyu Yi, Bogang Zhang, Yongqi Xu, Zhiming Xu, Dunwei Tu, Baile Xu, Furao Shen"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.00077v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

Full-data joint training is commonly regarded as a performance upper bound for multimodal continual instruction tuning (MCIT). We revisit this view by comparing a shared adapter, jointly trained experts, and independently trained experts under the same LoRA parameter budget. Surprisingly, the simple PureLoRA baseline can outperform joint training by learning task-specific adaptations separately and combining experts through soft routing only at inference. Through update interventions and training trajectories, we reveal two costs of joint optimization: cross-task update interference and asynchronous learning progress. Fixed-pool routing comparisons further show that expert matching and weight allocation jointly affect generation quality. These findings motivate PureLoRA+, which improves how independently learned experts are retained and composed. Expert Checkpoint Selection retains a suitable state for each task based on validation generation quality. Whitened Prototype Matching estimates within-task covariance to improve prototype matching. Routing Scale Calibration solves a one-dimensional convex problem to calibrate the concentration of expert weights. The two routing components share a compact frozen-feature buffer; calibration requires neither raw-image replay nor generative-model forward passes. On the 34-task FLEX benchmark, PureLoRA+ achieves a MacroScore of 59.80, exceeding one- and three-epoch PureLoRA by 5.21 and 1.90 points, respectively. UCIT and TriGap show limited routing gains under near-saturated expert matching. The routing components also improve SAME and DISCO with little additional computation or storage.
