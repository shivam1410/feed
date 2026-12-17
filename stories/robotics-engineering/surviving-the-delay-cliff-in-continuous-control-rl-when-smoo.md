---
title: "Surviving the Delay Cliff in Continuous Control RL: When Smooth Open-Loop Smith Prediction Beats Recurrent Policies and Neural Filtering"
category: "Robotics & Engineering"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.25689"
authors: ["Manu Pareek, Arya Shah, Atul Purohit"]
date: "Thu, 17 Dec 2026 00:00:00 -0500"
score: 25
guid: "oai:arXiv.org:2612.25689v1"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Continuous-control reinforcement learning policies trained without latency can lose most of their return when actions are delayed. Across five MuJoCo locomotion benchmarks, vanilla PPO loses 91% of its return under out-of-distribution delays of three to five steps. Recurrent and action-buffer baselines either generalize poorly to longer delays or sacrifice nominal return. Lightly regularized neural Smith prediction performs well under clean delays but is sensitive to observation noise. We compare open-loop prediction with learned innovation filtering using same-checkpoint and matched-regularization ablations across PPO, TD3, and zero-shot simulator transfer. At a four-step delay and Gaussian observation noise with standard deviation 0.05, matched-regularization open-loop prediction reaches a PPO-normalized interquartile mean return of 0.750, versus 0.380 for lightly regularized open loop. Regularizing policy actions along predictor residuals improves performance under a 25% gravity increase and under delay jitter, with a trade-off in nominal return. Learned filtering shows a narrower benefit: at noise standard deviation 0.10, it raises interquartile mean return from 0.719 to 0.724 on the same residual-coupled checkpoints (one-sided paired Wilcoxon p = 0.040). We derive a directional error-gain bound on action discrepancy and report a negative within-environment association between a rollout-based error-gain proxy and return. The results characterize when regularized open-loop prediction is sufficient and where filtering may help.
