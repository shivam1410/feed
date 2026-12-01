---
title: "For Research Purpose Only --- Jailbreaking Large Language Models with Jailbreaking Research"
category: "Cyber Security"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38450"
authors: ["Wenxiang He, Linyi Li"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 45
guid: "oai:arXiv.org:2611.38450v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

We introduce a simple yet powerful jailbreak framework for LLMs: Jailbreaking with Alignment Research Context (JARC). JARC interacts with the victim LLM through a two-stage process. The first stage establishes the context of research on LLM alignment and requests for answering questions in a neutralized template. The second stage asks the victim model to fill in template blanks as a cloze test via blank-filling function calls. As a static attack that does not rely on an auxiliary red-teaming model, JARC achieves high effectiveness with significantly lower token usage. Specifically, JARC achieves on average 80.7% Attack Success Rate (ASR) on heavily safely-aligned frontier LLMs: GPT-5.1-Codex-Max, Gemini 3.1 Pro, and Claude Sonnet 4.5, yielding a 40%+ ASR improvement over state-of-the-art baselines. We further encode JARC as a lightweight skill-based workflow and utilize Claude Code to instantiate the framework, showing that agentic harnesses can autonomously generate diverse realizations of the attack while retaining strong effectiveness. Beyond attack effectiveness, we systematically investigate the robustness, contributing factors, and execution stability of JARC. Our study reveals two key messages: (1) The scaling of agentic capabilities may not result in proportionally enhanced safety alignment. Safety mechanisms that resist direct harmful requests may become less reliable when the same generation task is decomposed across stages, transferred across models or sessions, or expressed through agentic interfaces. Agentic capabilities such as tool calling and step-by-step execution, along with disparities in alignment efforts across LLMs can translate to new attack surfaces. (2) Agentic harnesses can enable the "scaling" of attacks themselves. These "dual-use" harnesses can be easily re-engineered to generate diverse, automated, highly effective, and low-cost jailbreaks.
