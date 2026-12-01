---
title: "GLED-Bench: A Unified Benchmark for Graph-Level Anomalous Event Detection on Dynamic Graphs"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38087"
authors: ["Suchang Yang, Hongtao Yu, Ruiyang Huang, Ran Li, Junzheng Li"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 22
guid: "oai:arXiv.org:2611.38087v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Graph-level anomalous event detection on dynamic graphs is the task of deciding, at each time step of a discrete-time dynamic graph (DTDG), whether the whole snapshot deviates from the routine dynamics of the sequence. The task serves applications from cybersecurity to disaster response, yet it lacks a dedicated benchmark. Existing temporal graph benchmarks target link and node property prediction, dynamic graph anomaly detection benchmarks score individual nodes or edges, and graph-level anomaly detection benchmarks remain static or rely on injected anomalies, so natively labeled event data and a common protocol for this task are missing. We present GLED-Bench, to our knowledge the first step-wise benchmark for the task on DTDGs with native per-step labels. It assembles seven real-world event datasets from four domains, a statistical rule that tags each dataset as stationary, drifting, or periodic by its event process, a causal evaluation protocol with temporal splits and validation-only model selection, and twelve baseline methods in four categories. The evaluation shows that no method or temporal-modeling choice dominates, as the best-performing method changes from dataset to dataset and the best-performing method category differs across regimes on the sequences studied. GLED-Bench provides a common ground for evaluating detectors of graph-level anomalous events.
