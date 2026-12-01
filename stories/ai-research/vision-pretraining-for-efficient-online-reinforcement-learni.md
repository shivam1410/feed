---
title: "Vision Pretraining for Efficient Online Reinforcement Learning"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38518"
authors: ["Kuo-Han Hung, Perry Dong, Dorsa Sadigh, Chelsea Finn"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 22
guid: "oai:arXiv.org:2611.38518v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Visual representations play a central role in the sample efficiency of vision-based online reinforcement learning (RL), yet current methods mostly initialize the encoder from general-purpose vision models or from imitation learning. We find that these pretrained representations do not reliably help online RL: they often perform similarly to or worse than a randomly initialized encoder. In this work, we present Value Representation Pretraining (VRP), a visual representation pretraining method for online RL. VRP combines TD learning with an action-contrastive loss to learn representations that capture task progress and how each action changes the expected future return, information the critic needs during fine-tuning. With the off-policy algorithm EXPO, VRP improves sample efficiency over a randomly initialized encoder by 2.08x across 3 robomimic and 15 RLBench tasks, whereas encoders pretrained with non-RL pretraining methods like imitation learning, time-contrastive learning, or DINOv2 provide little to no improvement. With the on-policy algorithm PPO, VRP also achieves the highest average success rate on robomimic, raising it from 86.4% with random initialization to 96.8%. Website: https://khhung-906.github.io/vrp/
