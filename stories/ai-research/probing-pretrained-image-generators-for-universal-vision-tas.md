---
title: "Probing Pretrained Image Generators for Universal Vision Tasks"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.04585"
authors: ["Tiange Xiang", "Kristine Lu", "Ehsan Adeli", "Li Fei-Fei"]
date: "2026-12-01T19:00:00.000Z"
score: 40
guid: "2612.04585"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.04585.png"
generated: "2026-12-07T19:23:50+05:30"
---

Modern image generators are trained to follow text instructions, yet text alone struggles on vision tasks that demand exact pixel layouts and output formats. We hypothesize that such large-scale pretraining already gives these models broad visual knowledge, and that all we need is a better method to bring it out. In this research, we find that a good probing method can be as simple as modulating layer feature outputs while keeping all pretrained weights frozen. With guidance from even a single visual demonstration pair at test time, pretrained generators can be steered toward the desired output distribution. We create Generalist Vision Bench, collecting thirteen established vision tasks scored from 0\% (copying the input) to 100\% (ground truth). Our experiments show that with only 16 randomly chosen demonstration pairs, the average performance of six pretrained generators rises from 20\% to 55\% on validation and from 23\% to 57\% on test (17,511 queries). This simple probe also reveals interesting properties, including shared task structure and the ability to predict heavy fine-tuning rankings. Its potential is further validated on additional official vision benchmarks and more challenging tasks within and beyond vision tasks.
