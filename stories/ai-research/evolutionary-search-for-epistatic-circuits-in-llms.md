---
title: "Evolutionary Search for Epistatic Circuits in LLMs"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.35760"
authors: ["Aviral Chawla, Giorgio Boccarella, Juniper Lovato"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 65
guid: "oai:arXiv.org:2612.35760v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

We show that simple evolutionary search is an effective tool for discovering sparse, faithful circuits in language models. Attribution-based circuit discovery scores each edge while the model is largely intact, then assembles a circuit from the highest-scoring edges. However, an edge's importance can change substantially once other edges are removed. Such interactions call for evaluating each circuit as a whole, yet the space of candidate subgraphs is too vast to search exhaustively. We find that exhaustive search is unnecessary: the circuit fitness landscape is structured enough for local search to succeed. Our method, attribution-guided evolutionary search (AES), refines attribution-derived circuits under a fixed edge budget through simple edge swaps, or mutations. Across all nine model-task pairs we test from the Mechanistic Interpretability Benchmark (MIB), AES achieves the lowest circuit-model distance (CMD) of the compared methods, tied with EAP-IG in three, while remaining robust to unseen prompt templates and name orderings. On indirect object identification (IOI) in Qwen-2.5, AES raises held-out faithfulness from 0.33 to 0.83 while retaining only 0.1% of the model's edges, and independent runs uncover distinct, comparably faithful circuits. Using this circuit as a case study, we find two things. First, mutations are epistatic: a swap that improves a circuit late in search can worsen it at the start, so scoring edges in isolation can mislead. Second, independent attribution-derived circuits lie on a slope leading to a common basin of high faithfulness, where diverse solutions are linked by near-neutral paths. These results provide an evolutionary framework for understanding how faithful circuits are organized within a model.
