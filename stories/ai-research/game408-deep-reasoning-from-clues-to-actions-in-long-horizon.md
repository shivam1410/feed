---
title: "Game408: Deep Reasoning from Clues to Actions in Long-Horizon Narrative Game Worlds"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.35460"
authors: ["Jing Wang", "Modi Jin", "Shichao Chen"]
date: "2026-11-25T19:00:00.000Z"
score: 45
guid: "2611.35460"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.35460.png"
generated: "2026-12-03T19:04:10+05:30"
---

Long-horizon narrative reasoning games require agents to integrate clues, retrieve memories, acquire evidence and advance the story through concrete actions. Reasoning and execution are interdependent during interaction, while a shared outcome signal makes it difficult to distinguish errors in intent from failures in execution. To address this problem, we construct Game408, a dataset for game reasoning that provides fine-grained supervision across 54 games, 408 checkpoints, and over 24K human reasoning and action records. Building on Game408, we introduce GameHunter. Supervised fine-tuning establishes reasoning and action generation, followed by stage-wise decoupling through action bootstrapping to focus on execution. Local distillation on autonomous trajectories then jointly trains reasoning and actions for sustained coordination. Experiments show that GameHunter outperforms general-purpose models and existing game agents in both task completion rate and action selection accuracy on long-horizon reasoning games. Ablations validate the effectiveness of stage-wise decoupling and local distillation for autonomous trajectory generation.
