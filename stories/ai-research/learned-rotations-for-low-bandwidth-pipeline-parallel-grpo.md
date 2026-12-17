---
title: "Learned Rotations for Low-Bandwidth Pipeline-Parallel GRPO"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25732"
authors: ["Paul Janson, Eugene Belilovsky"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.25732v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Communication-efficient model parallelism is essential for enabling collaborative reinforcement learning (RL) of large language models over low-bandwidth networks. Unlike supervised training, online RL relies on the policy to generate its own training data, making aggressive communication compression particularly challenging. We investigate compression of activations and activation gradients throughout pipeline-parallel group relative policy optimization (GRPO). While hybrid quantization preserves learning at moderate compression ratios, more aggressive compression degrades rollout quality and substantially reduces reward variation. To overcome this limitation, we learn orthogonal coding bases that concentrate activation energy into high-precision coordinates and refine them to preserve next-token predictions. At 11.46x payload compression, our learned basis produces nine times as many informative reward groups as the original basis before the first policy update. In 300-step experiments on Qwen2.5-Math-1.5B with four simulated pipeline stages, our approach achieves 62.4% MATH-500 avg\@8 accuracy, compared with 21.2% using the original basis and 63.0% with uncompressed GRPO. A packed systems test achieves a 2.81x speedup in rollout generation and training forward and backward passes under emulated 20 Mbit/s links.
