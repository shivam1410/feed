---
title: "Parallelizing Flows for One-Pass Action Generation"
category: "Robotics & Engineering"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.37079"
authors: ["Kangye Ji", "Yanze Zou", "Hanyun Cui", "Zhijian Fang", "Yuzhi Huang", "Jingyan Jiang", "Chenglei Wu", "Yuan Meng", "Zhi Wang"]
date: "2026-12-21T19:00:00.000Z"
score: 40
guid: "2612.37079"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.37079.png"
generated: "2026-12-24T19:04:26+05:30"
---

Flow-based robot policies generate high-quality actions, yet iterative denoising bottlenecks their closed-loop responsiveness. Existing methods accelerate generation by reducing computation, sacrificing either generality or quality. We instead scale test-time computation within a single forward pass, denoising multiple timesteps in parallel. Such parallelism, however, conflicts with the sequential nature of denoising. Our key insight is to amortize the sequential denoising process across replanning steps, enabling the parallel computation of successive action chunks within each forward pass. In this paper, we present OneFlow, a universal framework for one-pass action generation of any pretrained flow-based robot policy. Specifically, OneFlow maintains a rolling pipeline of action chunks at staggered noise levels. At each replanning step, it advances the chunks in parallel with a single forward pass, fully denoising the final chunk for execution. As execution progresses, OneFlow introduces streaming alignment to slide the chunks along the advancing action horizon and parallel reconstruction to update them with the latest observation. To further accelerate inference, we introduce a system-level execution engine optimized for our parallel denoising pipeline. Experiments on RoboTwin, SimplerEnv, and RoboMimic demonstrate that OneFlow matches or exceeds multi-step task performance with a single forward pass across flow-matching policies, vision--language--action models, and world action models. With the execution engine, OneFlow+ delivers up to 30times end-to-end action-generation speedups relative to native implementations, reducing latency to 9.77 ms for GR00T N1.7 and 16.62 ms for Fast-WAM.
