---
title: "StruggleTab: A Challenging Benchmark for Tabular Synthesis Models"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00511"
authors: ["Sonia Cromp, Satya Sai Srinath Namburi GNVV, Garv Pundir, Frederic Sala"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2612.00511v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

While recent tabular synthesis models have achieved remarkable performance, the standard framework for evaluating these models has remained too simple. In fact, the use of overly sanitized evaluation datasets has created a misleading appearance that synthetic tabular data is nearly at parity with real-world data. This misguided impression quickly falls apart when models are evaluated on more challenging datasets. We introduce the StruggleTab benchmark, comprising seven datasets containing three challenging characteristics common in real-world data: (1) text, (2) feature imbalance and (3) strict invariants. Our audit of 5 leading tabular synthesis models (TabDLM, Tabby, TabDiff, ICL, CTGANP) on StruggleTab evaluation metrics reveals many failure modes including high dimensionality, sequence lengths and more. Concerning results include easy distinguishability from non-synthetics (average 87% score on C2ST) and all 5 models receiving a negative $R^2$ score in the standard downstream utility metric (Machine Learning Efficacy) on the financial Limit Order Book task. StruggleTab raises the empirical standards for tabular synthesis, highlighting the need for architectures compatible with real-world heterogeneity.
