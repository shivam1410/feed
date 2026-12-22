---
title: "Attackers Run Malicious Code in Gemini CLI and Other Builds via Unmerged Pull Requests"
category: "Cyber Security"
source: "The Hacker News"
url: "https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html"
authors: ["info@thehackernews.com (The Hacker News)"]
date: "Mon, 21 Dec 2026 17:51:36 +0530"
score: 72
guid: "https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html"
image: ""
generated: "2026-12-22T15:39:23+05:30"
---

Pull requests that nobody merged ran attacker code in the builds of Gemini CLI, Genesis, tRPC and other open-source projects. A near-identical wave followed the next day. The clearest risk is an API key used by Gemini CLI's test jobs. One script captured that key in an encrypted file that anyone could download. As of the report, no stolen secret was confirmed. CI jobs that run code from unmerged pull requests can expose credentials.
