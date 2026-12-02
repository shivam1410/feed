---
title: "FROST: A Free-Energy Framework for Reducing Capability Transfer Under Black-Box Querying"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.00282"
authors: ["Tanmay Shailesh Joshi, Anusa Saha, Raxit Goswami, Vinija Jain, Aman Chadha, Amitava Das"]
date: "Wed, 02 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2612.00282v1"
image: ""
generated: "2026-12-02T22:38:48+05:30"
---

Frontier model APIs face a growing risk: black-box querying can turn outputs into supervision for downstream student models. We introduce FROST, a teacher-side antidistillation framework that formulates defended generation as a constrained free-energy minimization problem, Gibbs-reweighting the teacher distribution to suppress outputs with high downstream learning value. FROST combines (i) an anti-copying energy that scores trace reusability via attention-transport thermodynamic length in proxy students, (ii) a KL trust region that keeps defended decoding close to the nominal teacher, and (iii) a stateless, prompt-local design requiring no telemetry or identity signals. Against a DeepSeek-R1-Distill-Qwen-7B teacher and three attacker students across reasoning, knowledge, and code benchmarks, FROST reduces the defended-normalized Capability Transfer Rate $\mathrm{CTR}_Q$ by 27.0-38.2% over nominal decoding even when the evaluated attacker family is excluded from the proxy ensemble (the deployment-relevant held-out setting) and by 43.2% for the matched-proxy Llama-3.1-8B attacker (trace-rich, $B=10^5$). A separate sweep finds comparable reductions across four teachers spanning 7B-27B parameters, and a matched-trace diagnostic confirms the geometric signal predicts learnability beyond length and surface structure.
