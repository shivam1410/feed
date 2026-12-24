---
title: "AveViM: Multi-View Virtual Logit Matching for Out-of-Distribution Detection in Uranium Ore Concentrate Analysis"
category: "Chemistry & Materials"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.38049"
authors: ["Jakob Johnson, Tolga Tasdizen"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.38049v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Deep learning classifiers can identify the processing history of uranium ore concentrates from scanning electron microscopy (SEM) images with high accuracy, but in nuclear forensics a confident prediction is only useful if the model can recognize when a sample falls outside its experience, and morphological shifts typical of nuclear materials make this detection especially difficult. We apply Virtual-logit Matching (ViM), which combines class-specific logit information with feature-space deviations from the principal subspace of in-distribution data, to models trained to identify five $\mathrm{U}_{3}\mathrm{O}_{8}$ precipitation routes. Evaluated on nuclear materials specific benchmarks spanning near-, moderate, and far-OOD shifts, ViM outperforms the prior k-NN density estimation approach across all dataset groups. We also introduce AveViM, a multi-view extension that aggregates virtual logits across multiple SEM magnifications of the same sample. On the hardest near-OOD shifts, AveViM raises AUROC to 95.0, compared with 91.6 for single-view ViM and 84.9 for k-NN. These results show that pairing class-boundary awareness with subspace-based feature analysis yields more reliable OOD detection, a key step toward trustworthy machine learning in nuclear forensics.
