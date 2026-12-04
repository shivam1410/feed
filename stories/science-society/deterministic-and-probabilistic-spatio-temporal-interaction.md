---
title: "Deterministic and Probabilistic Spatio-Temporal Interaction Order Prediction from Human Mobility"
category: "Science & Society"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.04908"
authors: ["Jing Li, Abed Matinpour, Manos Papagelis"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2612.04908v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

Forecasting future interactions among moving agents--who meets whom, where, when, for how long, and in what order--supports epidemic modeling, crowd management, and urban planning. Existing mobility forecasting methods mainly model individual trajectories, while temporal link prediction often omits locations and durations. Moreover, mobility uncertainty allows multiple plausible interaction sequences from the same observations. We study Spatio-Temporal Interaction Order Prediction (ST-IOP) in deterministic and probabilistic settings. For deterministic ST-IOP, we propose InteractDiff, an event-level discrete diffusion framework forecasting location transitions and dwell durations, and deriving interactions and their temporal order from spatio-temporal overlap. For probabilistic ST-IOP, we introduce InteractDiff++, an inference-time extension retaining reachability-constrained mobility paths per agent and sampling joint scenarios to estimate interaction-occurrence and conditional ordering probabilities without retraining. Across three simulated and two real-world datasets, InteractDiff outperforms strong trajectory baselines in trajectory accuracy by ~30%, interaction F1 by up to ~40.5%, and Kendall's tau by ~16% on simulated benchmarks, and leads across metrics on both real-world datasets. Ablation and sensitivity analyses validate key model components and examine the effects of temporal and spatial configurations. Held-out-agent experiments demonstrate generalization. Furthermore, InteractDiff++ preserves trajectory coverage while capturing alternative futures, recovering ~90% of ground-truth interactions across sampled scenarios and estimating occurrence and ordering probabilities.
