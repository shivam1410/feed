---
title: "PhyState: From RGB to Physics-Grounded 4D Latent World Models"
category: "Other"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.28870"
authors: ["Yuqun Wu", "Vikram Voleti", "Mallikarjun Byrasandra Ramalinga Reddy", "Henry Che", "Wei Cao", "Derek Hoiem", "Shenlong Wang", "Shimon Vainer", "Mark Boss"]
date: "2026-12-17T10:03:22.000Z"
score: ""
guid: "2612.28870"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.28870.png"
generated: "2026-12-22T15:39:23+05:30"
---

We present PhyState, a world model that forecasts the physics-grounded 4D future from RGB. Instead of predicting pixels, PhyState predicts where things will be in 3D, how fast they move, and when they collide. Our key idea is to construct a compact latent space from a pretrained visual encoder for 4D perception and roll it forward to generate diverse futures. From the predicted latents, we decode future 3D point tracks, velocities, and collisions with a 4D perception model. A good latent must both perceive and forecast well. We test five pretrained encoders, frozen and finetuned, on synthetic and real robot data. We find that good perception does not imply good forecasting, and that 4D supervision, not RGB reconstruction, makes a better latent. From a single RGB frame, PhyState matches PointWorld-L, which takes 3D points as input, on 3D point prediction. It also beats a video generation baseline on real-world rope manipulation with model-predictive control. Project page: https://phystate.github.io/.
