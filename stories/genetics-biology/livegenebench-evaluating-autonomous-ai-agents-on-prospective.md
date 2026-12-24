---
title: "LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation"
category: "Genetics & Biology"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.34691"
authors: ["Shuqi Lu", "Hongwang Xiao", "Hui Wang", "Haotian Liu", "Angxiao Yue", "Chaofan Li", "Si Cheng", "Rong Liu", "Minghui Jiang", "Hongteng Xu", "Qiwei Ye", "Zheng Liu"]
date: "2026-12-20T19:00:00.000Z"
score: 60
guid: "2612.34691"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.34691.png"
generated: "2026-12-24T19:04:26+05:30"
---

Translating human genetic associations into causal disease genes, functional variants, and mechanistic explanations lies at the heart of genomic medicine and drug target discovery. While LLM-powered autonomous AI agents are rapidly transforming coding and research workflows, we still lack a rigorous test of whether they can conduct end-to-end scientific discovery in human genetics.
  We introduce LiveGeneBench, a continuously extensible benchmark and standardized research environment that converts newly published wet-lab and clinical discoveries (2022-2026) into prospective agent tasks solved inside a time-locked pre-2022 multi-omics sandbox paired with blinded GWAS summary statistics, bioinformatics toolchains, and controlled date-gated web search. Designed to test tool-grounded reasoning rather than prose recall through fine-grained variant rankings, trajectory-grounded mechanistic verification, and target-level temporal splits, it spans Open-Discovery (Hard)---genome-wide nomination of novel clinical disease genes---and Perturbation-V2F (Medium)---coding and noncoding variant-to-function prioritization with decoupled contrastive mechanism probes. Across 16 frontier flagship and compact open-weight agent systems, even the strongest agent (GPT-6.3-Astra) passes only 53.8% of tasks end-to-end (52.5% under positive-variant mechanistic grounding; 0.390 on genome-wide discovery vs. 0.642 on variant prioritization), despite an evidence-availability audit confirming pre-cutoff anchors on most tasks. Diagnostic audits show that sandbox tools substantially improve mechanistic fidelity and variant prioritization over closed-book reasoning and deterministic non-LLM baselines, yet proving mechanisms from raw data, noncoding assay reasoning, abstention under ambiguity, and compute efficiency remain decisive bottlenecks.
