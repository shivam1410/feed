---
title: "Two New Linux TCP/IP Bugs Give a Low-Privilege Account Root Without a User Namespace"
category: "Other"
source: "The Hacker News"
url: "https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html"
authors: ["info@thehackernews.com (The Hacker News)"]
date: "Thu, 10 Dec 2026 21:53:21 +0530"
score: ""
guid: "https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html"
image: ""
generated: "2026-12-12T22:39:48+05:30"
---

Two flaws in the Linux kernel's TCP/IP code can let an ordinary local user gain root on an unpatched machine, security researcher Hyunwoo Kim reported yesterday. His exploits did not need a user namespace, a kernel feature that defenders often restrict to make this kind of attack harder. Fixes for both are already in the main Linux branches. The flaws sit in how the kernel handles network
