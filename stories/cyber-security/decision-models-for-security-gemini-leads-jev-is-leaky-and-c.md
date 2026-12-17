---
title: "Decision Models for Security: Gemini Leads, Jev Is Leaky and Clef Costs Double"
category: "Cyber Security"
source: "Latent Space"
url: "https://latent.space/p/decision-models-security/"
authors: ["Katrina Rai"]
date: "Thu, 10 Dec 2026 14:00:00 GMT"
score: 70
guid: "urn:latent-space:post:post_69899305-9f8b-4a02-8bf4-68532de5a93b"
image: "https://beehiiv-images-production.s3.amazonaws.com/uploads/asset/file/c2d2a8ca-0e5c-4db1-8d0b-e7a58f190048/decision-models-feature.png?t=1796853088"
generated: "2026-12-17T20:32:16+05:30"
---

I tested three decision models that act as a bouncer on an agent's tool calls: Gemini, Jev, and Clef. Each one allows or stops a tool call inside the agent loop, and each was also run on public parts of two leaderboards. Gemini performed best overall, coming first on JevBench, though it over-blocks when attack text is hidden. Jev was fast and cheap, but let nearly half of attacks through at the default threshold. Clef trailed on public benchmarks and matched Gemini on hard tests only at 2.5 times the expense. Why it matters: a cheap guard can still leak attacks.
