---
title: "Few-shot Task Learning via Compositional Concept Inference"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.06459"
authors: ["Hanming Ye, Yiding Song, Yilun Du"]
date: "Mon, 07 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.06459v1"
image: ""
generated: "2026-12-07T19:23:50+05:30"
---

Humans can learn new tasks from just a few demonstrations. Prior methods like behavior cloning struggle to replicate this ability because they imitate demonstrations without learning the underlying concepts, such as goals, positional relations, and constraints. To address this challenge, we propose COIN, an approach that solves novel tasks by inferring familiar concepts from contextual demonstrations then composing them. We implement this approach with a diffusion model, and show that it is effective at few-shot learning across diverse domains. On tasks including object rearrangement and goal-oriented navigation, COIN recombines previously seen concepts to solve novel tasks at inference time. On the LIBERO robotics benchmark, COIN achieves a 96.6% average success rate on LIBERO-90, matching pretrained policies such as $\pi_0$ with roughly $7\times$ fewer parameters. When fine-tuning on unseen tasks with limited demonstrations, COIN outperforms baselines by an increased margin, highlighting the advantage of concept inference over end-to-end policy adaptation in the few-shot regime. The website and code for this paper can be found at https://compositional-concepts.github.io/.
