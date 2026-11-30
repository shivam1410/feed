---
title: "Conf-Guard: Dynamic Multi-Turn Jailbreak Detection with Conformal Guarantees"
category: "Cyber Security"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.35088"
authors: ["Kevin Zhang, Dae Yon Hwang, Gabriel Loaiza-Ganem"]
date: "Mon, 30 Nov 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2611.35088v1"
image: ""
generated: "2026-11-30T19:04:20+05:30"
---

As the applications of large language models (LLMs) expand to critical domains, their capacity for abstention becomes increasingly vital. Current methods treat abstention mostly as a single-turn problem, rather than a conversational one. This issue is of particular importance for securing LLMs against adversarial threats, which have recently shifted from single-turn attacks to sophisticated conversational exploits where malicious intent gradually unfolds across multiple turns. Traditional defences struggle to guard against multi-turn attacks and do not offer formal guarantees on the percentage of attacks they block. Here, we propose Conf-Guard, a novel framework that operates by keeping track of a scalar score which dynamically evolves throughout the conversation, and by terminating the conversation if the score breaches a threshold. We show that the threshold can be selected so as to achieve a distribution-free conformal guarantee, which, for jailbreak detection, formally ensures a user-specified percentage of attacks is successfully blocked. We also propose specific choices of score functions obtained by combining leading pre-trained jailbreak detection classifiers with an outlier detection metric. Through extensive empirical experiments, we show that Conf-Guard achieves its conformal guarantee and that our proposed score functions result in improved false refusal rates over their underlying classifiers. Our code is available at https://github.com/layer6ai-labs/conf_guard. Warning: the data we use in this paper contains jailbreak attacks with toxic and offensive language.
