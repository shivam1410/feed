---
title: "Quantum Kernel Based Classification for Quishing Detection: A Comparative Study of QKNN and QSVM"
category: "Cyber Security"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.37964"
authors: ["Md Farhan Shahriyar"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 28
guid: "oai:arXiv.org:2611.37964v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Quishing , QR code based phishing poses a rapidly grow ing threat in modern cybersecurity yet its automated detection via ma chine learning remains underexplored. This paper presents a compre hensive empirical evaluation of Quantum K-Nearest Neighbors (QKNN) and Quantum Support Vector Machines (QSVM/QKSVM) for binary classification of benign versus malicious QR code images. Implemented using PennyLane on a balanced dataset of QR code images, we system atically compare four quantum kernel variants Angle Embedding, ZZ Feature Map, IQP Embedding, and Amplitude-Entangling against clas sical SVM baselines with linear, RBF and polynomial kernels. Addition ally, we evaluate Hybrid Quantum-Classical Neural Networks (HQCNN) in which quantum layers replace classical processing blocks and further examine Quantum-Classical skip-connection architectures. Experiments employ three fold and five fold stratified cross validation protocols. Re sults demonstrate that the trainable quantum fidelity kernel employed in QKNN achieves a superior AUC of 0.7601 versus the classical KNN AUC of 0.7449 at K=15 consistently outperforming classical counterparts in ranking quality. A detailed methodology diagram and ablation studies on quantum circuit depth and PCA dimensionality are also provided contributing a reproducible framework for quantum machine learning in cybersecurity applications.
