---
title: "ZoomLynx: Learning to Zoom In on What Matters"
category: "AI Research"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2611.40816"
authors: ["Wei Wei", "Dongzi Shi", "Qize Yu", "Xini Ding", "Hongming Chen", "Wenxuan Song", "Minghua He", "Bohan Zhou", "Jiaqi Liang", "Yuran Wang", "Yue Chen", "Lianrui Fan", "Hao Li", "Xianming Liu", "Haoang Li", "Ping Luo", "Yi Zou", "Shuchang Zhou"]
date: "2026-11-29T19:00:00.000Z"
score: 35
guid: "2611.40816"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.40816.png"
generated: "2026-12-04T19:04:14+05:30"
---

Active reasoning matters. High-resolution visual tasks require models to seek local evidence and adapt their next move to what they observe. Yet base vision-language models may repeat uninformative zoom calls without correcting localization or recognizing when to stop. Existing approaches compensate for localization errors through multi-round search, region refinement, and feedback verification, increasing inference cost. Effective visual reasoning therefore calls for a structured observation process in which reasoning guides evidence acquisition and actual observations shape subsequent decisions. We introduce ZoomLynx, a visual reasoning agent named for the lynx's keen sight and agility. Using a single zoom tool, ZoomLynx organizes evidence acquisition around three explicit decisions: When to inspect, Where to zoom, and when to Stop. To supervise these decisions, we develop a data pipeline that converts real tool interactions into structured training trajectories tailored to the model's current capabilities. Drawing on both successful and failed observations, the pipeline provides complementary supervision for selective inspection, recovery, and stopping. We learn observation policies from these trajectories through Selective Zoom Training and subsequent preference optimization. We further introduce Aperture-580, a benchmark for a more comprehensive evaluation of active visual reasoning. On ZoomBench and V*Bench, the 4B GSPO model scores above GPT-5.5 and Gemini-3.1-pro in their direct-answer settings. Behavioral analyses show reduced unnecessary calls and improved evidence localization. These results demonstrate the value of coupling structured observation data with policy learning to enable purposeful zooming for active visual reasoning.
