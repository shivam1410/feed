---
title: "UAVCAN-Graph: Temporal Graph Construction and Residual GNN for Multi-Class Attack Detection in UAV Systems"
category: "Cyber Security"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.37963"
authors: ["Md Farhan Shahriyar, Muhammad Naeem Tabassam, Shujahat Anwar, Muhammad Shahroz Khalid, S M Shahriar Rahman"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2611.37963v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Unmanned Aerial Vehicles (UAVs) rely on Controller Area Network (CAN) bus communication governed by the UAVCAN protocol for real-time data exchange between onboard components. This commu nication channel remains vulnerable to cyber attacks including flood ing, fuzzy injection and replay attacks. Existing intrusion detection ap proaches predominantly employ binary classification that fails to distin guish among specific attack types. In this paper we propose UAVCAN GRAPH, a graph-based intrusion detection framework that transforms temporal CAN bus traffic into communication graphs using a sliding win dow approach. Each graph encodes node-level features derived from inter arrival time statistics, payload entropy, UAVCAN transfer ID continuity and PageRank centrality. A Residual GraphSAGE architecture with skip connections processes these graphs through four message-passing layers followed by dual pooling for graph-level classification into four classes: Normal, Flooding, Fuzzy and Replay. We employ Focal Loss to handle class imbalance and augment underrepresented attack categories through dense temporal windowing. Evaluation on the HCRL UAVCAN Attack Dataset comprising 10 attack scenarios demonstrates that UAVCAN GRAPH achieves a macro-averaged ROC-AUC of 0.9954 with strong separation across all four attack categories. The t-SNE visualization of learned graph embeddings confirms distinct clustering of attack types in the latent space.
