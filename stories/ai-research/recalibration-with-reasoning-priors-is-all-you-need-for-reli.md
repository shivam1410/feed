---
title: "Recalibration with Reasoning Priors is all you need for reliable Time-Series Anomaly Detection"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35009"
authors: ["Ashish Mishra, Tarun Kumar, Satish Kumar Mopur, Suparna Bhattacharya, Martin Foltin"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2611.35009v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

Time-series anomaly detection is increasingly evaluated under event- and range-aware protocols, yet most detectors---from classical statistical methods to deep models and recent time-series foundation models (TSFMs)---still share a common failure mode: their anomaly scores are often miscalibrated, sensitive to shifts (e.g., missingness, regime changes), and provide little actionable explanation. As a result, detected peaks may not align with true onsets, long events fragment into spikes, and operators lack root-cause cues. We introduce \textbf{Reasoning-Augmented Anomaly Scoring} (\textsc{RAAS}), a lightweight plug-in layer that \emph{calibrates} the output of any base detector via structured reasoning. \textsc{RAAS} extracts compact evidence signals (change-points, derivative spikes, variance/slope jumps, spectral drift), generates a small set of mechanistic hypotheses (shift, spike, variance burst, trend change, seasonal drift, missingness burst), and uses a compact LLM-based reranker to score hypothesis--evidence consistency. The top hypotheses induce an interpretable reasoning score curve which is fused with the base score, yielding event-consistent alarms and explicit explanations (type, onset, root variables, evidence IDs). On \textsc{TSB-AD} in both multivariate and univariate settings, \textsc{RAAS} improves VUS-PR across diverse detector families, including zero-shot TSFMs, with an average gain of \textbf{+31.9\%} in multivariate VUS-PR (0.177$\rightarrow$0.234) while adding minimal overhead. These results indicate that \textbf{structured reasoning is a missing layer between raw anomaly scores and robust, explainable anomaly decisions.
