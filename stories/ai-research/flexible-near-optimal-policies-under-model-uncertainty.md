---
title: "Flexible Near Optimal Policies under Model Uncertainty"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38300"
authors: ["Zequn Hareton Song, Wesley Marrero"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 18
guid: "oai:arXiv.org:2611.38300v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Decision support systems can accommodate human preferences by recommending several high-performing alternatives at each decision epoch. Repeated choices among these alternatives can reduce performance as small losses accumulate, especially under model uncertainty. To address this challenge, we develop an approach to obtain near-optimal set-valued policies for Markov decision processes with uncertain rewards and transition probabilities. We aim to retain as many actions as possible in the set-valued policy while limiting performance loss across a set of plausible models. This loss is the difference between the optimal expected cumulative reward and that achieved by choosing from the near-optimal recommended sets under the same model, regardless of how actions are selected over time. For rectangular uncertainty, we give an exact verification formulation and establish NP-hardness of finding violations and maximizing flexibility. We derive loss bounds for constructing set-valued policies. For continuous model families, we compare action values under shared uncertain parameters and account for the loss from potential subsequent choices. Controlled experiments on synthetic interval models compare the flexibility of the resulting policies with exact solutions. A separate hypertension case study evaluates personalized models for a large patient population with uncertain future blood pressure and cholesterol. Among approximately 32.0 million adults with multiple admissible treatments, we certify alternatives for 93.6% at a loss limit of 0.03 quality-adjusted life-years (QALYs). Within certified sets, worst-performing policies lose a survey-weighted mean of 0.0067 QALYs relative to the unrestricted nominal optimum. This approach could help clinical decision support offer treatment choices within an explicit loss limit.
