---
title: "einsum++: An Optimizing Generalized Einsum Compiler"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.36277"
authors: ["Risi Kondor"]
date: "Wed, 23 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2612.36277v1"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

The "einsum" operator, inspired by the Einstein summation convention for tensor contractions, is widely used in machine learning software to express complicated tensor expressions in a compact way. In this paper we describe a generalization of this operator to encompass three more operations that are critical for equivariant neural networks in particular: convolution, sparse gathers and the Clebsch-Gordan product. Combining multiple operations in a single einsum expression permits backend optimizations that can greatly increase performance. We present an einsum compiler called einsum++ that translates such generalized einsum expressions to C++ and CUDA in a large number of alternative ways and selects the fastest variant for the given hardware. einsum++ can be called directly from PyTorch, in which case it functions as a JIT compiler for generalized einsum expressions.
