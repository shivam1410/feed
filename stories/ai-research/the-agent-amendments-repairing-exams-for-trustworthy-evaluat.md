---
title: "The Agent Amendments: Repairing exams for trustworthy evaluation"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.04609"
authors: ["Matthew Hull, Alex Greenhalgh, Jonathan Bodea, Aeree Cho, ShengYun Peng, Ali Payani, Duen Horng Chau"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 45
guid: "oai:arXiv.org:2612.04609v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

Rapid LLM releases have created an urgent need for specialized benchmarks to outpace model capabilities that have saturated older tests. To meet this need, recent benchmarks such as Agents' Last Exam (ALE) test multi-step reasoning, agentic tool use, long-context windows, and real-world coding and safety constraints within complex self-contained task completion pipelines. While existing benchmark audits typically target single pipeline components (e.g., only grader, or environment), we discover that pipeline flaws can span multiple components. We introduce the Agent Amendments, repairing hidden flaws uncovered on all components in the task pipeline that skew benchmark results and undermine trust, such as errors erasing context during compaction, causing agents to forget progress; and allowing agents to access the internet when a task disallows it. These repairs lift models' ALE benchmark scores, and significantly boosted some smaller models'. Qwen3.8-27B sees a dramatic 8.4 percentage points gain (scoring 67.4\\%) for Linux tasks run on the ALE-Claw harness, reaching the GPT-6.1 Terra frontier model's (67.8\\%). Consequently, our discoveries and results reshape perceptions of model capabilities.
