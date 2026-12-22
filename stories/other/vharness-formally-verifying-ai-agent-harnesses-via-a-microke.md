---
title: "vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture"
category: "Other"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.20556"
authors: ["Hengbin Zhang", "Dong Du", "Erhu Feng", "Ming Fu", "Yubin Xia", "Haibo Chen"]
date: "2026-12-12T19:00:00.000Z"
score: ""
guid: "2612.20556"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.20556.png"
generated: "2026-12-22T15:39:23+05:30"
---

Agent harnesses control what large language models (LLMs) see and what they can do on a user's machine. Bugs in a harness can silently corrupt agent reasoning and local execution. E.g., mis-paired tool results can cause repeated work that burns tokens without progress, while unrevoked tool calls can modify files after user cancellation. Preventing these failures requires async safety, a new correctness property we define for agent harnesses. However, achieving async safety is as error-prone as concurrent programming: events can mutate shared control state while a handler waits on I/O. Existing harnesses such as Pi and DeepSeek Harness have repeatedly fixed bugs that violate async safety.
  We observe that while harness ecosystems (e.g., UIs and plugins) are massive and evolve rapidly, the stateful core governing async safety is compact and stable, motivating a microkernel-like split between unverified harness services and a formally verified harness kernel. We present vHarness, which isolates the control logic governing async safety in a small, verified per-session kernel while host services perform I/O asynchronously. To prove async safety in Verus, we use a three-layer verification architecture that establishes interrupt-safe causal refinement for each run-to-completion kernel call, uses induction over call sequences to prove safety across asynchronous interruptions, and composes the kernel with a model of the asynchronous host. Under these rules, the composition proof extends kernel guarantees to external effects such as tool launches. We apply vHarness to Pi and DeepSeek Harness to build veriPi and veriDSH. Across both integrations, all 17,719 upstream tests pass and all 63 evaluated failure scenarios are blocked. vHarness prevents 440 of 846 (52.0%) historical bugs in Pi and DSH, and adds only ~1 ms of turn latency (<0.5% end-to-end overhead).
