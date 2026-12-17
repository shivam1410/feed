---
title: "Two-Sided Excess-Risk Bounds and Scaling Properties for Pretraining with One-Block Causal Transformers"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25899"
authors: ["Junqing Cao, Xiao-Shan Gao"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.25899v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Scaling laws provide a fundamental framework for understanding and guiding the pretraining of large language models (LLMs). However, existing theoretical studies often focus on simplified models, regression regimes, specific data distributions, or generalization bounds that increase with model size, leaving open how the excess risk of next-token prediction decreases jointly with parameter count and sample size. We address this question by analyzing one-block causal transformers equipped with pre-LayerNorm and rotary positional embeddings. The key idea is to relate the approximation capabilities of transformers under a finite parameter budget to the probability distribution of contexts. We first establish distribution-dependent upper and lower bounds for general data distributions, showing that the expected excess risk tends to zero as both parameter count $P$ and sample size $N$ increase. We then specialize our analysis to Markov distributions of order at most $r$ whose average input-token frequencies follow a Zipf law with exponent $s>1$, deriving explicit scaling exponents $\alpha=(s-1)/(2r)$ and $\beta=(s-1)/(s+r-1)$ for the parameter and sample-size upper bounds, respectively. Finally, we extend our analysis to approximate empirical risk minimization over a suffix-dependent transformer class with parameter norm bounds independent of $P$ and $N$, recovering the same scaling exponents up to smoothing and optimization errors. Our results provide a theoretical foundation for scaling properties in transformer-based language-model pretraining.
