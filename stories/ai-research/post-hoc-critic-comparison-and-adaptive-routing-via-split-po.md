---
title: "Post-Hoc Critic Comparison and Adaptive Routing via Split-Point Analysis for Offline Reinforcement Learning"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35248"
authors: ["Zhizhong Zhao, Ke Chen"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2611.35248v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

Critics are central to policy extraction in offline reinforcement learning, especially in IQL-style methods, whose performance is sensitive to the implicit maximization behavior induced by the critic. In this work, we investigate the post-hoc diagnosis of a bank of pretrained critics. Building on the generalized IQL perspective that policy extraction is governed by the critic-induced advantage field, we introduce split-point analysis (SPA) to characterize critic residual structures in terms of selectivity and structural credibility. Using a lightweight neural module built on top of each critic, SPA provides diagnostic signals for critic comparison, ranking, and adaptive state-dependent routing. We further develop a multi-critic aggregation strategy based on this proxy, which integrates seamlessly with existing IQL-style pipelines. Experiments across diverse offline RL tasks show that the proposed proxy provides an effective critic-comparison signal and the aggregation improves downstream policy performance for IQL-style instantiations under a unified protocol.
