---
title: "Count the Books, Not the Words: Scaling Laws for Neural PDE Surrogates in Physics"
category: "Physics & Space"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.25545"
authors: ["Peter D. Sharpe", "Sanjay Choudhry"]
date: "2026-12-21T19:00:00.000Z"
score: 45
guid: "2612.25545"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.25545.png"
generated: "2026-12-24T19:04:26+05:30"
---

Adding model size stopped helping physics AI early. Researchers trained neural PDE surrogates, stand-ins for flow simulations, from 1.3M to 1.05B parameters. Past about 38M parameters, extra width gave no gain at any dataset size. Extra depth helped modestly, cutting error 7 to 9%. The real unit of data is the simulation case, not the mesh point, since dropping cases raised error about 10 times. That matters for anyone deciding where to spend a training budget.
