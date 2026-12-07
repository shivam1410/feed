---
title: "BennuFork: Scaling Agent Forks at Development Time for LLM-Free Robot Policies"
category: "Robotics & Engineering"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.07080"
authors: ["Zheng Sun", "Ge Wang", "Mingkai Jia", "Ziyue Zhu", "Rui Zhang", "Qiang He", "Zhiqi Xiao", "Yi Zhong", "Quanxing Pan", "Ye Tian", "Lin Shao"]
date: "2026-12-03T19:00:00.000Z"
score: 50
guid: "2612.07080"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.07080.png"
generated: "2026-12-07T19:23:50+05:30"
---

Coding agents wrote the robot controllers, not a model at runtime. The team forked fresh agent sessions when progress stalled, and kept a change only if it passed a pre-set paired test. Over twelve rounds, 147 sprouts ran and 31 were grafted. The frozen result, BennuFork, makes no LLM or VLM calls. It hit 86.4 with an 81.0% success rate across 54 task variants, beating the best official entry at 74.2. It also runs on a real dual-arm robot. Why it matters: strong manipulation without per-step model costs.
