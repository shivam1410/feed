---
title: "CONTRA-KD: Continuous Trajectory Alignment for Knowledge Distillation"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38488"
authors: ["Dat Dao, Bach Phan, Linh Ngo Van, Duc Anh Nguyen, Thanh Hong Nguyen"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2612.38488v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

While Knowledge Distillation (KD) enables efficient compression of LLMs, current methods focus on matching discrete layer outputs, which fails to capture the continuous, dynamic nature of feature evolution within these models. We propose CONTRA-KD, a new paradigm for KD that reframes the process through continuous-time dynamics and the ordinary differential equations (ODE)-based nature of LLMs. We first learn a student-to-teacher correction flow in feature space using Rectified Flow, which provides a geometrically simple and stable transport path between intermediate representations. We then introduce a curriculum-based distillation strategy that guides the student to progressively follow this flow, targeting dynamic intermediate targets throughout the training process. This design enables the student to align not only with the teacher's representations but also with its underlying feature dynamics, while remaining orthogonal and complementary to standard output-level distillation objectives. Extensive experiments across multiple teacher-student pairs and instruction-following benchmarks demonstrate that CONTRA-KD consistently improves distillation performance and training stability over strong baselines.
