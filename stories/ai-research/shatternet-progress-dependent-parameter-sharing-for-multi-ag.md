---
title: "ShatterNet: Progress-Dependent Parameter Sharing for Multi-Agent Reinforcement Learning"
category: "AI Research"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.04531"
authors: ["William Stone, Jayanth Mani, Leo Kozachkov"]
date: "Fri, 04 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.04531v1"
image: ""
generated: "2026-12-04T19:04:14+05:30"
---

Parameter sharing (PS) is widely used in multi-agent reinforcement learning (MARL) for its sample efficiency and stability, but a fully shared policy cannot express the per-agent specialization that the best joint behaviors require. Existing partial sharing schemes recover some specialization, but fix their sharing structure in advance, overlooking the temporal structure of the tradeoff: sharing pays off most early, when learning is volatile and non-stationarity most acute, while specialization matters most late, once a shared policy nears the limits of what it can learn. To capitalize upon this, we propose \shatternet, a progress-dependent PS strategy that starts fully shared and gradually shatters into independent per-agent networks. A convergence signal, derived from how quickly the shared network is still changing, decides when neurons may split into per-agent copies; a per-agent gradient-conflict signal decides which split first. Splits are permanent, so sharing decreases monotonically as training proceeds. Across a range of PS strategies on MaMuJoCo continuous control benchmarks, \shatternet matches or exceeds every baseline, with its clearest gains in environments of intermediate agent heterogeneity.
