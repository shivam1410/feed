---
title: "Teaching a Language Model to Dose Chemotherapy with Reinforcement Learning"
category: "Other"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.29817"
authors: ["Scott Goldin, Tasnim Alam"]
date: "Mon, 21 Dec 2026 00:00:00 -0500"
score: ""
guid: "oai:arXiv.org:2612.29817v1"
image: ""
generated: "2026-12-22T15:39:23+05:30"
---

Chemotherapy dosing is a control problem: too little drug lets the tumor grow, and too much harms healthy tissue. We fine-tune two open language models, Qwen3 8B and MedGemma 4B, with PPO to choose doses in the AhnChemoEnv simulator, using 4-bit LoRA adapters on one consumer GPU, and test every policy on the same 100 unseen simulated patients. The environment's reward pays a policy to let hard-to-treat patients die, and a model trained on it learned to stop treating. A constant death penalty during training fixes this and keeps 23 more patients alive. With the corrected reward, MedGemma improves from 54 to 85 surviving patients, matching full-dose chemotherapy with half the drug. A small conventional PPO agent reaches the same survival with less drug, so in this simulator the language model matches conventional RL but does not beat it.
