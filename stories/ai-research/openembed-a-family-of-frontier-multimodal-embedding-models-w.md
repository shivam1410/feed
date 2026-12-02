---
title: "OpenEmbed: A Family of Frontier Multimodal Embedding Models with Open Data, Code, and Weights"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.02432"
authors: ["Yanqing Liu", "Letian Zhang", "Huaxiu Yao", "Zeyu Zheng", "Yuyin Zhou", "Cihang Xie"]
date: "2026-11-30T19:00:00.000Z"
score: 55
guid: "2612.02432"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.02432.png"
generated: "2026-12-02T22:38:48+05:30"
---

Industry labs offer leading multimodal embedding models only via proprietary APIs (e.g., Google, Amazon, ByteDance) or open weights (e.g., Alibaba, Tencent, NVIDIA), without releasing their full post-training data, recipes, and code. We present OpenEmbed, a family of 0.8B-9B multimodal embedding models with frontier-competitive performance and fully open post-training. Built on Qwen3.5 backbones over 122 datasets (51M curated query-target pairs), our two-stage recipe pairs contrastive learning with decoupled distillation. Across 2B-9B, OpenEmbed matches or approaches leading industry models on MMEB-V2, scoring 81.1 on its 36 image tasks (including a state-of-the-art 97.6 on grounding) and 82.4 on 24 visual-document tasks at 9B. OpenEmbed-2B exceeds the strongest prior fully open 2B model (VLM2Vec-V2) by 14 points on images and 11 on visual documents. OpenEmbed-9B also surpasses public benchmark results for Google, Amazon, and Voyage APIs on DOCCI and ViDoRe V3. Controlled ablations show that broader task coverage, lightweight vision adaptation, explicit page negatives, and decoupled distillation drive these gains. We release our data, code, and weights to support fully reproducible multimodal embedding research.
