---
title: "Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.17335"
authors: ["Honggyu An", "Mungyeom Kim", "Minkyeong Jeon", "Jisang Han", "Jaewoo Jung", "Sunghwan Hong", "Takuya Narihira", "Kazumi Fukuda", "Donghwan Shin", "Yuki Mitsufuji", "Seungryong Kim"]
date: "2026-12-09T19:00:00.000Z"
score: 38
guid: "2612.17335"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.17335.png"
generated: "2026-12-12T22:39:48+05:30"
---

Streaming feed-forward 3D Gaussian Splatting (3DGS) processes a stream of input images, enabling scalable reconstruction of long sequences and scene updates as new observations arrive. However, existing methods predict pixel-aligned Gaussians and therefore generate redundant Gaussians in overlapping regions, which make the representation heavy and expensive, accumulate misalignment across chunks, and interfere with one another, corrupting the renderings of other chunks. In this paper, we present ReMemSplat (Retrieval from Token Memory for Gaussian Splatting), which extends query-based feed-forward 3DGS with two memories from which each chunk retrieves information of previous chunks, by rendering and by token selection. Since reconstructed regions need not be generated again, ReMemSplat retrieves previous Gaussians from a 3D Gaussian spatial memory by rendering them into the current views, and initializes queries only in newly observed or poorly reconstructed regions. To better recover these regions, the decoder retrieves relevant tokens from a token memory retrieval. A streaming token refiner further retrieves the existing tokens affected by the current chunk and refines them with the new ones, preventing each chunk from degrading the renderings of the others. Across five datasets, ReMemSplat outperforms offline and streaming baselines, scales to sequence lengths at which offline methods run out of memory, and supports continual scene updates.
