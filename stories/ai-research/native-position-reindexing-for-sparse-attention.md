---
title: "Native Position Reindexing for Sparse Attention"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.37952"
authors: ["Lei Zhu", "Zexuan Qiu", "Zhiwei Li", "Zhongwei Wan", "Tong Che", "Huayang Li", "Tian Liang", "Hao Gu", "Zhijiang Guo", "Irwin King", "Leo Liang"]
date: "2026-11-26T19:00:00.000Z"
score: 33
guid: "2611.37952"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.37952.png"
generated: "2026-12-01T19:03:48+05:30"
---

Sparse attention typically inherits positional encodings designed for dense attention, despite changing each query's context. Although sparse attention bounds the number of attended keys, these encodings retain large original-sequence distances poorly covered or unseen during training. We argue that positional distances should instead be co-designed with sparse attention, letting long-range interactions share positional representations with short-range ones. To realize this co-design, we make position reindexing native to sparse-attention training: each query's selected tokens receive consecutive positions in their original order during both training and inference, limiting relative distances to the attention budget rather than the full sequence length. Unlike inference-time reindexing in StreamingLLM, native training lets the model adapt to these query-dependent positions rather than merely tolerate them. Applying this rule to rotary position encoding (RoPE) yields ReIndexing RoPE (RiRoPE). A challenge is that query-dependent rotations hinder reuse of rotated keys, erasing the efficiency gains of sparse attention; we address it with structure-aware rotation reuse and fused kernels that preserve tensor-core matrix multiplication without materializing per-pair rotated keys. With matched OLMo-3-7B continued pretraining, RiRoPE outperforms a sparse-attention baseline using RoPE with YaRN at 64K by 6.14 RULER points (74.10 to 80.24) and 4.40 HELMET points (42.97 to 47.37). At 512K---eight times the training length---it retains about 90\% of its 64K RULER score without further training or positional retuning. Native training also outperforms inference-only switching by 21.24 RULER points at 256K. Our work motivates co-designing positional encodings with sparse attention, reframing sparsity not merely as a computational constraint but as an opportunity for better long-context modeling.
