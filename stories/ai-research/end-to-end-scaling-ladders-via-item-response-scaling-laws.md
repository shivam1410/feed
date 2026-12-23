---
title: "End-to-End Scaling Ladders via Item-Response Scaling Laws"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.36051"
authors: ["Cole Hawkins, Tijmen Blankevoort"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 42
guid: "oai:arXiv.org:2612.36051v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

Scaling ladders provide a strong methodology for hill-climbing in pretraining but are uncommon in post-training. This is a major development efficiency challenge as relative post-training compute allocations grow and base model sizes increase. Inspired by observational scaling laws and Item Response Scaling Laws, we pretrain and post-train a ladder of 16 models at five sizes and fit item-response capabilities to their answers on 15 benchmarks. From 470M to 8B, we observe that latent capability is log-linear in compute. When fitting held-out models' benchmark scores, item-response capability estimation reduces mean absolute error 1.7-2.5X relative to the best bits-per-byte (BpB) link function. More importantly, scaling ladders based on latent capability enable us to measure post-training effects across scales, which base-model BpB cannot. For instance, SFT+GRPO acts as a 1.84X compute multiplier over SFT alone.
