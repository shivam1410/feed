---
title: "SpeedForce: Hardware-Aligned Message Passing for Neural Network Interatomic Potentials"
category: "Chemistry & Materials"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.04770"
authors: ["Matthew Raffel, Alex Mote, Aaron Goyal, Lizhong Chen"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2612.04770v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

We introduce SpeedForce, a highly efficient neural network interatomic potential (NNIP) for molecular dynamics that is up to $72.7\times$ faster at calculating energies and atomic forces than leading NNIPs, with comparable or better accuracy. Molecular dynamics is widely used in chemistry, materials science, and biophysics. Its repeated evaluation of energies and forces makes per-evaluation cost critical. In NNIPs, this cost is dominated by message passing, which often generates large intermediate per-edge tensors. Writing and rereading these tensors in global memory for aggregation can create a major memory bottleneck. SpeedForce addresses this bottleneck by reducing global memory traffic during message passing and differentiation. Its message-passing block performs dense feature projections once per atom, requiring only simple pairwise operations per message. Messages can then be accumulated directly in on-chip registers, avoiding intermediate message storage in global memory. On a single NVIDIA H100 GPU, SpeedForce achieves up to two orders of magnitude speedup and is able to handle a 412,776-atom system, $8.8\times$ the largest system supported by any baseline. With only 0.94M parameters, it matches or outperforms the best baselines in energy and force prediction across the evaluated Defective Bilayer Graphene, Formate Decomposition, and Zeolite datasets. Together, these improvements enable molecular dynamics simulations at previously impractical system sizes and timescales.
