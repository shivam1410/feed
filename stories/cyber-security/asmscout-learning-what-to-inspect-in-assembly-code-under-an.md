---
title: "AsmScout: Learning What to Inspect in Assembly Code under an Evidence Budget"
category: "Cyber Security"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25829"
authors: ["Rongze Chen, Xinyi Wang, Qiyuan Chen, Chunfu Jia"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.25829v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

A control-flow summary can identify the block that governs a loop's exit. Inspecting that block reveals the condition that ends the loop. AsmScout learns to follow such clues in assembly code, deciding what to inspect next and when to answer under an evidence budget. Across three model families, adding reinforcement learning to trajectory supervision improves binary code retrieval and budgeted reasoning. For Qwen2.5-Coder-7B, mean reciprocal rank rises from 0.2194 to 0.3355. On reasoning tasks, adaptive inspection outperforms a prescribed plan. Even when the model plans its own requests for each question, revising them as evidence arrives raises mean answer quality from 0.5325 to 0.6353 at the same evidence budget. The Qwen policy trained without tools leads on direct prediction, suggesting that finding relevant code and interpreting it are distinct skills.
