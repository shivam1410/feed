---
title: "WISER-RL: A Wake-Sleep Learning Mechanism for Robot Reinforcement Learning from One Demonstration"
category: "Robotics & Engineering"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.34043"
authors: ["Kwunhang Wong", "Yang Bai", "Qingyang Bao", "Liudi Yang", "Chenzhi Liu", "Jiehong Lin", "Wei Huang", "Lin Li", "Ziyuan Liu", "Yujie Yang", "Gitta Kutyniok", "Zhongrui Wang", "Xiaojuan Qi"]
date: "2026-11-24T19:00:00.000Z"
score: 30
guid: "2611.34043"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.34043.png"
generated: "2026-11-30T19:04:20+05:30"
---

A robot learning from one human demonstration may rarely succeed on its own, leaving reinforcement learning (RL) with little reward feedback. We introduce WISER-RL ({W}ake--sleep policy improvement loop, {I}mitation, and {S}elective {E}xperience {R}eplay), a composite reinforcement learning framework that turns assisted practice into autonomous control. During wake, GPTDAgger monitors disagreement among actions sampled by a diffusion policy. When disagreement crosses a threshold, a frozen GPT controller uses retrieved experience to continue the episode. During sleep, Conflict-Aware Experience Reweighting (CAER) compares visually matched successful trajectories and downweights conflicting action windows with more steps remaining to success. The policy imitates the reweighted successes and learns from both successes and failures through offline advantage-guided RL before collecting the next round. After final online PPO refinement, the autonomous policy succeeded in 100% evaluations on each of six LIBERO tasks and 100% trials on each of two real-robot tasks.
