---
title: "Multitask Adaptation of World Model with Capabilities Retention"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38492"
authors: ["Zeyu Shen, Zheyuan Zhang, Yifan Yin, Jennie Si"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 28
guid: "oai:arXiv.org:2611.38492v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Recent advances in world modeling have enabled generalist agents to learn diverse tasks across embodiments within a single model, suggesting a path toward foundation models for continuous control. However, joint training on all desired tasks is not always feasible, as limited resources constrain access to collected data and simulation environments at a given time. An important goal is therefore to adapt trained multitask agents to newly accessible tasks while retaining their existing capabilities. We propose MACR, short for Multitask world model Adaptation with Capability Retention, a framework for adapting a pretrained multitask world model to multiple continuous control tasks simultaneously. Given a short probing trajectory, our framework retrieves a task-relevant dynamics representation from the trained world model to initialize adaptation, enabling the agent to learn multiple new tasks efficiently. We adapt world-model weights by jointly optimizing for new-task learning and capability retention. A factorized parameterization expresses the adapted weights as existing or newly learned combinations of fixed pretrained bases, while comprehensive component-wise distillation uses stored exemplars to regularize the model's functional behavior when conditioned on previously learned tasks. Experiments across diverse continuous control tasks show that our approach learns new tasks while retaining performance on previously learned tasks and outperforms a range of existing baselines. These results support MACR as a promising approach to broadening the capabilities of a multitask world model.
