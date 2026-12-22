---
title: "Quantum-Inspired Contrastive Mixture-of-Experts for Continuous Control"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.29460"
authors: ["Xinghao Niu"]
date: "Mon, 21 Dec 2026 00:00:00 -0500"
score: ""
guid: "oai:arXiv.org:2612.29460v1"
image: ""
generated: "2026-12-22T15:39:23+05:30"
---

Mixture-of-Experts (MoE) architectures have been empirically demonstrated to be an effective paradigm for scaling up deep neural network parameters in LLMs. But these gating mechanisms frequently suffer from expert collapse, redundant representations for continuous control tasks under non-stationary environments. Drawing inspiration from quantum mechanics, this work proposes the quantum-inspired Contrastive Mixture-of-Experts (CMoE) with a novel spectral routing mechanism driven by the eigenvalues of a learnable gating density matrix. Experts of CMoE are partitioned into positive and negative functional components. To regulate expert training and guarantee computation stability, a three-component learning objective is further proposed: (i) a common task-specific prediction loss, (ii) constraint enforcing orthogonality between positive and negative experts, and (iii) a novel contrastive spectral entropy derived from von Neumann entropy and quantum relative entropy. CMoE is further empirically evaluated by integrating it into the Soft Actor-Critic (SAC) algorithm to replace policy and value networks on challenging continuous control benchmarks of Gymnasium MuJoCo. Extensive experimental evaluations demonstrate that CMoE achieves stable parameter scaling and significantly enhance performance robustness in the presence of environment non-stationarity.
