---
title: "ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments"
category: "Other"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.28817"
authors: ["Haoyuan Chen", "Shuo Liang", "Hexin Wang", "Yixing Ma", "Zhongjie Lao", "Hongzhan Lin", "Enqiao Lu", "Guangyang Wu", "Zeyu Liang", "Meng Luo", "Jinchang Zhang", "Yanlin Li", "Jixian Liu", "Run Liu", "Bolong Feng", "Yi Zhang", "Chongbin Yu", "Wangbo Zhao", "Lei Wang", "Jun Cheng", "Pengfei Zhou"]
date: "2026-12-17T09:40:56.000Z"
score: ""
guid: "2612.28817"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.28817.png"
generated: "2026-12-22T15:39:23+05:30"
---

How well can agents execute tasks from abstract goals through visual interaction in 3D environments? We introduce ARC-AGI-3D, a physics-based benchmark spanning 12 scenes, five domains, and 48 tasks (L1-L4) along two complementary axes: two levels of instruction abstraction and two levels of robot control. Each task pairs a standard and an abstract prompt under matched starts and predicates (96 variants), probing rule discovery, planning, memory, and emergencies. Along the control axis, the High-Level track pairs dual views, discrete navigation, and pose-conditioned interact under an energy budget to isolate cognitive decision-making, whereas the Native track provides a standardized open interface exposing base, joint, gripper, and sensor control across five simulated robots under contact-rich physics. In High-Level evaluations across ten configurations and 20 humans, the top agent solves 45.8% of independent variants (44/96) versus 88.1% for humans (846/960); visual exploration narrows the initial abstraction gap yet leaves execution loss for stronger agents, transfer varies across harnesses, and emergencies remain largely unsolved (4/240). For the Native track, privileged-state replay on Quanta X1 Pro/G confirms 48/48 fixed-start task solvability, stability, and deformable-mesh soundness, leaving autonomous visuomotor benchmarking as an open track.
