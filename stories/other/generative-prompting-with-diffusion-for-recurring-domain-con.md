---
title: "Generative Prompting with Diffusion for Recurring-Domain Continual Adaptation"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.29596"
authors: ["Ziqiang Wang, Li Gu, Zhixiang Chi, Zhi Liu, Konstantinos N Plataniotis, Yang Wang"]
date: "Mon, 21 Dec 2026 00:00:00 -0500"
score: ""
guid: "oai:arXiv.org:2612.29596v1"
image: ""
generated: "2026-12-22T15:39:23+05:30"
---

Continual Test-time Adaptation (TTA) addresses sequential out-of-distribution scenarios with unlabeled data but overlooks long-term and recurring in-distribution aspects of the real world. Therefore, we introduce Lifelong Continual Adaptation, which enables models to efficiently retrieve domain-specific knowledge when encountering in-distribution data streams with sequential and recurring domains. We found that optimization-based Continual TTA methods underperform on the proposed problem due to two major pitfalls: 1) these methods exhibit instability when adapting to long-term recurring domains due to error accumulation from unsupervised parameter updates; 2) updating the model's parameters is expensive and impractical for resource-constrained devices. To address these challenges, we propose a diffusion-based prompt generation method (DiffPrompt). Specifically, instead of continually optimizing the foundation model, we generate domain-specific prompts to adapt its frozen knowledge towards that domain. We use a conditional diffusion model to learn a prompt-space distribution for various domains. During testing, the diffusion model generates prompts for the current domain conditioned on the incoming batch of data, facilitating the continual adaptation of the foundation model. Our experiments demonstrate that DiffPrompt enables stable and efficient deployment in practical scenarios involving sequential and recurring domains.
