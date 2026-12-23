---
title: "2DSD: Two-Dimensional Speculative Decoding for Looped Language Models"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.35772"
authors: ["Minseo Kim, Arnav Chavan, Minhyuk Seo, Yuezhou Hu, Minjae Lee, Wonjun Kang, Michael W. Mahoney, Kurt Keutzer, Coleman Hooper, Amir Gholami"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 45
guid: "oai:arXiv.org:2612.35772v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

Looped language models (LMs) increase effective depth without increasing parameter count, but decoding latency and KV cache memory scale linearly with the number of loops. Speculative Decoding (SD) drafts tokens cheaply along the token dimension and verifies them in parallel using the target LM. Looped LMs, however, expose two axes of speculation, tokens and depth. We exploit this fact and propose 2DSD, a two-dimensional SD method designed for looped LMs. It combines block drafting at early-loop readouts with overlapping loop execution while preserving the model's greedy outputs and sampling distribution. To further improve throughput, we integrate last-loop KV cache sharing to reduce KV cache read traffic, applying lightweight self-distillation where needed to maintain model quality. Across different looped LMs, 2DSD achieves geometric mean throughput speedups of up to 7.6x for greedy decoding and 5.5x for sampling over native AR. 2DSD sustains speculation gains at long context and across hardware platforms, and reduces KV cache storage while preserving model quality. Overall, 2DSD solves two critical issues in looped LMs (KV cache memory and low throughput) and makes effective-depth scaling at a fixed parameter count practical for inference.
