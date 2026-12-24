---
title: "Imagining: Text-Only Training for Streaming Omni-Modal Interaction"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.38500"
authors: ["Haolin He", "Zheqi Dai", "Yuan Feng", "Kexin Huang", "Yudi Shi", "Qi Chen", "Dongchao Yang", "Ziyue Jiang", "Qize Yang", "Hangrui Hu", "Yunfei Chu", "Qiuqiang Kong"]
date: "2026-12-22T19:00:00.000Z"
score: 35
guid: "2612.38500"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.38500.png"
generated: "2026-12-24T19:04:26+05:30"
---

A streaming omni interaction model (SOIM) processes audio, video, audio-visual, or text input chunk by chunk. After each chunk, the SOIM decides whether to reply in text or remain silent. Learning to stay silent for long intervals and respond proactively requires diverse, precisely annotated streaming data. For example, a user may ask a question long before it can be answered. A single user query can also prompt the model to respond multiple times. User queries vary widely in type and span a broad range of scenarios. Video and audio-visual recordings of such interactions are hard to obtain. To address this challenge, we introduce Imagining, a text-only method that trains omni models for streaming interaction. During training, the model is instructed to imagine a multimodal stream from successive chunks of text descriptions. Each chunk is paired with a target reply or a silence marker. At inference, this instruction is removed, and real video and audio are processed by the original encoders. We convert turn-based Qwen3-Omni into a SOIM by fine-tuning its language component with Imagining on 36,000 text-only dialogues. Our model outperforms four open-source SOIMs on five of six benchmarks.
