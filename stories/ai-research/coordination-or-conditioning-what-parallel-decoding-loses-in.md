---
title: "Coordination or Conditioning? What Parallel Decoding Loses in Diffusion Language Models"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.06600"
authors: ["Jipeng Li, Yanning Shen"]
date: "Mon, 07 Dec 2026 00:00:00 -0500"
score: 40
guid: "oai:arXiv.org:2612.06600v1"
image: ""
generated: "2026-12-07T19:23:50+05:30"
---

Diffusion language models are fast because they decode in parallel, filling several positions per model call, and they lose quality for the same reason. The usual explanation, that positions sampled independently cannot coordinate, is only half the story: each position is also sampled from a stale prediction, made before the others were filled. Measuring parallel decoding against its sequential counterpart, the same model filling the same positions one at a time, we prove that their divergence splits exactly into these two parts, a coordination gap and a conditioning gap. As the temperature falls to zero, the coordination gap vanishes, while the conditioning gap vanishes or diverges according to whether the two decoders' greedy choices agree. The same two gaps govern how many extra model calls it takes to remove the loss entirely. In preregistered experiments on CoDA 1.7B and LLaDA 8B, conditioning alone costs greedy parallel decoding 22.5 to 27.5 points of HumanEval accuracy.
