---
title: "MINT: Online Monitoring of Model Internals During Distributed LLM Training"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.29748"
authors: ["Sixian Xiong, Nengneng Yu, Yibo Zhao, Wei Wang, Zaoxing Liu"]
date: "Mon, 21 Dec 2026 00:00:00 -0500"
score: ""
guid: "oai:arXiv.org:2612.29748v1"
image: ""
generated: "2026-12-22T15:39:23+05:30"
---

Pretraining a large language model takes weeks, yet operators still judge it by loss curves and occasional benchmarks that can miss a fault confined to a single layer or expert. Model internals carry much richer information, but monitoring them continuously requires moving large, sharded tensors off the GPU without slowing down training. We present MINT, a system for online monitoring of model internals in distributed training. Our key observation is that training is periodic. The windows in which device-to-host copies do not interfere with training recur in every iteration, and MINT learns online how much data each window can carry. On three MoE models with up to 32 H100 GPUs, MINT adds 0.002-1.94% overhead per signal, versus 7.53-71.42% for hook-based tools. Its signals track downstream performance better than validation loss (Pearson 0.809-0.861 vs. 0.670) and catch an injected corruption and a reproduced expert-duplication bug at the first affected iteration, while training loss changes by less than 1%. MINT is available at https://github.com/ProjectDMX/DMI.
