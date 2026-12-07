---
title: "Learning Decomposed Visibility for Efficient Active Exploration of Cluttered Scenes"
category: "Robotics & Engineering"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.36923"
authors: ["Suyun Lee", "Minsoo Choi", "Jihwan Gong", "Unghui Nam", "Minji Bae", "Byonghyo Shim"]
date: "2026-11-26T19:00:00.000Z"
score: 30
guid: "2611.36923"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.36923.png"
generated: "2026-12-07T19:23:50+05:30"
---

Active exploration in cluttered environments is essential for reconstructing occluded 3D scenes, requiring both observation and physical interaction. Existing methods rely on belief maps that indicate where the scene is unresolved but not how each region can be resolved, estimating the gains of viewing and pushing only through costly lookahead or hand-tuned heuristics. We propose DiVE (Decomposed Visibility Estimator), a learned model that predicts two decomposed visibility maps: a view-resolvable map and a push-resolvable map, making explicit what each action mode can reveal. By converting these modality-specific predictions into a common visibility-gain scale, DiVE supports a hierarchical decision structure: the robot first chooses between observation and interaction, then selects the specific action through a mode-specific policy. In simulation, DiVE improves occupancy IoU by 11.3% on extreme-occlusion shelf scenes and runs 13.2 times faster per step (19.8 times faster in planning) than a state-of-the-art baseline. Deployed zero-shot on a real robot, it recovers 79.2% of initially occluded objects. Project page: https://lee-su-yun.github.io/DiVE/
