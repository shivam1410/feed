---
title: "ENIGMA: Equivalent but Non-Isomorphic Computational Graphs for Model Training Acceleration -- LLM-Guided Optimization of Step Time, Peak Memory, and Numerical Error"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38482"
authors: ["Zheng Li, Jerry Cheng, Huanying Helen Gu"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2612.38482v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

The growing hardware demands of large models have made training increasingly inaccessible to universities and small research institutions. How much of this computational cost is intrinsic to the model, and how much depends on how we compute it? We formulate the entire training process, including forward computation, loss evaluation, backpropagation, and optimization, as a unified state transition. The same mathematical state transition can be realized through numerous equivalent but non-isomorphic computation graphs. We propose ten claims to guide large language models in discovering such graphs for faster computation, lower memory consumption, and higher numerical accuracy. Across six model families on one RTX A6000, the rewritten updates achieved a median $1.408\times$ speedup over compiled baselines in 83 timed comparisons. Two further workloads fit only after rewriting. We plan to release the implementations at https://huggingface.co/UniversalAlgorithmic/ENIGMA
