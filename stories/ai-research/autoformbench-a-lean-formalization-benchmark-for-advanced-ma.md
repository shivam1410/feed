---
title: "AutoformBench: A Lean Formalization Benchmark for Advanced Mathematics"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.33165"
authors: ["Charles Arnal", "Ahmad Rammal", "Niket Patel", "Fabian Gloeckle", "Bartosz Piotrowski", "Amaury Hayat", "Julia Kempe", "Rémi Munos", "Vivien Cabannes"]
date: "2026-10-03T20:00:00.000Z"
score: 35
guid: "2611.33165"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.33165.png"
generated: "2026-12-07T19:23:50+05:30"
---

AI systems are increasingly capable of producing machine-checked Lean proofs of advanced mathematical results. Real mathematical formalization, however, is not isolated theorem proving: it requires building the definitions and intermediate lemmas that connect a result to a formal library. Existing evaluations often provide isolated theorem statements in settings where much of this supporting theory is already available in Mathlib. We introduce AutoformBench, a benchmark of 341 Lean 4 formalization tasks drawn from 24 advanced mathematical sources. Lean-experienced mathematicians formalized and audited each target statement, leaving the corresponding Lean proof to the evaluated agent. Each problem is embedded in a broader mathematical development: agents receive the informal proof but must translate it into Lean while constructing the missing definitions, intermediate lemmas, and supporting infrastructure. We compare the performance of frontier models on these problems. We find a largely shared difficulty frontier: success depends less on mathematical domain than on models' ability to construct missing formal infrastructure. Data and code at https://github.com/facebookresearch/autoformbench
