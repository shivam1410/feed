---
title: "LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.06318"
authors: ["Mian-Heng Shan", "Cheng-De Fan", "Cheng-Yu Yang", "Cheng-Kuan Lin", "Yu-Chee Tseng", "Yu-Lun Liu"]
date: "2026-12-02T19:00:00.000Z"
score: 20
guid: "2612.06318"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.06318.png"
generated: "2026-12-06T19:58:33+05:30"
---

Feature caching accelerates Diffusion Transformers (DiTs) by reusing intermediate features across timesteps. Recently, forecasting-based methods have shown that module features evolve predictably across timesteps, enabling temporal extrapolation for feature forecasting. However, storing module-level features and their historical states introduces substantial cache memory overhead. To solve this problem, we propose LiteCa, a training-free and plug-and-play memory-efficient feature caching framework. We observe that the Adaptive Layer Normalization (AdaLN) modulation parameters exhibit a low-rank structure, enabling LiteCa to build a more compact cache representation with an adjustable rank for different memory budgets. We further introduce Test-Time Correction to improve generation quality without changing the original forecasting method. Experiments on recent DiT models show that LiteCa reduces feature-cache memory by 90-99% compared with module-level caching, while improving both inference speed and generation quality and achieving state-of-the-art performance. Project page: https://samynhn.github.io/LiteCa/
