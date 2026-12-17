---
title: "ForceMixer: Interaction-Regulated Token Mixing for Redundant Multi-Channel Time Series"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25973"
authors: ["Jun Ye, Yuting Li"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 50
guid: "oai:arXiv.org:2612.25973v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Multi-channel time series such as EEG, ECG, and EMG are commonly modeled by attention-based architectures that tokenize signal segments. Adjacent channels record similar waveforms, and even distant ones capture the same underlying sources, yielding many near-duplicate tokens. As attention averages each token over the others, this redundant majority dominates the mixing and dilutes the discriminative evidence carried by a few channels or brief intervals. To bridge this gap, we propose ForceMixer, an interaction-regulated token mixer inspired by the social force model. It recasts token updating as a particle system under three forces. A drive binds each token to its own evidence, an attraction gathers related tokens, and a repulsion separates near-duplicates, preserving global context without homogenizing local evidence. We further derive a closed-form relaxation that evaluates the interaction field at the initial token state, avoiding an explicit iterative rollout while retaining the $O(N^2)$ asymptotic scaling of attention. Across six multi-channel benchmarks, ForceMixer surpasses convolutional and attention-based models and remains competitive with recent state-of-the-art methods. Representation-level analysis shows that it aggregates related tokens selectively while maintaining higher representational diversity than standard mixing. By regulating token interaction intrinsically, ForceMixer provides an effective and interpretable inductive bias for redundant multi-channel time series.
