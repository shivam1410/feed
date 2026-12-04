---
title: "Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.05086"
authors: ["Geon Yeong Park", "Gayoung Lee", "Jungho Lee", "Minhyeok Heo", "Minkyung Kwon", "Hyunwook Choi", "Junho Kim", "Jong Chul Ye", "Sujung Kim", "Jin-Hwa Kim"]
date: "2026-12-02T19:00:00.000Z"
score: 40
guid: "2612.05086"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.05086.png"
generated: "2026-12-04T19:04:14+05:30"
---

Simulating a hypothetical scenario in a real city requires more than rendering it: one must determine what the scenario implies at that location, and where and from what height to observe it. A flood spreading across a district is best seen from above; a tree falling onto a street, from the ground. A recent real-city world model, Seoul World Model (SWM1), renders long-range videos across Seoul from retrieved street-view images, but it leaves these decisions to user-specified text prompts and camera paths, and it observes the city only from street level. To mitigate these limitations, we present Seoul World Model 2 (SWM2), an agentic world simulator that makes these decisions from a natural-language query and observes the city from street level to aerial views. Its agentic workflow derives scenario constraints from terrain, building, and other geospatial records, and plans a camera route at the altitude the scenario calls for. It then edits the retrieved references into a simulation draft that shows the scenario's extent and progression while preserving the surrounding cityscape, and the world model synthesizes the dynamics between these states. To observe the city from above, we synthesize flight videos from sparse aerial panoramas. The world model is trained jointly on aerial and street-level videos, with camera motion normalized to a shared scale so that the same camera control applies at both altitudes. SWM2 reduces street-level FVD by 27.3% and aerial camera error by 65.9% relative to SWM1. It also achieves the best simulation performance among the evaluated video world models and video editing models.
