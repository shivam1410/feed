---
title: "DriveStreamBench: Evaluating User-Conditioned Watch-and-Notify in Streaming Driving Video"
category: "Robotics & Engineering"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.40972"
authors: ["Yi Wang", "Xin Zhao", "Tian Meng", "Rui Dai", "Chi Zhang", "Cui Tang", "Bingzheng Liu", "Fucheng Wang", "Haopeng Zhang", "Ruidong Ding", "Yang Li", "Kaikui Liu", "Xiangxiang Chu"]
date: "2026-11-29T19:00:00.000Z"
score: 33
guid: "2611.40972"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.40972.png"
generated: "2026-12-01T19:03:48+05:30"
---

Vision-language models (VLMs) have made steady progress as in-vehicle driving assistants, yet existing evaluations largely remain offline, focusing on perception and short-term reasoning over pre-recorded driving scenes. A complementary capability is still underexplored: whether a model can continuously monitor a causal driving video stream and issue a calibrated alert when a user-specified condition is met. Existing driving benchmarks mainly assess reactive understanding, while recent streaming video benchmarks are developed largely outside the driving domain. To this end, we introduce DriveStreamBench, a driving and streaming video benchmark that organizes this capability spectrum into four cognitive levels constructed from a shared pool of driving events, to support level-wise capability profiling and gated evaluation. We evaluate various vision-language models along with DriveStream-SFT, a supervised reference baseline trained on the benchmark's training split, under a unified streaming protocol. DriveStreamBench tests a basic but necessary capability, and all evaluated models fall short of it; current vision-language models are not yet ready for user-conditioned alerting in driving. Resources are available at https://github.com/AMAP-ML/DriveStreamBench and https://github.com/AMAP-ML/DriveStreamBench/releases.
