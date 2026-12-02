---
title: "ReWorldBench: Evaluating Code-Based Reconstruction and Editing of Realistic 3D Scenes"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.36206"
authors: ["Ruibing Wang", "Congyue Zhou", "Zhen Fang", "Xinge Peng", "Yongxuan Lv", "Haodong Li", "Guohui Zhang", "Xiaoxiao Ma", "Lin Chen", "Jie Huang", "Feng Zhao"]
date: "2026-11-25T19:00:00.000Z"
score: 35
guid: "2611.36206"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.36206.png"
generated: "2026-12-02T22:38:48+05:30"
---

Reliable 3D scenes provide a foundation for interactive experiences and embodied simulation. Coding agents offer a flexible way to build and edit these scenes through executable programs that describe geometry, appearance, and layout. These tasks, however, require not only executable code and convincing renderings, but also coherent layouts and physically plausible object relationships. Assessing these requirements is challenging, since spatial relationships are complex and meshes are often not clearly grouped into objects. We introduce ReWorldBench, a benchmark for code-based reconstruction and editing of realistic 3D scenes. First, we construct a dataset using a multi-agent pipeline for reference-image analysis and a three-stage workflow for Blender Python code generation, yielding 50 scenes across 20 categories with 2,350 assets. Second, we define three complementary tasks: image-conditioned reconstruction, asset-constrained layout, and instruction-guided editing. Together, they comprise 200 task instances spanning indoor and outdoor environments. Third, we establish a task-specific evaluation framework that assesses execution validity, task fulfillment, visual quality, and physical plausibility. Experiments on eight frontier coding agents show that, while leading agents reliably produce executable code, no single agent excels across all three tasks. These results highlight the gap between executable code and visually faithful, physically plausible, and controllable 3D scenes.
