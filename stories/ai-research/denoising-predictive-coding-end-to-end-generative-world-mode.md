---
title: "Denoising Predictive Coding: End-to-End Generative World Models"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.07941"
authors: ["Dongwon Kim", "Yeho Gwon", "Gawon Seo", "Ying Wang", "Gaoyue Zhou", "Jeany Son", "Suha Kwak"]
date: "2026-12-03T19:00:00.000Z"
score: 35
guid: "2612.07941"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.07941.png"
generated: "2026-12-07T19:23:50+05:30"
---

World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning. Real-world observations are partial and bury high-level structure in perceptual detail, calling for a stochastic world model whose representation is learned end to end with the dynamics. However, existing stochastic world models predict in pixels or in reconstruction-oriented VAE features fixed before the dynamics are learned. To address this, we propose Denoising Predictive Coding (DPC), which turns a video generative model into a Joint-Embedding Predictive Architecture (JEPA): its high-level representation is learned end to end by predictive coding with the denoising loss itself, the error in denoising future latents from past ones. On real-world driving and navigation, DPC improves over a frozen representation and deterministic prediction. DPC-WAM, our World-Action Model trained from scratch on 4,500 hours of robot data, is comparable to recent vision-language-action and world-action models with far fewer parameters.
