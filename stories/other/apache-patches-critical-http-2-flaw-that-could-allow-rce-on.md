---
title: "Apache Patches Critical HTTP/2 Flaw That Could Allow RCE on Servers Using Reverse DNS Lookups"
category: "Other"
source: "The Hacker News"
url: "https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html"
authors: ["info@thehackernews.com (The Hacker News)"]
date: "Thu, 10 Dec 2026 12:57:01 +0530"
score: ""
guid: "https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html"
image: ""
generated: "2026-12-12T22:39:48+05:30"
---

A critical flaw in Apache HTTP Server's HTTP/2 module allows a remote attacker to corrupt the server's memory, crash one of its child processes, and potentially lead to remote code execution. Only servers that have HTTP/2 turned on and that perform reverse DNS lookups of a client's address are affected. Version 2.4.72, released yesterday, fixes the flaw. The Apache Software Foundation
