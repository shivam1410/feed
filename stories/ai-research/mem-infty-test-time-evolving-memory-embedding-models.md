---
title: "Mem-$\\infty$: Test-time Evolving Memory Embedding Models"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.05129"
authors: ["Guibin Zhang, Chuanrui Hu, Yafeng Deng, Shuicheng Yan"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2612.05129v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

Long-term memory supports foundation-model agents across sessions and tasks. Existing memory harnesses entrust memory formation, revision, retention, and recall to elaborate, hand-designed external scaffolds. We explore a scalable, end-to-end alternative with Mem-$\infty$, a family of memory embedding models (Mem-$\infty$-1B and Mem-$\infty$-4B) that perform these functions through an evolving episodic state. Mem-$\infty$ realizes impressionistic generative memory: a learned parameter updater continually accumulates incoming experience into an associative state that reshapes the memory generator's parameters through low-rank coupling. For each question, the evolving generator produces a hazy memory embedding just in time for evidence retrieval. We train Mem-$\infty$ with (i) contrastive evidence supervision and replay to learn accurate, persistent recall and (ii) embedding-space reinforcement learning to improve downstream utility. With naive RAG, Mem-$\infty$-4B achieves 95.0% accuracy on LoCoMo; with simple multi-turn agentic RAG, it reaches 77.0% on BEAM-1M, exceeding Hindsight, Zep and Mem0. Mem-$\infty$ can also empower existing memory harnesses: combining Mem-$\infty$-1B with EverOS raises its HaluMem-Medium correctness to 87.8%. These results establish test-time evolving memory embedding models as a compact foundation for accurate and efficient agentic memory. Learning memory dynamics within the model offers a scalable path to fast recall with less reliance on elaborate external workflows.
