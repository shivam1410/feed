---
title: "Selective Capability Removal in Open-Weight Models"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38283"
authors: ["Drew Proud, Nick Fram"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 38
guid: "oai:arXiv.org:2611.38283v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

We tested whether existing post-hoc unlearning and parameter-localization methods can selectively remove a capability from an open-weight model, withstand fine-tuning and abliteration attacks, and leave neighboring skills intact. Across benign-proxy experiments on factual recall and code execution in public models (67M to 8B parameters), none of them did. Four failure modes recurred. First, models that refused direct questions or lost completion-ranking accuracy still identified true answers under candidate-ranking or Yes/No queries. Second, broad multi-layer edits on Perl programming hit sharp execution cliffs that prevented reliable early stopping, while gradual single-layer edits recovered at least half of their lost performance from 8 fine-tuning examples. Third, casting fp32 training states to bf16 erased gentle unlearning and recovery updates alike, so training-precision reads and weight diffs misrepresented deployed behavior. Fourth, four weight- and feature-localization methods (VPD, tPD, PISCES, and entity-token embedding resets) failed to beat untargeted baselines or stayed inconclusive against random-site controls. Post-hoc unlearning cannot carry an open-weight safety case on its own today.
