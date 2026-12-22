---
title: "Decision Models for Security: Gemini Leads, Jev Is Leaky and Clef Costs Double"
category: "Cyber Security"
source: "Latent Space"
url: "https://latent.space/p/decision-models-security/"
authors: ["Katrina Rai"]
date: "Thu, 10 Dec 2026 14:00:00 GMT"
score: 55
guid: "urn:latent-space:post:post_69899305-9f8b-4a02-8bf4-68532de5a93b"
image: "https://beehiiv-images-production.s3.amazonaws.com/uploads/asset/file/c2d2a8ca-0e5c-4db1-8d0b-e7a58f190048/decision-models-feature.png?t=1796853088"
generated: "2026-12-22T15:39:23+05:30"
---

Gemini came out on top in this test of security decision models. These models act as a bouncer, checking whether each agent tool call was really requested. The author used each one as a guard on an agent loop, then checked public leaderboards. Gemini ranked first on JevBench, though it over-blocks when attack text is hidden. Jev is fast and cheap, but let nearly half of attacks through at the default threshold. Clef matched Gemini on hard tests, but cost 2.5 times as much. Agents that take actions need this check before every tool call.
