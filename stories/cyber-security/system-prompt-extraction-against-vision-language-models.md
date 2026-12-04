---
title: "System Prompt Extraction against Vision-Language Models"
category: "Cyber Security"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.05070"
authors: ["Khanh Nguyen, Raouf Kerkouche, Mario Fritz, Dimosthenis Karatzas"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2612.05070v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

System prompts are a foundational component of deployed vision-language large models (VLLMs), enabling service providers to shape model behavior, enforce usage policies, and embed proprietary business logic through confidential instructions prepended to user inputs at inference time. As these instructions frequently encode competitive advantages and sensitive operational details, they are treated as protected assets by deploying organizations. Prior work has demonstrated that system prompts are susceptible to extraction attacks, wherein adversaries construct malicious queries to coerce a model into disclosing its hidden context. However, existing attacks operate exclusively in the textual modality, leaving the visual channel entirely unexplored as an attack vector. This is a significant oversight: visual tokens are projected into the text embedding space, making the image a co-equal input to the decoder that processes the system prompt, and an attack surface that text-only defenses miss. In this paper, we present the first system prompt extraction attack against VLLMs that operates entirely through the image modality. We introduce DISPEL, a DIffusion-guided System Prompt Extraction via reinforcement Learning that formulates adversarial image generation as a learned policy problem and fine-tunes a pretrained diffusion model with LoRA, encoding the adversarial signal in image semantics rather than an additive perturbation, so that generated images reliably elicit system prompt leakage while resisting purification-based defenses. Extensive evaluation across multiple VLLMs and datasets demonstrates that DISPEL successfully extracts hidden system prompts and significantly outperforms state-of-the-art text-based baselines on exact-match metrics, exposing a critical and previously uncharacterized attack surface in deployed multi-modal systems.
