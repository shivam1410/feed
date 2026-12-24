---
title: "A Gated MLP Is a Mixture of Rank-1 Experts"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.23584"
authors: ["Brandon Hsu"]
date: "2026-12-19T19:00:00.000Z"
score: 35
guid: "2612.23584"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.23584.png"
generated: "2026-12-24T19:04:26+05:30"
---

A gated MLP is functionally equivalent to a mixture-of-experts layer with rank-1 experts and matching gating, and an MoE with gated-MLP experts can be computed by a single wide gated MLP plus a router, so the distinction is a design choice about expert expressiveness and gating sparsity.
