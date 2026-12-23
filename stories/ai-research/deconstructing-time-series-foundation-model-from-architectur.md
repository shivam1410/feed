---
title: "Deconstructing Time-Series Foundation Model: From Architecture to Attribution"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.35789"
authors: ["Gerardo Pastrana, Anoushka Vyas, Sina Khoshfetrat Pakazad, Henrik Ohlsson"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2612.35789v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

Recent time series foundation models introduce many design changes simultaneously and are evaluated predominantly on forecasting, which obscures which design components contribute to their performance and on which tasks. This work investigates how the tokenizer, the Transformer block with its position encoding, the attention support across channels, the pretraining objective, and the synthetic data generator affect a simple patch Transformer pretrained under a single recipe. These design components are varied progressively under a fixed compute budget. Each model is evaluated as a zero-shot forecaster and, with its encoder frozen, on classification, anomaly detection, and long horizon forecasting. The results show that the design components that shape the frozen embeddings differ from those that shape zero-shot forecasting. Some convolutional tokenizers and a latent prediction term in the style of I-JEPA improve classification and anomaly detection but increase the zero- shot error, the position encoding mainly affects zero-shot forecasting and depends on the tokenizer, and factored attention across channels and the alternative synthetic generators change the scores only marginally. These findings indicate that the benefit of a design component depends on the task for which the model is used
