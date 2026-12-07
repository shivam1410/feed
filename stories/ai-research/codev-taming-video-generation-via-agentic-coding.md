---
title: "CodeV: Taming Video Generation via Agentic Coding"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.07890"
authors: ["Longbin Ji", "Wenxue Li", "Kaifei Wang", "Yujia Zhang", "Jiaqi Xu", "Songlian Li", "Xiaodi Li", "Le Wang", "Quande Liu", "Xi Chen"]
date: "2026-12-03T19:00:00.000Z"
score: 30
guid: "2612.07890"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.07890.png"
generated: "2026-12-07T19:23:50+05:30"
---

Recent advances in video generation are shifting the paradigm from coarse-grained synthesis toward fine-grained directorial control. However, existing models still struggle to satisfy complex, compositional constraints, particularly in achieving fine-grained intent alignment, accurate and expressive motion dynamics, and persistent scene--state consistency across shots and viewpoints. To address these challenges, we propose CodeV, a framework that couples code-driven spatiotemporal proxy generation with diffusion-based photorealistic video synthesis. To construct accurate proxies under intricate constraints, we develop Hierarchical Agent Orchestration for coordinated constraint interpretation, spatiotemporal planning, adaptive motion modeling, and code generation, together with Constraint-Aware Adaptive Refinement for execution-based verification and targeted iterative correction. We further introduce a Generalized Proxy Renderer that combines Cross-Granularity Proxy Training with proxy-prompt alignment, enabling precise spatiotemporal control and robust generalization across proxies of varying geometric complexity. Its versatility extends beyond agentic coding to broader 3D content creation and animation workflows. Furthermore, we introduce CodeVid-Bench, a comprehensive benchmark featuring intertwined action, camera, and scene-state constraints. Extensive experiments on CodeVid-Bench and a public benchmark demonstrate that CodeV substantially outperforms state-of-the-art open-source video generation models and achieves performance comparable to leading closed-source models in constraint satisfaction, motion quality, and scene-state consistency.
