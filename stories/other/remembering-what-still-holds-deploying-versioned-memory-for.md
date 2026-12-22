---
title: "Remembering What Still Holds: Deploying Versioned Memory for Advertiser Support"
category: "Other"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.30884"
authors: ["Ming Xu", "Yiding Sun", "Linfang Shang", "Lingxiang Hu", "Ning Zheng", "Wei Xu"]
date: "2026-12-17T19:00:00.000Z"
score: ""
guid: "2612.30884"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.30884.png"
generated: "2026-12-22T15:39:23+05:30"
---

Advertisers sometimes refer to a campaign by an account they no longer use. Our support assistant needs the old account ID to find the campaign, but recommending that account would be a mistake. We deployed a long-term memory system that distinguishes additions from replacements at write time. It keeps superseded records searchable and links them to their successors, so a query mentioning an old ID can retrieve the current account and dated excerpts from the conversation. In a two-week A/B test, a service expert reviewed replies for 200 returning accounts per arm. The share of reviewed replies that treated outdated information as current fell from 11.4% to 2.3%, while the share rated satisfactory rose from 64.2% to 72.8%. The new system processed updates in the background. Memory reads took 38 ms at the median and 92 ms at the 95th percentile.
