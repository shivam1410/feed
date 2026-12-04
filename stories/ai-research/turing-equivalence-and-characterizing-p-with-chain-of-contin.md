---
title: "Turing Equivalence and Characterizing P with Chain of Continuous Thought Softmax Transformers"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.05083"
authors: ["Peng Yin, Xiao-Shan Gao"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.05083v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

Language models typically produce a chain of thought by generating one token at a time. Chain of Continuous Thought (Coconut) is a latent reasoning architecture that carries out intermediate reasoning steps in a continuous hidden space. It feeds the entire final-layer hidden vector at each step directly into the next step, allowing the model to store and update intermediate results in continuous vectors before generating an answer. On logical reasoning tasks that require searching for a proof, Coconut achieved higher accuracy than the explicit chain of thought. Theoretical work has also studied how continuous feedback can solve problems such as graph reachability. In this paper, we investigate the reasoning expressive power of Coconut: Can an ordinary causal softmax decoder only transformer (abbr. transformer) with continuous feedback simulate any Turing machine? Which languages can such transformers recognize with polynomially many feedback steps? We study transformers of fixed width and depth, with fixed rational parameters, to handle binary inputs of arbitrary length. The precision of the hidden vectors grows polynomially with input length and sequence position. Two configurations are evaluated: one uses geometric common-mode positional encoding, and the other omits positional encoding. In both settings, for every deterministic Turing machine, we construct a fixed transformer that simulates it on every binary input. Given a fixed acceptance gap, the class of languages recognized in either setting is exactly P with a polynomial feedback deadline and exactly RE with no deadline.
