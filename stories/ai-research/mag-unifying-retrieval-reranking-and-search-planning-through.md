---
title: "MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.37124"
authors: ["Dongxu Yang", "Yuyu Luo", "Youmin Chen", "Ying Zhao", "Xiaojian Liao"]
date: "2026-12-21T19:00:00.000Z"
score: 40
guid: "2612.37124"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.37124.png"
generated: "2026-12-24T19:04:26+05:30"
---

Agentic retrieval-augmented generation (RAG) often assigns retrieval, reranking, and search planning to separate models. We ask how far these stages can specialize through their inputs and computational depth while sharing one set of weights. In multi-hop search, the agent's current query often names the entity that connects a passage to the original question. On identical candidate sets from later hops in MuSiQue, a 12-layer reranker given both the question and the query outperforms a 32-layer reranker given the question alone (54.0% vs. 50.0% recall@10 on previously uncited evidence). Masking that entity drops the 12-layer score to 43.5%. A shallow filter lets us rescore just 20 of 100 passages at full depth, cutting reranking time by 26% at similar final recall. We test parameter sharing in MAG, which uses the first four layers of one 4B model for retrieval, twelve for filtering, and all 32 for rescoring and planning. MAG achieves 94.85% final recall@10 on MuSiQue. Training separate task adapters improves test recall by 0.7 percentage points but raises peak GPU memory from 13.7 to 20.9 GB when the adapters are merged for inference.
