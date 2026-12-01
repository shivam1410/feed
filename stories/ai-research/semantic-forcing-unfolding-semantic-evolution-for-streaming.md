---
title: "Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.41909"
authors: ["Xu He", "Runqi Wang", "Hejia Chen", "Jiaming Zhang", "Haoxian Zhang", "Songlin Tang", "Changyuan Zheng", "Yifan Xu", "Minghong Cai", "Liyang Chen", "Yiran Qiao", "Pengfei Wan", "Zhiyong Wu"]
date: "2026-11-29T19:00:00.000Z"
score: 28
guid: "2611.41909"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.41909.png"
generated: "2026-12-01T19:03:48+05:30"
---

Streaming interactive video generation enables users to dynamically guide evolving video narratives through successive text instructions. However, existing causal video diffusion models often struggle with implausible cross-event transitions and repetitive within-event behaviors, lacking explicit semantic reasoning and long-horizon planning. We introduce Semantic Forcing, a streaming framework that integrates high-level semantic evolution modeling into causal video synthesis. An autoregressive language model planner continuously predicts spatiotemporally aligned visual semantic tokens, with context-aware chain-of-thought reasoning to bridge incoming instructions with evolving visual context. In parallel, a causal diffusion transformer renderer synthesizes video chunks from streaming semantics, leveraging semantic-guided memory retrieval for long-range consistency. To support training, we construct EventVid, an event-centric dataset comprising 2.5M single-event and 245K multi-event videos with fine-grained annotations. Experiments demonstrate superior semantic coherence, instruction following, and visual quality over existing streaming approaches.
