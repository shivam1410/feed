---
title: "RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents"
category: "Robotics & Engineering"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.02012"
authors: ["Kaining Ying", "Lihong Lin", "Haonan Han", "Zhiquan Wu", "Junyan He", "Chen Xin", "Guanglu Wan", "Jie Hu", "Henghui Ding"]
date: "2026-11-30T19:00:00.000Z"
score: 38
guid: "2612.02012"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.02012.png"
generated: "2026-12-02T22:38:48+05:30"
---

Evaluating robot-use agents on long-horizon tasks requires diverse physical environments with verifiable solutions and outcomes. We introduce RoboEscape, a framework for generating verifiable escape rooms for robot-use agents. To escape, an agent must explore rooms, discover and combine clues, operate physical mechanisms, and avoid irreversible mistakes. RoboEscape generates candidate levels by composing reusable mechanisms and validates them through symbolic planning and physical execution in Isaac Sim. The symbolic representation also enables automatic progress measurement and failure analysis. We evaluate 11 models over 560 scored attempts, with all models tested on 20 single-room levels and four on the full set of 100 levels across five difficulty tiers. The best observed escape rates are 60% on single-room levels and 18.8% on multi-room levels, revealing substantial challenges in long-horizon reasoning and physical interaction.
