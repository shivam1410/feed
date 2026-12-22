---
title: "AMoMo: The Future as a Query for World Motion Models"
category: "Other"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.29449"
authors: ["Xiaoqian Liang", "Hongyuan Chen", "Yongshan Zhu", "Binbin Huang", "Anpei Chen"]
date: "2026-12-17T13:59:59.000Z"
score: ""
guid: "2612.29449"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.29449.png"
generated: "2026-12-22T15:39:23+05:30"
---

We introduce AMoMo, a world motion model that uses the future as a query to predict contact and the subsequent metric 3D motion from a single RGB image and a language instruction. In one forward pass of a pretrained video diffusion transformer, we aggregate the attention from future tokens to the observed tokens on the image grid and fuse it with instruction-conditioned features from observed frame, without generating any future image. A decoder combines this readout with the observed depth to predict a heatmap and a depth map for each waypoint, and camera geometry lifts them into 3D. We train the decoder jointly with LoRA adapters in the video DiT, using trajectory supervision only. Across seven test sets, AMoMo lowers the average displacement error to 13.8 cm from 24.7 cm for the strongest baseline, and runs in 0.35 s per prediction. The code and data are available at https://yubel426.github.io/AMoMo
