---
title: "WAMderer: Spatially Grounded World-Action Model for Coherent Traversals"
category: "Robotics & Engineering"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.04359"
authors: ["Siyoon Jin", "Dahyun Chung", "Deokhwa Kim", "Kwonyoung Kim", "Seungryong Kim", "Somi Jeong"]
date: "2026-12-01T19:00:00.000Z"
score: 25
guid: "2612.04359"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.04359.png"
generated: "2026-12-03T19:04:10+05:30"
---

Imagining traversals from sparse egocentric observations and a goal image requires predicting where to move and what to see. Yet joint generation can produce camera trajectories that disagree with viewpoint changes in the video. We introduce WAMderer, a spatially grounded world-action generation framework that jointly models camera motion and visual observations using image-aligned camera-ray tokens and shared spatiotemporal positional encoding. To capture 3D scene structure, we further introduce an auxiliary depth branch predicting depth from shared features. We incorporate goal-relative supervision to encourage movement toward the destination, and develop a geometry-guided residual consistency loss to promote coherent visual predictions across viewpoints. We construct a CARLA traversal dataset with aligned RGB, depth, and camera poses, and evaluate video-action coherence by comparing predicted trajectories with motion recovered from generated videos. Experiments on synthetic and unseen real-world benchmarks demonstrate superior performance across most metrics. Our code will be publicly released.
