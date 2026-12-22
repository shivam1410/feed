---
title: "ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback"
category: "Other"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.31059"
authors: ["Zikai Wang", "Zhilu Zhang", "Zhixiong Ma", "Hongzhi Zhang", "Hui Li", "Wangmeng Zuo"]
date: "2026-12-17T19:00:00.000Z"
score: ""
guid: "2612.31059"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.31059.png"
generated: "2026-12-22T15:39:23+05:30"
---

Multimodal LLM agents offer a promising paradigm for building simulation-ready worlds from embodied manipulation videos via code synthesis. However, existing agents rely primarily on visual checks, ungrounded self-assessments, or coarse execution signals, making it difficult to validate coupled modeling assumptions and pinpoint error sources. We present ExecWorld, an agentic framework that closes the refinement loop through an iterative execute-feedback-refine cycle. By running both demonstrated and probing manipulation tasks in simulation, ExecWorld extracts structured and quantified feedback across visual consistency, physical validity, and task constraints. This multi-level evidence identifies failure causes and guides targeted revisions to both the world representation and its associated policies. Extensive experiments on the Video2World benchmark demonstrate that ExecWorld achieves a state-of-the-art V2WScore of 68.14 and outperforms existing automated agentic baselines, with substantial gains in physical validity and complex manipulation success.
