---
title: "EvoMA: Evolving Entity Memory Agent for Consistent Long Video Generation"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.00098"
authors: ["Yifei Jia", "Pengjun Fang", "Yazhou Xing", "Jingyi Fa", "Junhong Ruan", "Runtao Liu", "Yingqing He", "Yaguang Wu", "Xiangjun Huang", "Qifeng Chen"]
date: "2026-11-29T19:00:00.000Z"
score: 35
guid: "2612.00098"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.00098.png"
generated: "2026-12-03T19:04:10+05:30"
---

Consistent long video generation requires preserving entity identity while tracking evolving states. Existing planning-based methods typically predefine entity-state trajectories and visual references, which can diverge from the actual content of generated clips and continuing user inputs. We introduce EvoMA, an Evolving Entity Memory Agent that treats memory management as an online decision-making process. EvoMA maintains a structured memory that separates persistent identities from evolving states and records state histories for characters, scenes, and objects using textual descriptions and visual references. A vision-language agent updates and queries this memory through an observe-think-act-verify loop, dynamically performing add, update, noop, and retrieve operations based on newly generated clips. Memory changes are verified against visual evidence before being committed, while retrieved entity-state references guide subsequent generation. We further train the memory agent with reinforcement learning to improve both memory updates and state retrieval. Experiments show that EvoMA improves identity consistency and state alignment in long and interactive video generation.
