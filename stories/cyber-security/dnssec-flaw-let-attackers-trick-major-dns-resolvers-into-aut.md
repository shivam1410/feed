---
title: "DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged Answers"
category: "Cyber Security"
source: "The Hacker News"
url: "https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html"
authors: ["info@thehackernews.com (The Hacker News)"]
date: "Wed, 23 Dec 2026 18:26:04 +0530"
score: 45
guid: "https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html"
image: ""
generated: "2026-12-24T19:04:26+05:30"
---

A flaw in DNSSEC validation allowed three widely used DNS resolvers, BIND, Knot Resolver, and PowerDNS Recursor, to return forged addresses for nonexistent names and mark the answers as authenticated. An attacker needed only a DNSSEC-signed domain of their own to make a vulnerable resolver serve forged answers for nonexistent names in the parent zone above it, without intercepted traffic or
