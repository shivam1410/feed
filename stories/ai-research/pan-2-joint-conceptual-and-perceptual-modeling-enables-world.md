---
title: "PAN 2: Joint Conceptual and Perceptual Modeling Enables World Simulation and Simulative Reasoning"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38268"
authors: ["PAN Team, Jiuhai Chen, Mingkai Deng, Zeyu Feng, Yi Gu, Matt Gwilliam, Guangyi Liu, Hongyi Xu, Zhiyang Xu, Ben Caffee, Xin Gao, Yingqing Guo, Ligong Han, Guowei He, Yiyan Hu, Mingjia Huo, Jeff Lai, Xuezhi Liang, Tingting Liao, William Lin, Zihan Liu, Kartik Patwari, Phu Pham, Mohammad Areeb Qazi, Junda Su, Prateksha Udhayanan, Dequan Yang, Tianle Yu, Yuheng Zha, Zhengzhong Liu, Eric P. Xing"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 42
guid: "oai:arXiv.org:2611.38268v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Physical intelligence, the understanding of the physical world necessary for acting within it, requires a model grounded in an "Aristotelian" world of observable consequences, rather than only a "Platonic" world of abstract representations. Such a world model must simulate how actions change the world by reasoning about conceptual (e.g., what happens) and perceptual information (e.g., what it looks like) to produce predictions that can be checked against observations, letting an agent reason about the outcomes of its choices before acting. We build PAN 2, an open-source world model for these requirements, by combining a pretrained large language model (LLM), which predicts the next conceptual state as a structured, time-grounded description, with a latent diffusion model (LDM) we pretrain from scratch on large-scale visual data to predict the corresponding perceptual state, within a generative latent prediction (GLP) architecture. We examine six dimensions of physical intelligence (6D-PI) that faithful simulation requires, from physical consistency to viewpoint invariance, and the simulation of multi-step plans, checking every step. PAN 2 scores 84.5% on 6D-PI, exceeding or competitive with leading open-weight and proprietary baselines, and achieves the highest full-plan completion (34.0%, with 75.1% step completion). Full-plan completion follows a compounding curve that predicts rapid growth as per-step reliability improves. Both LLM-based conceptual and LDM-based perceptual reasoning prove essential: without either, full-plan completion drops to 0% and step completion collapses. PAN 2 also simulates conditions absent from its training data, enabling counterfactual reasoning, and supports agents that learn from simulated interaction. These findings point towards general-purpose world simulators that learn faithful, actionable physical reasoning from observed data and interaction.
