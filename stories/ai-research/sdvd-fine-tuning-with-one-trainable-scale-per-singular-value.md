---
title: "SDVD Fine-Tuning with One Trainable Scale per Singular Value"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00071"
authors: ["Zijiang Yang"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.00071v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

An adapter with a small trainable budget must allocate its parameters to update directions that matter for the task. We introduce Singular Diagonal Value Decomposition (SDVD), which adapts a frozen projection as U diag(ell) Sigma V^T with one trainable scale per singular value. A centered residual preserves the pretrained function at initialization, and task checkpoints contain only the scale vectors. We evaluate SDVD in single-task and shared multi-task settings on Qwen3 and Llama backbones up to 8B parameters. Across these backbones, SDVD trains fewer than 0.015% of the base parameters. On Llama 3.2 1B, SDVD uses 5% of rank-four LoRA's trainable parameters and achieves similar scores on task-specific TabFact and shared multi-task HiTab. On Qwen3-0.6B WikiSQL, SDVD improves exact match over three equal-budget alternatives across three seeds. With more training data, it ties IA3 on exact match with 40% fewer trainable parameters. The results identify tasks on which tuning one scale per singular direction achieves comparable performance with substantially fewer trainable parameters.
