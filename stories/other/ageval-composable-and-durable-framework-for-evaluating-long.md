---
title: "Ageval: Composable and Durable Framework for Evaluating Long-Running Agents"
category: "Other"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.28044"
authors: ["Junhao Zhuo", "Yuchen Yan", "Luhao Zhu", "Xinyin Ma", "Kaitao Song", "Xudong Cai", "Xinyu Dong", "Weiming Lu", "Jun Xiao", "Yueting Zhuang", "Yongliang Shen"]
date: "2026-12-17T01:55:04.000Z"
score: ""
guid: "2612.28044"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.28044.png"
generated: "2026-12-22T15:39:23+05:30"
---

As single-task agent runtimes stretch over hours, evaluation frameworks must support comparisons across models, harnesses, and environments under fixed tasks and grading criteria while persisting execution state to handle interruptions and enable process reuse. However, existing frameworks often couple interaction control flow to a specific harness or execution backend and retain only task-level outcomes, lacking synchronized persistence of interaction history and environment state. We propose ageval, a composable and durable framework for evaluating long-running agents. For the coupling between control flow and execution backends, ageval separates task logic, harnesses, execution environments, and model configurations via programmable task scripts and declarative plugin slots, validates component contracts and locks configurations before execution, and isolates reference materials during solving. For the lack of synchronized persistence of interaction history and environment state, ageval pairs activity logs with file snapshots as runtime infrastructure supporting upper-layer interruption recovery, same-progress branching, and terminal-action replay, alongside an open-source Hub for tracing results and evidence. Experiments with seven frontier models across five benchmark categories show that model rankings and resource efficiency diverge markedly by task type, and archived trajectories reveal distinct dominant failure causes across models. On self-built long-horizon tasks with injected faults, interruption-recovery comparisons confirm the completion and cost gains of this infrastructure: at a 10% request fault rate, completion reaches 75.6% versus 33.3% and 37.8% for two from-scratch rerun baselines, and under fixed crash depths, paired token usage drops by 14.6%-42.8%.
