---
title: "Less Fusion, Same Action: Revisiting Redundant Connectivity in Mixture-of-Transformer based Robot Policy Models"
category: "Robotics & Engineering"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.37247"
authors: ["Songyao Jin", "Kun Zhou", "Xinyue Wang", "Lukun He", "Jinglin Cao", "Lingjun Mao", "Wenpeng Xu", "Fan Feng", "Biwei Huang"]
date: "2026-11-26T19:00:00.000Z"
score: 38
guid: "2611.37247"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.37247.png"
generated: "2026-12-01T19:03:48+05:30"
---

Mixture-of-Transformers (MoT) robot policies typically maintain dense expert connectivity across network depth, yet it remains unclear how much of this connectivity is actually necessary for downstream adaptation. We conduct a systematic empirical study of expert connectivity redundancy by sparsifying pretrained MoT policies during fine-tuning across multiple architectures and robot manipulation benchmarks. We find that substantial portions of dense expert connectivity can be removed while largely preserving downstream performance, and that different sparse masks with matched budgets achieve similar results, suggesting that no particular subset of expert connections is uniquely indispensable. Motivated by this flexibility, we introduce a structured pruning pattern that concentrates cross-expert connectivity in the early layers of the network. Using early-half fusion as a representative configuration, this design maintains comparable task success while enabling practical deployment simplifications, including truncation of unused conditioning layers and reduction of historical KV-cache storage in autoregressive policies. Deployment measurements further show reductions in loaded parameters, GPU memory, and per-chunk latency. Together, our results suggest that dense expert connectivity in pretrained MoT robot policies is substantially redundant, and that structured pruning provides a simple path toward more efficient deployment without training a new model from scratch.
