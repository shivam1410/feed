---
title: "The Geometry of Identity: Geometry-Anchored Instance Segmentation for Every Gaussian"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.33904"
authors: ["Jinwoo Lee", "Suin Lee", "Hyunjung Shim"]
date: "2026-12-20T19:00:00.000Z"
score: 35
guid: "2612.33904"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.33904.png"
generated: "2026-12-24T19:04:26+05:30"
---

3D Gaussian Splatting delivers real-time, high-fidelity view synthesis but lacks explicit object-level decomposition, limiting its use in interactive applications requiring object manipulation. Existing methods address this by attaching learnable identity features to Gaussians and optimizing them through rendered 2D masks. However, this rendering-based formulation ties object identity to image-space supervision rather than complete 3D object structure, leaving occluded, partially visible and interior Gaussians poorly constrained. We introduce GAIN-GS (Geometry-Anchored INstance segmentation for Gaussian Splatting), a framework that reformulates 3D instance segmentation as a direct, in-scene Gaussian classification problem. First, a median-depth pixel-to-Gaussian correspondence anchors 2D mask evidence to the object surface. Second, the explicit Gaussians serve as cross-view anchors that align inconsistent mask identities and accumulate multi-view support into per-Gaussian labels. Finally, an in-scene classifier infers consistent identities for under constrained Gaussians. To directly evaluate 3D volumetric completeness, we score instance identities at the Gaussian level rather than only through rendered masks. Across challenging benchmarks, our method achieves superior per-Gaussian classification while also improving conventional mIoU and Panoptic Quality.
