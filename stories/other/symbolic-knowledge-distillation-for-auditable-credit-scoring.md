---
title: "Symbolic Knowledge Distillation for Auditable Credit Scoring at GXS Bank"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.05081"
authors: ["Yihang Zhang, Arif Nurhidayat, Tianhui Tan, Xifeng Ruan, Haojin Zhai, Geraldine Wong, Ke-Wei Huang"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 15
guid: "oai:arXiv.org:2612.05081v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

Financial institutions face a trade-off between predictive performance and transparency in credit scoring. Black-box models can learn complex patterns from diverse underwriting data, but banks also need scoring logic that can be inspected, reproduced, and integrated into existing decision systems. Working with GXS Bank, a Singapore digital bank, we developed TRACE-SR (TRansparent, Auditable Credit Equations via Symbolic Regression) for thin-file, self-employed applicants. The pipeline trains a high-capacity teacher and distills its predictions into compact equations through symbolic regression. Domain experts guide feature selection and review candidates under constraints on complexity, temporal stability, and the direction of selected feature effects. Governed selection produced a compact 14-term equation with an out-of-time AUC of 0.769, compared with 0.801 for the teacher. During a four-month pilot in the bank's production environment, the selected model scored incoming applications without affecting credit decisions. It met all reported prespecified checks for coverage, latency, score reproducibility, and score stability, and produced term-contribution records for the bank's reason-code mapping. These results establish the pipeline's operational feasibility within the bank's constraints; mature-outcome validation and approval gates now define the path to decision use.
