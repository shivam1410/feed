---
title: "SLICE: Portable Intermittent Neural Inference with Application-Controlled Persistence"
category: "Robotics & Engineering"
source: "arXiv (cs.LG)"
url: "https://arxiv.org/abs/2612.37948"
authors: ["Bobby Labonite, Gonzalo Hartstein, Sepehr Tabrizchi, Arman Roohi"]
date: "Thu, 24 Dec 2026 00:00:00 -0500"
score: 30
guid: "oai:arXiv.org:2612.37948v1"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

Energy-harvesting sensor nodes need neural inference that is efficient and survives power failures. Embedded frameworks like TensorFlow Lite Micro (TFLM) run quantized models efficiently but cannot resume an interrupted inference. Existing intermittent frameworks often couple persistence with computation, increasing NVM traffic, energy overhead, and memory wear while limiting hardware portability. We observe that stop and recovery points need not coincide. We present SLICE, a portable inference framework that separates where computation can stop, what must be preserved there, and when the application preserves it. An efficient int8 engine with static model deployment and hardware-accelerated kernels executes a model in resumable work units behind an explicit cursor; a separate library saves only the live state at a unit boundary on demand and restores it after power returns; and a new platform needs only an NVM backend and, optionally, accelerated kernels. On an FRAM-based MSP430FR5994, SLICE runs 5.9-14.3x faster than a CPU-based TFLM port and 1.16-4.58x faster than Lupe's default checkpoint-enabled build, supports CNNs with up to 2.4x as many weights as evaluated intermittent frameworks and 11% more than TFLM, and accommodates ResNet-8, which none of the evaluated baselines can fit at -O2. On an MRAM-based Ambiq Apollo4, it runs 1.58x faster than TFLM with CMSIS-NN kernels. With SRAM activations under injected power failures (one checkpoint per inference), it writes 88-116x fewer NVM words than Lupe and 322-3,409x fewer than TAILS, HAWAII, and SONIC, and with failure warnings, writes stay proportional to failures with almost no repeated work. On the Apollo4, a SLICE-based camera pipeline preserves acquisition progress across two physical power failures and completes inference.
