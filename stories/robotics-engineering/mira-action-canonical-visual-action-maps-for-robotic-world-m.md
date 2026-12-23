---
title: "Mira-Action: Canonical Visual Action Maps for Robotic World Models"
category: "Robotics & Engineering"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.36781"
authors: ["Zeyuan He", "Tianjia Liu", "Yang-Tian Sun", "Zehuan Huang", "Rui Wang", "Yan-Pei Cao", "Li Jiang", "Xiaojuan Qi"]
date: "2026-12-21T19:00:00.000Z"
score: 35
guid: "2612.36781"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.36781.png"
generated: "2026-12-23T19:04:38+05:30"
---

Pretrained video diffusion models provide rich priors over motion and interaction, but low-dimensional, embodiment-specific robot commands lack direct alignment with their visual representations. We introduce Mira-Action, a visual action representation that expresses robot motion as sequences of pixel-aligned canonical coordinate maps (CCMs). Each valid robot pixel stores the normalized coordinates of its corresponding surface point in a fixed reference pose, providing consistent surface encoding across time and views independently of texture and illumination. Mira-Action serves as both a conditioning signal for action-conditioned world modeling and a prediction target for robot action prediction. This formulation supports action recovery from RGB videos and joint prediction of future videos and visual action maps. Predicted maps are converted into executable actions through either a learned neural decoder or an optimization-based solver, with the latter exploiting canonical surface correspondences without additional training. Mira-Action also provides a common visual format for cross-embodiment training, with robot-specific action decoding. Experiments on RoboTwin2.0 demonstrate improved video prediction, action recovery, and policy performance. Real-world manipulation experiments demonstrate robustness to visual distractors and changes in object position. Additional RGB-CCM pretraining experiments further suggest that Mira-Action is scalable.
