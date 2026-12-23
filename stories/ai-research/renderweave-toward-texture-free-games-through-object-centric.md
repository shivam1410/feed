---
title: "RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.35623"
authors: ["Ramin Nakhli", "Antoine Mercier", "Mahesh Reddy", "Ruan Erasmus", "Fatih Porikli", "Guillaume Berger"]
date: "2026-12-20T19:00:00.000Z"
score: 25
guid: "2612.35623"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.35623.png"
generated: "2026-12-23T19:04:38+05:30"
---

Game objects conventionally get their appearance from textures and materials that must be authored separately for every object. We investigate a step toward texture-free games with RenderWeave, a neural renderer that combines per-object visual references with engine depth, object-ID masks, and a scene prompt to synthesize RGB frames. Our object-routed attention and canvas guidance associate each object with its reference, while reference consistency training encourages correct-reference use and discourages changes outside conditioned objects. RenderWeave jointly renders referenced characters, props, and architectural surfaces, supporting dense scene-wide conditioning. We also introduce RenderWeave Worlds, an Unreal Engine benchmark pairing references with directly exported depth and object-ID buffers in Character, Scene, and Scene-Cut settings. Across four multi-object settings, RenderWeave achieves the highest average composite score among evaluated baselines and the highest object fidelity in all four settings. Selective reference changes and lighting/weather variations illustrate object appearance control integrated with scene-wide conditions absent from the references.
