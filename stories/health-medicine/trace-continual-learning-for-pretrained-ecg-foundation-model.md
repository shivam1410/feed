---
title: "TRACE: Continual Learning for Pretrained ECG Foundation Models"
category: "Health & Medicine"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.05106"
authors: ["Wenhao Zhao, Kanglei Zhou, Yuyang Miao, Liyuan Wang"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.05106v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

Electrocardiogram (ECG) foundation models have shown strong transferability, yet real clinical deployment requires continual learning (CL) of evolving diagnostic labels, patient populations, and acquisition conditions. In this work, we study replay-free multi-label CL for pretrained ECG foundation models, where new diagnoses arrive sequentially and historical ECG records cannot be stored. Our analysis shows that this setting differs from classical vision-oriented pretrained CL: task-level prompts are too coarse for highly similar ECG diagnoses, frozen analytic classifiers provide stable but incomplete boundaries, and representation drift disrupts fine-grained waveform discrimination. Motivated by these findings, we propose Task-invariant Representation Augmentation for Continual ECG Diagnosis (TRACE). TRACE enriches frozen foundation representations with clinical morphology and lead-resolved multiscale waveform priors while maintaining a shared feature space throughout the task stream. It further introduces two analytic operating-point strategies: rank-preserving target-balanced regression for default decisions and label-wise operating-point refinement for final multi-label predictions. Experiments on a variety of ECG benchmarks and pretrained backbones show that TRACE consistently improves Macro-AUC and multi-label decision quality over representative CL baselines (e.g., improving Macro-AUC by 6.09-8.28 points on HuBERT-ECG).
