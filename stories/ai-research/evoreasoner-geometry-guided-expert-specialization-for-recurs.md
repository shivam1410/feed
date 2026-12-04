---
title: "EvoReasoner: Geometry Guided Expert Specialization for Recursive Reasoning"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.04990"
authors: ["Haowen Chen, Han Li, Junyu Zhong, Guozhang Chen"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.04990v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

Recursive reasoning models extend computation by repeatedly applying shared parameters, yet a single shared transition function must serve solved inputs and unresolved hard instances alike. Adapting parameters to those unresolved instances while preserving fast early inference requires a common signal that both selects a specialist's training population and triggers that specialist on new inputs. We introduce EvoReasoner, a geometry guided expert cascade that uses recurrent classification token (CLS) representations as this shared operational interface. At an intermediate recurrent checkpoint, principal component analysis and binary K means partition CLS states into two clusters, which training correctness labels identify as success enriched and failure enriched regions. Each successor expert inherits its parent's parameters, doubles the maximum recurrent step budget, and fine tunes on the failure enriched training subset with a one sided alignment objective referenced to the parent's success enriched states. At inference, each nonterminal expert projects its intermediate CLS state onto the frozen partition to complete the instance locally or forward it to the next specialist. Across Sudoku Extreme, N-Queens, Nonogram, Maze Hard, and Graph Coloring, EvoReasoner improves exact match accuracy over standalone Tiny Recursive Model (TRM) baselines. On Sudoku Extreme, the three expert cascade reaches 95.78% exact match at 28.76 mean executed recurrent steps, improving on standalone TRM-64 by 9.45 percentage points while using 55.06% fewer steps than a flat 64 step execution. Component controls and frozen expert router comparisons isolate the contributions of subset fine tuning, geometric routing, and conditional expert retention.
