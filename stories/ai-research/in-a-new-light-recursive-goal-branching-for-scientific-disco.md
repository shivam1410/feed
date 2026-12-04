---
title: "In a New Light: Recursive Goal Branching for Scientific Discovery"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.05089"
authors: ["Zijie Xing, Xingyue Liu, Ivor Tsang, Yanming Shen, Hangwei Qian"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2612.05089v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

Scientific discovery requires agents to move beyond existing knowledge, leveraging exploratory evidence to continuously refine their hypotheses and research strategies. However, current approaches typically operate under a fixed goal, limiting exploration to the questions and evidence anticipated by the original task formulation. In practice, empirical observations often surface unresolved questions beyond the goal motivating their acquisition, and pursuing these questions can uncover evidence that fixed-goal exploration misses. Building on this insight, we propose Recursive Goal Branching (\textbf{RGB}), a framework that expands exploration from solution trajectories to research goals themselves. Rather than repeatedly searching for solutions to a fixed goal, \textbf{RGB} identifies underexplored observations from existing explorations and uses them to generate new, standalone goals. Searching over goals, however, presents a fundamental challenge: identifying investigations that remain relevant to the original goal while offering novel evidence beyond what previous explorations have uncovered. To address this challenge, \textbf{RGB} performs observation-conditioned {goal exploration}, combining structured goal mutations with prospective scoring to prioritize promising investigations. By recursively exploring selected goals in independent contexts and integrating the resulting evidence, \textbf{RGB} enables agents to discover information beyond the scope of their original goals. Across multiple scientific benchmarks, \textbf{RGB} consistently outperforms standard agent baselines and existing inference-time scaling approaches. These results highlight goal-space exploration as a complementary dimension of scientific exploration, enabling agents to move beyond searching for better solutions toward discovering what to investigate next.
