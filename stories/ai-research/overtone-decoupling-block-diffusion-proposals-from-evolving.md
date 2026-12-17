---
title: "OVERTONE: Decoupling Block-Diffusion Proposals from Evolving Autoregressive Backbones"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25785"
authors: ["Fanzhe Wei, Chenyu Wang, Li Liu"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.25785v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Full-weight block-diffusion conversion rewrites each new autoregressive (AR) backbone, entangling its target distribution, tokens per round, and cost per round. We introduce Overtone, a block-diffusion proposal stream adding under $0.3\%$ parameters to a frozen AR parent: a full-depth bidirectional adapter reads committed state without writing to it, while a lightweight recurrent sampler couples tokens within each block. The parent verifies every drafted token -- preserving its target distribution in exact arithmetic -- and doubles as teacher, so training needs only prompts and takes hours. Holding each parent's distribution fixed across consecutive 35B backbones isolates intra-block coupling from rejection-induced boundary shifts and reveals a simple rule: training buys tokens per round; the backbone sets their break-even price. On Qwen3.6 that price is high, and both Overtone and full retraining trail AR; on Qwen4 it falls, and Overtone reaches $2.0\times$ AR decode speed ($1.1\times$-$1.9\times$ end-to-end), transferring to vision and 4-bit quantization without retraining.
