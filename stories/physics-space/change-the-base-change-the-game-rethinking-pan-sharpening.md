---
title: "Change the Base, Change the Game: Rethinking Pan-sharpening"
category: "Physics & Space"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.32002"
authors: ["Jeonghyeok Do", "Geunhyuk Youk", "Munchurl Kim"]
date: "2026-11-23T19:00:00.000Z"
score: 25
guid: "2611.32002"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.32002.png"
generated: "2026-11-29T21:07:39+05:30"
---

Researchers changed the starting point for pan-sharpening, which sharpens satellite images. Most networks begin with a blurry upsampled image and learn corrections on top. PanBase starts from a sharper base that combines panchromatic spatial detail with multispectral information. It needs only nine coefficients per band, set by closed-form calibration rather than network training. It plugs into existing backbones with two changes and trains about 4.4 times faster on average. Why it matters: a sharper starting point makes learning easier.
