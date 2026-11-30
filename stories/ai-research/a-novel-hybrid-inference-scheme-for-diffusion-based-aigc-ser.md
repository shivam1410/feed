---
title: "A Novel Hybrid Inference Scheme for Diffusion-Based AIGC Services in MEC Networks"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35010"
authors: ["Xinyi Zhuang, Jiaqi Wu, Yuan Luo, Ming Tang, Huaizhe Liu, Hongjia Wu, Lin Gao, Qinyu Zhang"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2611.35010v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

AI-Generated Content (AIGC) powered by Generative Diffusion Models (GDMs) is transforming content creation and driving significant advancements across various fields. With the advancement of Mobile Edge Computing (MEC) and model compression techniques, GDMs are increasingly being deployed on Edge Servers (ESs) and User Equipment (UEs), offering more adaptive and flexible AIGC services. In the MEC scenario, however, designing an efficient inference scheme remains a significant challenge, due to the diverse intentions of users, as well as the resource limitations of ESs and UEs. In this work, we propose a novel Hybrid Inference Scheme (HIS) for MEC-enabled AIGC services, consisting of two phases: (i) a common inference phase that generates shared intermediate results for users with similar intentions using public prompts derived from their provided personal prompts, and (ii) a personalized inference phase that generates final results (contents) for each individual user based on their personal prompts. To quantitatively measure the service quality of the HIS, we derive a novel Hybrid Inference Quality Metric (HIQM) through real-world data, which measures the semantic alignment of generated content across varying semantic similarities and common inference steps. Building upon this metric, we formulate a joint optimization problem that integrates user clustering, model inferencing, and resource allocation, aiming to optimize service quality, delay, and energy consumption jointly. We further propose a semantic-based user clustering approach, and an integrated deep reinforcement learning and optimization approach for model inferencing and resource allocation. Simulation results demonstrate that our approach significantly outperforms existing benchmarks, achieving performance improvements ranging from 36.8% to 94.3%.
