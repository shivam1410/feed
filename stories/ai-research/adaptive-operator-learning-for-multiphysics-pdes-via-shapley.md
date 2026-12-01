---
title: "Adaptive Operator Learning for Multiphysics PDEs via Shapley-Guided Field Bias Mitigation"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38401"
authors: ["Chunhe Liu, Jihang Wu, Shujia Ding, Fengye Chen, Zhenzhong Wang, Min Jiang"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2611.38401v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Multiphysics simulation is indispensable for modeling complex systems governed by coupled Partial Differential Equations (PDEs). However, traditional numerical methods face prohibitive computational costs. To accelerate this process, Neural Operators (NOs) have emerged. While promising, when applying existing NOs to coupled PDEs, they frequently lead to a persistent challenge: We identify it as field dominance bias. We find that this bias occurs because the field with higher energy dominates the optimization landscape. This results in the underlearning and poor prediction accuracy of the low-energy fields. To mitigate this issue, we propose the Adaptive Gradient Scaling Neural Operator (AGNO). AGNO achieves balanced field modeling by disentangling the backpropagated gradients from each coupled field. We pioneer the use of the Shapley Value to quantify each field's contribution to the total loss, thereby diagnosing which fields are dominant or under-learned. This quantification directs an adaptive gradient scaling mechanism: gradients are amplified for under-learned fields and reduced for dominant ones. This approach effectively alleviates field dominance bias, leading to an up 18 improvement in overall prediction accuracy and demonstrating superior generalization in both low-data and noisy environments compared to existing baselines.
