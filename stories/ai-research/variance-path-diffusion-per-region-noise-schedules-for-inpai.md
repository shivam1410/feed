---
title: "Variance Path Diffusion: Per-Region Noise Schedules for Inpainting and Motion In-Betweening"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.06453"
authors: ["Seong Jong Yoo, Vaishnavi S Patil, Joseph JaJa, Yiannis Aloimonos, Cornelia Ferm\\\"uller"]
date: "Mon, 07 Dec 2026 00:00:00 -0500"
score: 20
guid: "oai:arXiv.org:2612.06453v1"
image: ""
generated: "2026-12-07T19:23:50+05:30"
---

Diffusion models corrupt each coordinate on a single, predefined noise schedule, yet most conditional tasks, such as inpainting, local editing, and motion in-betweening, require noise levels that differ across space and time. Existing methods specify such region-wise schedules separately for each task. We study the problem by treating the variance as a random variable. Variance Path Diffusion (VPD) models the cumulative noise as a Gamma process pinned in expectation to a nominal schedule, making variance allocation a free design variable. We show that under a shared rate, a well-behaved low-noise regime forces the path to be nearly deterministic, and repair it with a Time-Varying-Rate (TVR) construction based on Beta thinning, which restores admissible VPD properties while leaving the marginals intact, and show that the randomness of the path is bounded and empirically does not affect quality. What remains is structure. A single allocation parameter $\gamma$, applied at sampling time to one model trained once, spans unconditional generation, editing, and inpainting. VPD covers temporal allocation for motion. VPD achieves the lowest or tied all-joint keyframe error on HumanML3D in-betweening, and sets a new state of the art for inpainting on FFHQ, LSUN Bedroom, and ImageNet.
