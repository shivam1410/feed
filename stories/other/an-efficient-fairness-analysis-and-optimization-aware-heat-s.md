---
title: "An Efficient Fairness Analysis and Optimization-Aware Heat Stress Risk Forecasting System Using RSDML and EST-SATRON"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.29857"
authors: ["Riddhi Tikoo"]
date: "Mon, 21 Dec 2026 00:00:00 -0500"
score: ""
guid: "oai:arXiv.org:2612.29857v1"
image: ""
generated: "2026-12-22T15:39:23+05:30"
---

A physiological condition that occurs when the body can't efficiently regulate its temperature under excessive heat exposure is Heat stress; thus, its early prediction is essential. Yet, existing works didn't investigate whether the model's performance differed among children and adults, athletes and non-athletes, or individuals with varying BMI and fitness levels, causing biased risk predictions. Thus, this paper proposes a fairness analysis and optimization-aware Heat Stress Risk Forecasting (HSRF) system using Reinforcement State Diversity Maximization Learning (RSDML) and Echo State Temporal-Self-Attention Transfer-based Reservoir Optimized Network (EST-SATRON). Firstly, the heat stress data is collected, followed by pre-processing and feature extraction. Next, an OILGAT-based feature-interaction graph is constructed. Afterward, from the constructed graph, the graph attributes are extracted. Next, the extracted features from pre-processed data and the graph are provided as input to both hidden dynamic analysis using HSMEMM and demographic group formation using FCM. Subsequently, by using WSM, a PVI is computed from the grouped demographic data, followed by heat stress risk labelling using Fuzzy Rule (FR). Next, concerning the grouped demographic data, analyzed hidden dynamics outcomes, the computed PVI, and labelled data, the HSRF is performed using EST-SATRON, followed by explainability using SHADCP. Also, fairness analysis and optimization using RSDML is done appropriately. Lastly, cross-validation and testing are performed to evaluate model generalization and performance on unseen data. Thus, the proposed model forecasts heat stress risks with a lower MSE of 0.02107, surpassing existing models.
