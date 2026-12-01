---
title: "Escaping the One-Step Trap: Temporal Shortcuts and Stopped-Option Semigroups for Jumpy World Models"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2611.38266"
authors: ["Haomin Luo, Ersha Li"]
date: "Tue, 01 Dec 2026 00:00:00 -0500"
score: 35
guid: "oai:arXiv.org:2611.38266v1"
image: ""
generated: "2026-12-01T19:03:48+05:30"
---

Standard world models simulate the future one primitive action at a time, spending fixed test-time compute on short-term physics rather than long-horizon decisions. Jumpy world models escape this one-step trap by predicting an option's multi-step outcome in $O(1)$ evaluations, unifying denoising shortcuts with option-semigroup composition across physical time. We formalize this as a five-tuple stopped-option semigroup separating skill stopping from episode termination, conditioning readouts jointly on the realized endpoint, and composing jumps ($h + h \to 2h$). Across 319 models and 770,000+ episodes over eight model families, four control tasks, and five latent geometries, we establish four principles for jumpy planning. (1) Shortcuts amplify subgoal reachability rather than jump length: planning fails on non-covering skills (0% on PinPad and Sokoban) and gains >41 points as subgoals unlock at fixed ~56-step durations. (2) Endpoints dictate discounting: marginal duration and return heads blur fast arrivals with slow timeouts, inflating option-Bellman error up to $23.5\times$ and losing 29.3 points on risky shortcuts. (3) Bounded norms hide a manifold trap: on convex simplices, two-step flows drift into an unsupervised interior, amplifying dyadic return drift to $4.85\times 10^8$; endpoint anchoring and spherical geodesics prevent divergence across all 27/27 full-budget runs. (4) On full-span near-deterministic data, single-step anchored expectation reaches 54.75% solve rate at 256 evaluations -- beating multi-step flows at $16\times$ compute -- while option commitment cuts episode compute $25.5$-$27.2\times$; under truncated spans ($h \le 16$) or bimodal noise, spherical semigroup flows hit the lowest $8\times$ extrapolation error (0.193) and gain $+10.2$ points via multi-particle planning.
