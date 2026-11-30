---
title: "Jojo4D: Bundle Adjustment Strikes Back in Dynamic Scenes"
category: "Robotics & Engineering"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.37946"
authors: ["Johannes Weidenfeller", "Frano Rajič", "Dante Boeri", "Sergey Prokudin", "Siyu Tang"]
date: "2026-11-26T19:00:00.000Z"
score: 30
guid: "2611.37946"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.37946.png"
generated: "2026-11-30T19:04:20+05:30"
---

Accurate 4D reconstruction from a few cameras offers a flexible way to reconstruct dynamic scenes for spatial measurement and robotic interaction. Cameras may be stationary, moving, or mixed, with unknown calibration, making joint recovery of camera parameters and evolving scene geometry in a shared coordinate frame essential. Recent feed-forward models make dense reconstruction from dynamic multi-camera video increasingly accessible, but plausible predictions alone do not ensure geometric consistency. Optimization-based methods further refine dynamic multi-camera reconstructions, yet substantial errors remain in camera estimation and scene geometry. We introduce Jojo4D, a robust framework for reconstructing dynamic scenes from as few as two synchronized, uncalibrated cameras. Starting from feed-forward estimates, Jojo4D jointly refines camera intrinsics, poses, and sparse geometry through robust bundle adjustment on tracks built from dense matches. These tracks exploit complementary constraints: synchronized views constrain static and moving surfaces alike, while stationary points connect observations across time. With the refined cameras fixed, we triangulate reliable anchors and align feed-forward point maps to them, extending reconstruction into regions without reliable matches. To assess both camera recovery and dense reconstruction, we establish a unified benchmark under a common protocol across seven real and synthetic datasets with varying camera counts and motion. Jojo4D substantially reduces camera estimation errors and delivers higher average dense-reconstruction F1 scores than feed-forward and optimization-based baselines. Project page available at https://ethz-vlg.github.io/jojo4d/.
