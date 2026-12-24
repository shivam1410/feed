---
title: "Anomaly Detection in Industrial Settings: Are Autoencoders Still Enough?"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38447"
authors: ["Dennis Rotondi, Leonardo Lavalle"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2612.38447v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Anomaly detection is a rapidly growing field, and Autoencoders have become a widely adopted method for identifying anomalous samples through the use of a threshold on the reconstruction error. In this study, we introduce a novel extension of Convolutional Autoencoders to address the challenge of handling datasets with multiple categories, such as the MVTec AD dataset containing industrial products. Previous solutions for this benchmark have utilized separate models for different sub-categories, like objects and textures. Our approach instead utilizes a single model, trained on all classes simultaneously, with the incorporation of denoising and contractive strategies to improve anomaly detection performance. Additionally, a classification module is integrated on the latent space to determine the optimal threshold for each class, resulting in a significant improvement of over 1.5 times compared to the baseline model.
