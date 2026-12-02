---
title: "LeanWAM: Lean Imagination for Efficient World Action Model Training"
category: "Robotics & Engineering"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.02077"
authors: ["Ruonan Yu", "Junyi Hu", "Zigeng Chen", "Zhenxiong Tan", "Heshuai Li", "Weihao Yu", "Songhua Liu", "Xinchao Wang"]
date: "2026-11-30T19:00:00.000Z"
score: 30
guid: "2612.02077"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.02077.png"
generated: "2026-12-02T22:38:48+05:30"
---

World action models (WAMs) typically leverage pretrained video generation backbones to couple robot action prediction with future visual dynamics modeling, enabling policies to anticipate how the environment may evolve. Although WAMs differ in how predicted futures are used at inference, future visual prediction remains a common training objective that encourages the model to learn how the scene may evolve from the current observation. We argue that, since scene evolution is inferred from the current observation and the observation stream is already updated throughout the video backbone to support action prediction, future tokens can leverage its progressively refined representations through attention to predict future frames without being updated at every layer. However, existing WAMs largely inherit full-depth future-token processing from pretrained video generators, incurring substantial training cost. Building on this insight, we introduce LeanWAM, an efficient imagination framework that employs boundary-anchored sparse depth routing to enable asymmetric computation within a shared backbone. LeanWAM preserves the original video prediction objective and supervision while substantially reducing training cost. Experiments across three action-future coupling schemes, including joint prediction, inverse-dynamics modeling, and representation-only designs, on LIBERO, RoboTwin 2.0, and real-world robotic manipulation tasks show that LeanWAM can reduce the computational cost of training by up to 2.04times while improving task success.
