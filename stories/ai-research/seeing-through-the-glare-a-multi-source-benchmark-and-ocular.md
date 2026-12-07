---
title: "Seeing Through the Glare: A Multi-Source Benchmark and Ocular-Adaptive Pixel MeanFlow for Eyeglass Reflection Removal"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2610.10703"
authors: ["Tao Liu", "Youwei Pang", "Kailai Zhou", "Jiaming Zuo", "Hanqi Liu", "Wei Ji", "Peng-Tao Jiang", "Xiaofeng Liu", "Weisi Lin", "Xiaoqi Zhao"]
date: "2026-11-20T19:00:00.000Z"
score: 25
guid: "2610.10703"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2610.10703.png"
generated: "2026-12-07T19:23:50+05:30"
---

Eyeglass reflection removal is important across smartphone imaging, video conferencing, and other face-centric visual applications. The task is challenging because reflections range from mild photometric contamination to severe ocular occlusion, requiring selective correction and plausible reconstruction without altering identity or natural appearance. Existing datasets cover limited reflection conditions, constraining generalization to complex real-world scenes and systematic evaluation. We introduce OcuBench, a multi-source benchmark comprising 10,280 controllable synthetic pairs, 732 real-input pseudo-pairs, and 458 independent real-world test images, supporting both paired evaluation and assessment beyond generated supervision. We further propose OcuFlow, an ocular-adaptive pixel MeanFlow (pMF) framework for efficient, detail-preserving restoration. It combines geometry-adaptive representation with one-step pMF to focus reconstruction on reflection-obscured ocular regions, together with native-resolution frequency-preserving synthesis to retain reliable observed details. Experiments across diverse reflection conditions demonstrate that OcuFlow achieves consistent advantages in reflection removal quality, ocular fidelity, and efficiency. In a blind user study, it receives 67.32% of selections, 6.2times the next-best share. The code and dataset will be released at https://github.com/NTU-AI4X/OcuFlow.
