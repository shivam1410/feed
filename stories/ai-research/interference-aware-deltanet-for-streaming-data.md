---
title: "Interference-Aware DeltaNet for Streaming Data"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.34985"
authors: ["Sanghyeok Chu, Pyunghwan Ahn, Gwangmo Song, Seung Hwan Kim, Honglak Lee, Bohyung Han"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2611.34985v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

Transformers excel at sequence modeling through attention, but their quadratic compute and growing key-value cache make them costly for long-range streaming tasks. Linear attention variants, such as DeltaNet, address this by reformulating attention as a recurrent memory equipped with an error-corrective update rule. However, we show that DeltaNet's update rule induces unintended interference on past-key responses, as the correction signal leaks into every past key that is not orthogonal to the current one. We propose Interference-Aware DeltaNet (IA-DeltaNet), which generalizes the delta rule by decoupling the key used for error evaluation from the direction along which the memory is updated. We formulate the choice of write direction as a constrained quadratic program that minimizes the total squared interference on past-key responses while exactly preserving DeltaNet's current-key correction, and derive its closed-form solution as a preconditioned key obtained from the inverse uncentered covariance of past keys. To ensure scalability, we further introduce a diagonal approximation of the past-key covariance, preserving the per-step efficiency and chunk-parallelizability of the original architecture. When integrated as a memory module in a VideoLLM, IA-DeltaNet consistently outperforms baselines on streaming video understanding under equivalent bounded memory budgets, with further analyses offering insights into its memory dynamics and computational efficiency. Collectively, these results indicate that explicitly accounting for past-key geometry is essential for designing associative memory in linear-attention architectures.
