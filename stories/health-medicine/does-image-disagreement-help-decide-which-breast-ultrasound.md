---
title: "Does Image Disagreement Help Decide Which Breast Ultrasound Predictions to Defer?"
category: "Health & Medicine"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38027"
authors: ["Bahodir Nazarov, Zineb Gharib, Fatima Zazoul, Luo Chuan"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2611.38027v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Purpose: We test whether disagreement between two breast ultrasound image scores helps rank patient-level errors after accounting for confidence in the average score. Methods: We use 1,875 image records from 1,064 BUS-BRA patient groups, including 811 two-image groups. We compare confidence-only and confidence-plus-disagreement error rankers using patient-disjoint nested splits with logistic regression and histogram gradient boosting. Secondary analyses test frozen cutoffs, held-out scanners, and an alternate feature set generated from the public archive. Results: Adding disagreement changed area under the generalized risk-coverage curve by -0.011 percentage points with logistic regression (paired patient-bootstrap 95% interval [-0.056, 0.033]) and by -0.045 points with gradient boosting ([-0.131, 0.038]). With a confidence-only cutoff set to retain at least 90% of separate calibration patients, the logistic model retained 90.6% of test patients overall, including 83.4% of malignant and 94.1% of benign cases. The benign-minus-malignant coverage gap was 10.7 points (95% interval [6.1, 15.5]). Conclusion: The incremental benefit of absolute score disagreement was uncertain in this cohort. The frozen cutoff retained fewer malignant cases proportionally, supporting diagnosis-specific reporting alongside overall coverage. Analysis code and aggregate results are maintained in the private GitHub repository at https://github.com/naazzarov/BUS-BRA-Granular-Computing-Personal/tree/research/patient-deferral/research/patient_deferral
