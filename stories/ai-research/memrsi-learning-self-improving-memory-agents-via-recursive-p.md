---
title: "MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.36706"
authors: ["Litong Liu", "Tianxin Wei", "Yuanchen Bei", "Sikai Cheng", "Xuying Ning", "Zihao Li", "Zhining Liu", "Jiaru Zou", "Haonan Wang", "Zhenrui Yue", "Dongqi Fu", "Jianhui Sun", "Haixu Ma", "Yao Zhang", "Qifei Wang", "Ruiyi Li", "Serena Li", "Xiangjun Fan", "Bo Peng", "Weiwei Li", "Lizhu Zhang"]
date: "2026-11-25T19:00:00.000Z"
score: 45
guid: "2611.36706"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.36706.png"
generated: "2026-12-03T19:04:10+05:30"
---

Effective memory management enables personalized agents to use historical interactions and adapt to evolving user needs, and recent advances in reinforcement learning (RL) have opened new opportunities for learning memory management policies. However, memory policy learning typically relies on a harness designed in advance. As the policy improves, its remaining failure modes and learning needs change, while a fixed harness continues to organize interaction, feedback, and optimization according to its original design, which can limit further improvement. To address this challenge, this paper introduces MemRSI, a framework for learning self-improving personal memory agents through recursive policy-harness evolution. MemRSI builds a multimodal Memory Environment with a structured Memory Bank, validated operations, source evidence, and outcome feedback; initializes the manager through Memory Policy Learning with SFT and State-Conditioned GRPO (SC-GRPO); and applies Recursive Policy-Harness Evolution, in which the manager diagnoses its own failures, revises the harness, and keeps a revision only when further learning improves memory utility. On three main multimodal long-term conversational memory benchmarks, MemRSI raises the average judge score by 8.6 points over the strongest controlled baseline. A policy trained only on Mem-Gallery also improves over its untrained manager in all seven unseen evaluation settings without adaptation, by up to 11.3 points. The benefits hold across 4B, 9B, and 27B memory managers and extend to diverse answer models, including proprietary LLMs such as GPT and Claude.
