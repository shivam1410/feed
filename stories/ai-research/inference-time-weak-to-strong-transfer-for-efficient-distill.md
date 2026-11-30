---
title: "Inference-Time Weak-to-Strong Transfer for Efficient Distillation"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35245"
authors: ["Yuxiao Yang, Shangzhe Li, Tianrun Yu, Kaixiang Zhao, Taylor W. Killian, Weitong Zhang"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2611.35245v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

Weak-to-strong on-policy distillation can improve larger language models using guidance from smaller teachers, but identifying useful guidance often requires repeated student training. We study inference-time weak-to-strong transfer to evaluate candidate guidance through student responses before updating model parameters. Using the closed-form policy of a KL-regularized distillation objective, we apply weak-teacher guidance directly during generation with frozen models. Its performance follows the trends of trained Direct-OPD students across teacher checkpoints, enabling efficient comparison of supervision sources. We then develop inference-time-guided rejection fine-tuning (IT-RFT), which uses verified responses from this policy to train a student that subsequently runs on its own. Across math, code, and instruction following, IT-RFT achieves competitive or higher performance than OPD baselines while requiring up to $7.3\times$ fewer GPU-hours in mixed-domain distillation. The same weak teachers transfer across student scales, and their student-conditioned responses yield stronger fine-tuning results than responses generated directly by more capable models.
