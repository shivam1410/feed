---
title: "MediaStormBench-CameraLog: Can Multimodal Models Identify a Camera's Log Curve?"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.32172"
authors: ["Ming Ma", "Wenhao Hu", "Qichao Wang", "Yuhao Wang", "Junpeng Zhao", "Qiyi Wang", "Fangrui Zhang", "Zhiqian Lai", "Shanxin Guan", "Haoyi Pei", "Hongan Chen", "Rui Gong"]
date: "2026-11-23T19:00:00.000Z"
score: 20
guid: "2611.32172"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.32172.png"
generated: "2026-11-30T19:04:20+05:30"
---

MediaStormBench is a multimodal benchmark for real-world film and television production, with each subset drawn from MediaStorm's day-to-day work. We release its first subset, MediaStormBench-CameraLog (CameraLogBench), on a common foundational task in footage ingest and initial color grading: identifying the Log curve of a clip without metadata. Cameras record Log footage by compressing a wide range of scene light into code values with a vendor-defined logarithmic curve, and color can be restored correctly only once that curve is known. The curve, however, is recorded only in file metadata, easily lost in transcoding and team hand-offs. A colorist then has to try candidate curves one by one against a waveform scope, and a wrong choice shifts the tones and colors of the whole clip. Recovering the curve from the image alone is challenging, because vendor curves cluster tightly in code value and are coupled with unknown exposure. CameraLogBench is built on professionally shot footage and tests whether multimodal models can identify the curve, with a probe that removes the correct option to expose guessing from priors. Because every candidate curve is strictly defined by a published vendor formula, we derive four controls from one implementation of these formulas: graded negatives, synthetic frames of identical scenes, in-context specification digests, and a training-free formula baseline, which together decouple semantic priors from photometric measurement. Across 11 models, real-footage accuracy barely exceeds always guessing the most frequent curve; when the correct option is removed, models almost never abstain, revealing heavy reliance on scene and brand priors. Supplying the vendor specification sharply improves recognition on calibrated charts but hardly helps on natural images without a photometric reference, exposing a gap between reading a specification and measuring pixels.
