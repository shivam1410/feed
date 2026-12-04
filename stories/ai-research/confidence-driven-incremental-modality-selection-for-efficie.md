---
title: "Confidence-Driven Incremental Modality Selection for Efficient Inference with Large Multimodal Models"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.04662"
authors: ["Md Ibrahim Ibne Alam, Parikshit Ram, Koushik Kar, Horst Samulowitz"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.04662v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

The performance of Large Multimodal Models (LMMs) remains inconsistent across data domains and model architectures, with no single model demonstrating clear superiority. Furthermore, the integration of modality-specific encoders (e.g., vision encoders) makes transformer-based multimodal models computationally expensive and prone to high inference latency. Interestingly, many LMMs exhibit strong performance even when operating solely on textual inputs, particularly in tasks where text carries substantial information. Motivated by this observation, we propose a cost-aware, incremental modality selection framework that adaptively determines when to incorporate higher-cost modalities. The approach begins with a low-cost input (text) and adds the costlier modality (the image) only when necessary. Central to our method is the use of model-derived next-token probabilities to assess prediction confidence: if the model is sufficiently confident using text alone, the prediction is accepted; otherwise, the image is incorporated to refine it. Across six classification datasets and five LMMs, a threshold learned from training data improves balanced accuracy over text+image input by 3.0% on average while reducing inference cost by 26.3%, with gains concentrated in datasets where the image adds little or hurts; in the remaining cases, the method falls back to using both modalities.
